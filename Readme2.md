# Readme2 — HEIC 显示支持：把图片处理交给对象存储，memos 只做代理

这份文档记录了本 fork 相对上游的全部改动、改动理由、运维配置、迁移步骤和回退方式。
> **提供商变更（重要）**：处理表达式已从 Bitiful CoreIX 语法改为**腾讯云图片处理（数据万象）**的 `imageMogr2` 语法——本 fork 只支持一家。因此：
>
> - 附件必须存放在**能理解该语法的桶**（腾讯云 COS）里。否则 provider 会原样返回存储对象，memos 会安全回退到原图（HEIC 在浏览器里显示不出来），并在日志打印 `storage provider did not produce the derivative`（或 `did not answer with the requested format`）；
> - **部署顺序**：先把对象迁到 COS、把存储条目的 endpoint 指过去，**再**部署这个构建。顺序反了会出现"所有 HEIC 都不显示"的窗口期，**包括你现在能看的那些旧照片**（它们当前读的是还留着的 Bitiful S4）；
> - 文中性能、缓存与限制部分的具体数字，是上一轮针对 Bitiful CoreIX 实测得到的，尚未逐条在腾讯云上复测。

- 基线版本：`usememos/memos` @ tag `26.11.3`。本分支的 fork 提交都在它之上；`git describe --tags` 可能显示更近的 fork release tag（如 `26.11.3-c.…`），判断上游基线请看这一行，不要看 `git describe`。`upstream/main` 已到 `26.12.0-rc.1`，本分支刻意只跟稳定线，未跟进预发布线。
- 改动范围：存储层与 file server 的 Go 代码、`store/attachment.go` 清理逻辑、1 个 README、2 个测试文件，外加 fork 的 CI 与文档；不涉及 proto、数据库 schema、前端
- 新增依赖：**无**

---

## 1. 要解决的问题

小米手机拍出的照片是 HEIC。**除 Safari 外的主流浏览器都不支持 HEIC**（caniuse：HEIC 全球覆盖率 14.63%，AVIF 95.36%），而 memos 上传后浏览器里显示为破图。

根因有三条，互相独立：

| 断点 | 位置 | 事实 |
| --- | --- | --- |
| 二进制里没有 HEIC 解码器 | 全仓库 | `go list -deps` 只链入 `image/jpeg`、`image/png`、`image/gif`；真实 HEIC 会得到 `image: unknown format` |
| 上传时的"剥 EXIF 转 JPEG"从未生效 | `server/api/v1/attachment_service_image.go` | `imaging.Decode` 解不了 HEIC，`processAndSaveAttachment` 只记一条 warning 然后原样入库 |
| 缩略图对 HEIC 主动放弃 | `server/fileserver/fileserver.go` | `shouldUseOriginalForThumbnail` 直接返回 true，最终把原始 HEIC 字节以 `Content-Type: image/heic` 发出 |

结果是**上传静默成功、显示静默失败**：两端都不报错，服务端日志里几乎没有痕迹，只有浏览器里一个破图。

### 为什么不本地解码

2C2G 服务器上实测（9.2MP，`GOMAXPROCS=2`，纯 Go 编解码路径）：JPEG q92 峰值 67MB / 418ms，WebP q90 峰值 265MB / 1.23s，**无损 WebP 峰值 446MB / 3.5s（method 6 到 642MB / 17s）**。而仓库允许 3 个并发缩略图，10-bit 照片还会以 `NRGBA64` 让内存翻倍——本地解码会 OOM。无损 WebP 另有否决理由：源已经是有损的，无损不增加信息，只多付 7–9 倍体积。

### 为什么不直连对象存储

官方**试过并主动删掉了**：提交 `38412eb7`（`fix(storage): proxy S3 attachments through authenticated routes (#6210)`）删除了整个 `s3presign` 后台 runner，proto 字段只留墓碑（`reserved "last_presigned_time"`）。理由写在 `attachment_service_storage.go` 里：签名 URL 会**比 memo 可见性变更活得更久**。本改动遵守这个设计：**所有字节仍然经过 memos 的鉴权路由**。

---

## 2. 行为规格

| 请求 | 非 HEIC/HEIF | HEIC/HEIF（且附件在 S3） | HEIC/HEIF（LOCAL/DB 存储） |
| --- | --- | --- | --- |
| `GET /file/attachments/:uid[/:filename]` | 原样（存储对象） | **provider 生成的 display 派生图**（`image/avif`） | 原样（存储对象） |
| `?thumbnail=true` | S3：**provider 生成的 thumb 派生图**（`image/jpeg`）；LOCAL/DB：本地生成 JPEG | **provider 生成的 thumb 派生图**（`image/jpeg`） | 原样（存储对象） |
| `?original=true`（新增） | 原样 | 原样（存储对象，逐字节） | 原样 |

`?original=true` 是新增的逃生门：**裸 URL 在 HEIC 上不再等于"存储里的字节"**，下载原片必须显式带上它。

**作用域**：display 派生图只对 `image/heic` / `image/heif` 启用；缩略图不按 MIME 收窄——只要附件在 S3 且类型受支持（JPEG/PNG/WebP/HEIC/HEIF），`?thumbnail=true` 就由 provider 生成 JPEG 缩略图；LOCAL/DB 仍走本地缩略图。S3 缩略图完全依赖 provider，失败时回退存储对象（不会转本地生成），首次每个尺寸调用一次、之后命中本地 `.v3.jpeg`。

---

## 3. 改动的代码

### 3.1 `provider/storage/s3/s3.go`（+84 / -1）

- 新增 `GetProcessedObjectStream(ctx, key, byteRange, process)`：`process` 是原始 query string（如 `imageMogr2/thumbnail/600x/format/avif`），**在 SigV4 签名之前**追加到请求 query string，因此签名覆盖它。`GetObjectStream` 变成它的空 `process` 包装。
- 新增 `addProcessQuery` 中间件：用 `middleware.Stack.Finalize.Insert(..., "Signing", middleware.Before)` 插入——与仓库已有的 `excludeAcceptEncodingFromSigning` / `forceSignedPayload` 同一套路。追加时**复制 `o.APIOptions` 切片**，避免并发写客户端共享的底层数组。
- 新增 `ErrObjectProcessingRefused`：provider 用 4xx 回答处理请求时归类为"对这张图的判决"；5xx/网络错误保持可重试。由 `isClientError` 判定。

### 3.2 `provider/storage/driver.go`（+11 / -0）

- `Driver` 接口新增 `GetProcessedObjectStream`。
- 别名导出 `ErrObjectProcessingRefused`（与已有的 `ErrRangeNotSatisfiable` 同风格），让 file server 不必 import AWS 类型。

### 3.3 `server/fileserver/fileserver.go`（+245 / -31）

- 新增 `imageDerivative` 描述符与两个实例：`thumbnailDerivative`（`{uid}.v3.jpeg`、`image/jpeg`、S3 时仅 provider，非 S3 时本地生成）与 `displayDerivative`（`{uid}.display.v2.avif`、`image/avif`、仅 provider）。
- 把原来的 `getOrGenerateThumbnail` 主体泛化成 `getOrGenerateDerivative`：**缓存读取 → `.failed` 标记 → 信号量 → 生成 → 写缓存**的顺序与语义完全保留；缩略图缓存改名为 v3，display 路径直接复用同一套缓存机制。
- 新增 `derivativeProducer` / `canProcessRemotely` / `generateRemoteDerivative` / `getAttachmentProcessedBlob`。
- `shouldUseOriginalForThumbnail` 对 HEIC 分支补上注释说明为什么仍然返回原图（走到本地生产者时说明 provider 不可用，本地既不能解码也不该压平广色域）。**LOCAL/DB 存储上 HEIC 的行为与改动前完全一致。**
- `generateThumbnail` 不再自己写缓存文件（写缓存统一由 `getOrGenerateDerivative` 负责），因此少了 `thumbnailPath` 参数与 `os.WriteFile`。
- `serveStaticFile` 增加 display 分支与 `wantOriginal` 参数；`serveAttachmentFile` 解析 `?original=true`。

### 3.4 `store/attachment.go`（+10 / -2）

- `DeleteAttachmentDerivedCaches` 的清理清单加入 v3 缩略图、display 派生图及其 `.failed` 标记，并保留 v2/v1 旧名。该函数的注释明确要求文件名与 `server/fileserver` 保持一致，新增缓存文件必须同步加在这里，否则本地会永久残留孤儿文件。

### 3.5 `server/fileserver/README.md`（+2 / -0）

- 端点清单补 `?original=true`，并新增一条说明 provider 派生图的行为与开关位置。

### 3.6 新增测试

- `provider/storage/s3/s3_process_test.go`（140 行）：5 个测试，覆盖处理参数确实上线、普通读取不带参数、4xx 归类为拒绝、5xx 保持可重试、**以及普通 S3 后端会忽略未知 query 参数**（这条保证把常量开着指向 RustFS/MinIO 也不会坏）。
- `server/fileserver/fileserver_derivative_test.go`：端到端验证 HEIC 附件在 S3 上时，裸 URL 返回 `image/avif`、`?thumbnail=true` 返回 `image/jpeg` 且**产出了本地解码器无法产出的 `.v3.jpeg`**、`?original=true` 逐字节返回原对象、删除附件时两份派生图都被清掉。现有用例只覆盖 HEIC，非 HEIC 的 S3 缩略图没有专门测试。

### 3.7 行数与最初估算的差异（说明）

最初估"约 93 行"。**实际生产代码约 350 行新增**（`driver.go` 11 + `s3.go` 84 + `fileserver.go` 245 + `store/attachment.go` 10），差距来自三点，都是后几轮讨论新增的需求：

1. **缓存语义**：为了 display 也吃上缓存，`getOrGenerateThumbnail` 被泛化成描述符 + 生产者间接层，而不是上一版"直通"；
2. **错误分类**：区分"provider 判决"与"瞬时故障"，与仓库既有的 `.failed` 标记设计对齐；
3. **注释密度**：仓库 lint 要求导出标识符有注释、解释"为什么"，这部分占了不少行。

---

## 4. 参数与开关

参数是**包级常量**，位于 `server/fileserver/fileserver.go`：

```go
remoteThumbnailProcess = "imageMogr2/thumbnail/600x/format/jpg/quality/80"
remoteDisplayProcess   = "imageMogr2/thumbnail/2560x/format/avif/quality/85"
```

- 缩略图用 `format/jpg`：S3 上所有受支持的图片类型都由 provider 生成 JPEG，缓存名 `.v3.jpeg`；LOCAL/DB 仍由本地编码器生成同名缓存，响应 `Content-Type` 固定 `image/jpeg`。
- display 用 `format/avif`：`Content-Type` 必须与之一致（`displayContentType`），否则 `nosniff` 下浏览器不会渲染；AVIF 需要桶开启图片高级压缩。
- 不再带 `cs=srgb`：广色域/HDR 交给 provider 决定。

**完全关闭这个能力**：把两个常量置空后重新编译即可（`process == ""` 时 `canProcessRemotely` 恒为 false，一切回到上游行为）。另一个等价做法是直接换回官方二进制——见第 7 节。

---

## 5. 缓存设计

| 层 | 行为 |
| --- | --- |
| memos 本地磁盘（主力） | `.thumbnail_cache/{uid}.v3.jpeg`（缩略图）与 `.thumbnail_cache/{uid}.display.v2.avif`（display），各带 `.failed` 标记。永久、跨重启；**每张图每个尺寸只调用 provider 一次** |
| 对象存储侧 | 不生成派生对象。腾讯云图片处理是只读转换，桶里保持干净，没有孤儿对象需要清理 |
| 浏览器 | 保持官方 `private, no-store` 不变（这是官方为私有内容的刻意选择；本地缓存已经消除了重复处理成本） |

失败语义：**只有本地解码器的永久判决** `errThumbnailUnsupported` 才写 `.failed` 标记；provider 的 4xx/5xx/网络失败都不写标记（配置或部署问题修复后应能恢复），本次请求回退原图，下次重试。

**参数变更会导致旧缓存被继续使用**：缓存文件名里没有参数指纹。改了常量请同时提升文件名版本（例如 `display.v2` → `display.v3`），并同步 `store/attachment.go` 的清理清单。

---

## 6. 迁移指导：把附件迁到能处理图片的对象存储（腾讯云 COS）

### 6.1 关键前提

**S3 附件的对象键不在 `reference` 列，而在 `payload` 里**（`s3_object.key` + `s3_object.storage_id`）。这意味着：

- 迁移必须**保持对象键完全一致**，数据库不用动；
- 必须**修改同一个 storage 条目的 endpoint / 密钥**，不要新建一个条目。老附件的 `storage_id` 指向原条目，新建条目会让老附件解析回旧配置（或解析失败）。新附件才会用新的默认条目。

### 6.2 步骤

```bash
# 1) 备份数据库（SQLite 就是数据目录里的单个文件）
cp "$DATA/memos_prod.db" "$DATA/memos_prod.db.bak"

# 2) 对拷对象，保持 key 一致（rclone 两个 S3 remote，都是 S3 兼容）
rclone copy rustfs:$BUCKET cos:$BUCKET --checksum --progress

# 3) 校验：对象数量与抽样字节一致
rclone check rustfs:$BUCKET cos:$BUCKET --size-only

# 4) 在 memos 里把原 storage 条目的 S3 配置改为 COS
#    endpoint / region / access key / secret / bucket，通常需要打开 UsePathStyle
#    存储条目 Id 必须保持不变

# 5) 保留 RustFS 与原数据一段时间作为回退
```

### 6.3 迁移后验证清单

- 随机抽 5 个附件下载，字节与原 RustFS 对象一致；
- 未开启派生图时 `?thumbnail=true` 行为与迁移前一致；
- 打开相册时 **memos 进程 CPU 基本不动**（这是成功的标志：解码编码都在腾讯云侧）；
- `{data}/.thumbnail_cache/` 出现 `.v3.jpeg` 与 `.display.v2.avif`。

---

## 7. 上线前必须实测的三件事

这三件事**不需要改代码**，但没做就不该打开这个能力：

| 关卡 | 验什么 | 怎么验 | 不通过的后果 |
| --- | --- | --- | --- |
| **G1** | provider 能否处理你的真实小米 HEIC | 传一张到 COS，在控制台用 URL 预览加 `?imageMogr2/thumbnail/600x/format/jpg/quality/80` 与 `?imageMogr2/thumbnail/2560x/format/avif/quality/85` | 派生图永远失败，回退原图（不崩，但没效果） |
| **G2** | 处理参数能否**随签名**生效 | 用本 fork 直接跑：如果 COS 拒绝，日志会出现 `storage provider did not produce the derivative`（`refused=true`），本次回退原图、不写 `.failed` | 需要改用外部生成器方案 |
| **G3** | 方向与 HDR | 竖拍照片方向是否正确；HDR 照片是否发灰（必要时给 display 也加 `cs=srgb`）；**`w=2560` 是否会把小图放大** | 需要调整参数常量 |

G2 的机制部分已在本仓库离线验证（见第 9 节：参数确实进入签名请求并被发送），但**腾讯云是否接受签名覆盖这些参数只能连真实账号验证**。

---

## 8. 与官方版本的兼容性

改动**只动代码，不动数据格式**：

| 部分 | 是否改动 | 交给官方版本运行 |
| --- | --- | --- |
| 数据库 schema | 否 | 无迁移、无版本变更 |
| `AttachmentPayload` | 否 | 官方照常读出对象键与 `storage_id` |
| 对象存储桶里的对象与键 | 否 | 官方用同一套 S3 配置读同一批键 |
| `.thumbnail_cache/{uid}.v3.jpeg` | 内容来源变为 provider，但仍是 JPEG；文件名从官方 v2 改成 v3 | 官方不认识 v3，会重新生成自己的 v2；无数据影响 |
| `.thumbnail_cache/{uid}.display.v2.avif` | 新增（v1 为旧名） | 官方不认识、永不读取，只是占盘 |

刻意避开了两条会给"交给官方"制造麻烦的路：

1. **没有往 `AttachmentPayload` 加字段**——payload 以 protojson 存储，三个驱动的反序列化器都设了 `DiscardUnknown: true`，官方读到你加的字段不会报错，但**下次写这一行时会静默丢掉它**；
2. **没有在对象存储里生成派生对象**——否则桶里会积累官方不认识的孤儿对象，且官方的删除逻辑不会级联清理。

### 回退到官方版本

```bash
# 用相同版本的官方二进制（跨版本注意：数据库迁移是单向的，先备份再试）
# 可选：清理官方不认识的本地缓存文件
Get-ChildItem "$DATA/.thumbnail_cache" -Filter "*.display.*" | Remove-Item
```

降级后的现象：fork 写的 `.v3.jpeg` / `.display.v2.avif` 官方不读，会被忽略；非 HEIC 图片由官方重新生成自己的 `.v2.jpeg` 缩略图，显示不受影响；没有缓存的 HEIC 退回破图，lightbox 的 HEIC 也破图。

---

## 9. 测试情况

已执行（`CGO_ENABLED=0`，Go 1.27.0）：

| 命令 | 结果 |
| --- | --- |
| `go build ./server/fileserver/... ./provider/storage/... ./store/...` | 通过 |
| `go vet ./server/fileserver/... ./provider/storage/s3/...` | 通过 |
| `go test ./provider/storage/s3/...` | 5 个新测试全部通过 |
| `go test ./server/fileserver/...` | 通过（既有测试 + 1 个新端到端测试） |
| `go test ./provider/...` | 通过 |
| `go test ./server/...` | `server`、`server/api/v1`、`server/api/v1/test`、`server/auth`、`server/fileserver`、`server/mcp`、`server/test` 全部通过 |
| `go test ./store/test/...` | 6 个失败，**与未修改的 HEAD 逐一对齐**（用干净的 `git worktree` 跑过基线对比，失败集合完全一致，新增数为 0） |

环境性失败（**与本改动无关**，均非新引入）：

- `store/test` 与 `server/frontend` 的失败原因都是同一句：`TempDir RemoveAll cleanup: unlinkat ... memos_prod.db: The process cannot access the file because it is being used by another process.` —— Windows 上 SQLite 未及时关闭导致 `t.TempDir()` 清理失败；基线复现；
- `store/...` 中依赖 Testcontainers 的用例因 Docker 未运行而跳过。

未执行（均为环境限制，不是代码问题）：

- **`go test -race`**：`-race` 依赖 cgo，而本机没有 C 编译器（`cgo: C compiler "gcc" not found`），因此竞态检测**未能运行**。这是一项待补的检查，请在装有 C 工具链的环境执行：
  ```bash
  go test -race ./server/fileserver/... ./provider/...
  ```
  与并发相关的风险点已在实现时规避：`GetProcessedObjectStream` 追加中间件前**复制** `o.APIOptions` 切片（`o.APIOptions` 与客户端的选项共享底层数组，并发 append 会写坏共享数组）；派生图的缓存读写沿用上游既有的"后写覆盖、内容相同"模式，未引入新的共享状态。
- `golangci-lint run` —— 本机未安装（AGENTS.md 要求的另一项检查）：
  ```bash
  golangci-lint run
  ```
- 前端检查 —— 本改动不涉及前端。

---

## 10. 同步上游 SOP

本节是**流程**，不是脚本。每次同步由 AI 按下面的步骤执行，人工只在"冲突"和"main 无法快进"两种情况下介入。

### 10.1 一次性前提（已配置好，无需重复）

| 项 | 值 |
| --- | --- |
| `origin`（自己的 fork） | `git@github.com:yoookas/memos.git`，可读可写（旧名 `shinyes/memos` 仍会重定向） |
| `upstream`（官方） | `git@github.com:usememos/memos.git`，**push 地址为 `DISABLED`**（本地拦截，改动永远不会流向官方） |
| `remote.pushDefault` | `origin`（裸 `git push` 只去自己的 fork） |
| `rerere.enabled` / `rerere.autoupdate` | `true`（同一处冲突解过一次后自动复用） |
| **约定** | `main` 只做 `--ff-only`；默认跟 `upstream/main`，也可固定在指定稳定 tag（本轮 `26.11.3`）。所有改动在 `feat/object-storage-image-derivatives` 分支上 |

### 10.2 每次你要说的话

正常同步：

```text
读 Readme2.md 第 10 节，按 SOP 同步上游。
```

同步并推送：

```text
读 Readme2.md 第 10 节，按 SOP 同步上游，完成后推送到 origin。
```

出现冲突、你想让 AI 代解时：

```text
Readme2.md 第 10 节，rebase 停在冲突状态。请解决冲突后继续，
并说明每一处冲突你选择了哪一边、为什么。
```

### 10.3 执行步骤

```bash
# 步骤 0 — 预检。工作树必须干净（有未提交改动就停下问人，不要 stash 后硬跑）
git status --short
# 左边必须是 0（main 没有自己的提交）；右边 >0 表示 main 固定在较早的稳定 tag
git rev-list --left-right --count upstream/main...main

# 步骤 1 — 拉上游（只读，含 tag）
git fetch upstream --tags --prune

# 步骤 2 — 选定本轮基线：默认跟 upstream/main；跟稳定线时写目标 tag
TARGET=26.11.3   # 或 upstream/main
git checkout main
git merge --ff-only --no-stat "$TARGET"
# 若报错：说明 main 上有自己的提交，破坏了只快进的约定 → 停下问人，不要强推

# 步骤 3 — 把自己的改动重放到目标基线之上
git checkout feat/object-storage-image-derivatives
git rebase "$TARGET"
# 若冲突：走 10.4

# 步骤 3.5 — 把镜像基线版本改成同一个 TARGET
# 编辑 .github/workflows/fork-image.yml 的 FORK_BASE_VERSION，与 TARGET 一致

# 步骤 4 — 验证（同步结果必须仍然能构建并通过测试）
go build ./server/fileserver/... ./provider/storage/... ./store/...
go vet   ./server/fileserver/... ./provider/storage/s3/...
go test  ./server/fileserver/... ./provider/storage/...
# 有 C 工具链的环境再补：go test -race ./server/fileserver/... ./provider/storage/...
# 有 golangci-lint 的环境再补：golangci-lint run

# 步骤 5 — 推送（仅当用户要求）
git push origin main
git push --force-with-lease origin feat/object-storage-image-derivatives
# rebase 改写了提交，分支必须用 --force-with-lease（不要用 --force）
# 绝不推送 tag：git push --tags 或 git push origin <tag> 会产生 push 事件，
# 而上游 release.yml 监听 [1-9][0-9].*，会在 fork 上启动一个缺密钥的发布运行
```

### 10.4 冲突处理

```bash
git status                    # 冲突文件清单
# 逐个编辑解决，然后：
git add <文件>
git rebase --continue
# 放弃本次同步：
git rebase --abort
```

`rerere` 已开启：**同一处冲突只要解过一次，下次自动复用解法**，不需要再次人工介入。所以人工成本只发生在"上游第一次以新方式改动了你改过的代码"。

解决冲突时的判断原则（按优先级）：

1. 上游的新结构优先——跟着上游的写法改自己的代码，不要把自己的旧结构塞回去；
2. 本改动的三条不变量不能丢：处理参数必须在**签名前**注入（`provider/storage/s3/s3.go`）、派生图缓存文件名必须与 `store/attachment.go` 的清理清单一致、`?original=true` 必须仍返回存储对象；
3. 拿不准就停下问人，不要猜测。

### 10.5 完成后的自检

```bash
git log --oneline upstream/main..HEAD     # 只应列出自己的提交
git log --oneline HEAD.."$TARGET"         # 应为空（已同步）
git diff "$TARGET"...HEAD --stat          # 自己的改动足迹
git log -1 --oneline main                 # main 应等于 $TARGET
```

### 10.6 预期冲突面

这些是上游的活跃文件，也是本改动挂接的地方，冲突大概率发生在这里：

| 文件 | 冲突形态 |
| --- | --- |
| `server/fileserver/fileserver.go` | 改动最大（+197 行），`serveStaticFile` / 派生图管线被上游重构时最易冲突 |
| `provider/storage/s3/s3.go` | 上游新增签名中间件或改 `GetObjectStream` 时 |
| `provider/storage/driver.go` | `Driver` 接口被扩展时，把 `GetProcessedObjectStream` 重新挂上 |
| `store/attachment.go` | `DeleteAttachmentDerivedCaches` 的清理清单被改动时（**必须保持文件名一致**） |
| `server/fileserver/README.md` | 端点清单被改写时 |

随时可以看上游动没动你的文件：

```bash
git log --oneline upstream/main -- server/fileserver/fileserver.go provider/storage/s3/s3.go
```

**别攒着**：上游动过这几个文件就当天同步，冲突通常只有几行；攒三个月再 rebase 等于重写。

### 10.7 退出条件

**如果上游自己加上了 HEIC 支持**（引入解码器，或提供类似的对象存储处理机制），就应当**删掉本改动、改跟官方走**：`git checkout main`，删除 `feat/object-storage-image-derivatives` 分支（或留作参考）。这个 fork 分支存在的唯一理由是上游缺这块能力。

---

## 11. 已知限制

1. **原图仍带 GPS**：腾讯云图片处理只在输出派生图时删 Exif，**不改桶内原图**；而 memos 的 HEIC 上传路径依旧无法剥 EXIF（没有解码器）。这一点与改动前一致，不是新引入的问题。要连原片也不留位置信息需要单独处理。
2. **HEIC 里的动态照片不会被识别**：动态照片检测只在 `image/jpeg` / `image/jpg` 上触发。
3. **display 派生图不缓存到对象存储**：这是刻意的（避免孤儿对象），代价是换设备/清缓存后每个尺寸会重新调用一次 provider。
4. **参数改常量需重编译**，且改参数要手动提升缓存文件名版本（见第 5 节）。
5. **裸 URL 语义变化**：HEIC 上不再等于"存储里的字节"；需要原片请带 `?original=true`。归档不受影响——导出/导入走服务端直读存储（`GetAttachmentBlob`），不经过 `/file` 路由。
6. **G1/G2/G3 未在真实腾讯云账号上验证**（见第 7 节）。
7. **所有 S3 图片的缩略图都会调用 provider**：不只 HEIC；首次每个尺寸一次，之后命中本地 `.v3.jpeg`。provider 失败时回退存储对象，不会转本地生成。

---

## 12. 仓库状态与提交

改动**已提交**在分支 `feat/object-storage-image-derivatives` 上。本轮 `main` 固定到稳定 tag `26.11.3`；`upstream/main` 已推进到 `26.12.0-rc.1`，所以 `git rev-list --left-right --count upstream/main...main` 不再是 `0 0`——这是刻意只跟稳定线的结果，不是 `main` 上有了自己的提交。

rebase 会改写每个提交的哈希，当前提交以 `git log --oneline 26.11.3..HEAD` 为准；rebase 和每次发版都会改写或增加提交，所以这里不记数量。逻辑上按关注点分成存储层、file server、store 清理、CI/文档几组；file server 组依赖存储层组（用到 `GetProcessedObjectStream` 与 `ErrObjectProcessingRefused`），顺序不能颠倒。

工作树里剩下的两个未跟踪目录已加进**本地**排除文件 `.git/info/exclude`，不会产生任何跟踪改动、永远不与上游冲突：

| 路径 | 内容 | 处理 |
| --- | --- | --- |
| `.heic-poc/` | 前期调研工具（`probe.exe` 探测 HEIC、`bench.exe` 编码基准、合成样本） | 已在排除列表；G1/G3 验证时可继续用 |
| `.heic-poc-cache/` | Go 模块与构建缓存（约 2.8 GB） | 已在排除列表；纯缓存，可安全删除（下次构建重新下载） |

本轮 rebase 已提交。首次推送时 `origin` 上还是旧基线；推送会触发镜像构建（见第 13 节）。rebase 改写了历史，必须用 `--force-with-lease`：

```bash
git push --force-with-lease origin feat/object-storage-image-derivatives
```

---

## 13. 镜像构建与部署

上游的 `build-canary-image.yml` **在 fork 上无法使用**：它只监听 `push: branches: [main]`（本 fork 的 `main` 固定在上游稳定 tag），并硬编码推送到 `neosmemo/memos`（Docker Hub）和 `ghcr.io/usememos/memos`，还要 `DOCKER_HUB_*` 密钥——fork 对这两个命名空间没有写权限，也没有这些密钥。所以本 fork 自建了 [.github/workflows/fork-image.yml](.github/workflows/fork-image.yml)。

### 触发条件

- 推送到 `feat/object-storage-image-derivatives` 分支；
- **纯 `.md` 提交被忽略**（`paths-ignore: ['**.md']`），改本文档不会重建镜像；
- 手动 dispatch 需要工作流文件存在于默认分支才会出现在 Actions UI 里，而本 fork 的 `main` 固定在上游稳定 tag（本轮 `26.11.3`），所以实际以推送触发为准。

### Tag 规则

```
<fork 基线 tag>-c.<构建日期 YY.MM.DD, UTC>.<运行号>
例：26.11.3-c.26.12.04.23
```

「fork 基线 tag」写在 `.github/workflows/fork-image.yml` 的 `FORK_BASE_VERSION`，必须与本轮 rebase 的 `TARGET` 一致。它不再取上游最新 release，所以 `26.11.3` 基线的构建不会被标成 `26.12.0-rc.1`；镜像名只表示"基于哪条上游 tag"。

各部分的理由：

| 部分 | 作用 |
| --- | --- |
| 构建日期 | 说明镜像哪天构建的——运行号做不到这件事 |
| 运行号 | 保证同一天多次构建不撞 tag；工作流级单调递增，永不重复 |

**前缀问题（重要）**：tag 刻意不加 `fork-` 前缀。代价是上游改用 CalVer 之后，tag 形如 `26.11.3-c.26.12.04.23`——**以两位数字开头**，而 `[1-9][0-9].*` 正是触发上游发布工作流的 glob。之所以仍可接受：**tag 由 `gh release create` 通过 API 创建，而 API 建 ref 不产生 `push` 事件**，只有 git 推送 tag 才会。因此唯一的纪律是**永不推送 tag**（见下方运维提示）。首次验证：本 fork 上由 API 创建的 tag 没有触发任何额外汇作流运行。

镜像 tag 的基线版本是手写的 `FORK_BASE_VERSION`，同步上游时必须和 `TARGET` 一起改，否则镜像名会指向错误的发布线。它只表示"基于哪条上游 tag"，不等于"恰好是那个发版"。（`scripts/release_version.sh` 只接受 CalVer，所以本 fork 的 tag 官方工具链不认，这是刻意的。）

### 产出

| 位置 | 内容 |
| --- | --- |
| GHCR | `ghcr.io/yoookas/memos:<完整 tag>` 与 `:<运行号>`，指向同一 manifest list（amd64 + arm64）。早期版本还有个滚动的 `:fork` 别名，已去掉——导入旧 tar 时它会覆盖本机的同名标签 |
| GitHub Release | 同名 tag 的 Release，附件 `memos-<tag>-amd64.tar.gz`（约 27 MB）、`memos-<tag>-arm64.tar.gz`（约 26 MB）、`SHA256SUMS.txt` |

**tar 文件名带完整版本号**，例如 `memos-v0.31.0-c.26.10.04.5-amd64.tar.gz`，这样多次构建的下载文件放在同一个目录里也能分辨。代价是 `releases/latest/download/<文件名>` 这个固定链接不再固定（文件名随版本变化），下载时必须知道版本号——Release 页面和 `SHA256SUMS.txt` 里都有。

保留最近 **10** 个 Release（改 `Trim old fork releases` 步骤里的 `KEEP`，设 `0` 表示全部保留）。更早的镜像仍可按自己的 tag 从 GHCR 拉取，只是可下载的 tar 附件会过期。

### 部署

```bash
# 走 GHCR（包需为 public，或先 docker login ghcr.io）
docker pull ghcr.io/yoookas/memos:26.11.3-c.26.12.04.23
```

```bash
# 或离线加载（从 Release 页面下载对应版本的 tar）
sha256sum -c SHA256SUMS.txt
gunzip -c memos-v0.31.0-c.26.10.04.6-amd64.tar.gz | docker load
# 载入后镜像只带一个标签，可直接写进 compose：
#   ghcr.io/yoookas/memos:26.11.3-c.26.12.04.23   ← 推荐写进 compose：固定、可追溯

```

镜像保持上游布局：端口 **5230**、非 root 用户、单二进制内嵌 SPA。它**不改数据库也不改对象存储**，可直接接管现有数据目录（见第 8 节）。

### 运维提示

- **重跑同一个 run 是安全的**：`run_number` 不变，release 步骤检测到 Release 已存在时覆盖附件而不是失败。
- **永不推送 tag**——这是本方案唯一的安全依赖。`git push origin <tag>` 和 `git push --tags` 都会产生 `push` 事件，而上游 `release.yml` 监听 `[1-9][0-9].*`；等上游改用 CalVer，本 fork 的 tag（`26.10-c.…`）与上游自己的 tag 都会落进这个模式，那些运行会在 fork 上启动却缺少密钥而失败。同步上游只用 `git fetch upstream --tags`（只读）。API 创建 tag（`gh release create`）不触发 `push` 事件，所以工作流自身是安全的。
- 容器内嵌版本号是 `26.10` 这类开发版号（按 HEAD 提交日期推出，上游约定），与 fork 的 Release tag 不是一回事。
