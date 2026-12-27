# InkBoard 后端

InkBoard 后端负责为 ESP32 墨水屏生成画面，并提供用于管理设备、内容和账号的网页后台。后端基于 TypeScript 和 Hono 开发，数据存储使用 Node.js 内置的 SQLite，无需单独安装数据库。

相关文档：

- 使用方法与配网步骤：[docs/使用说明.md](../docs/使用说明.md)
- 固件：[firmware/README.md](../firmware/README.md)

## 部署

### 使用 Docker（推荐）

将 `server` 目录（或部署包）复制到 NAS，在该目录下执行：

```bash
docker compose up -d --build
```

首次启动需要拉取 Node.js 镜像并安装依赖，耗时约数分钟；后续启动仅需数秒。启动完成后，在浏览器中访问 `http://NAS的IP:8080`，并按提示创建管理员账号。墨水屏配网时填写的服务器地址与此相同。

镜像仅包含编译后的代码、生产依赖，以及 `assets/` 目录下的字体、节假日数据和词库。开发阶段用于字体对比的微软字体已通过 `.dockerignore` 排除，不会打包到镜像中。

#### 常用命令

| 操作 | 命令 |
|---|---|
| 启动或更新 | `docker compose up -d --build` |
| 查看日志 | `docker compose logs -f` |
| 停止 | `docker compose down` |

#### 配置项

- **端口**：默认为 8080。如果启动时提示 `port is already allocated`，说明该端口已被占用。此时在 `docker-compose.yml` 所在目录新建 `.env` 文件，写入 `INKBOARD_PORT=8090`（可替换为任意空闲端口），然后重新执行启动命令。后台访问地址和设备中的服务器地址需同步修改为新端口。
- **时区**：默认为 `Asia/Shanghai`，日期和刷新时间均以此为准，可在 `docker-compose.yml` 中修改。
- **镜像源**：在中国大陆拉取镜像较慢时，可在 `docker-compose.yml` 中取消 `NODE_IMAGE` 和 `NPM_REGISTRY` 两行的注释，改用 DaoCloud 和 npmmirror 源；同时删除其下方原有的 `NPM_REGISTRY: https://registry.npmjs.org`，避免键名重复。

#### 数据与备份

所有数据均保存在 `./data/` 目录的 SQLite 数据库 `inkboard.db` 中，包括账号、设备、内容和照片。升级或重建容器不会影响该目录。

备份时复制整个 `data` 目录即可。数据库启用了 WAL 模式，运行期间会产生 `inkboard.db-wal` 等附属文件，建议先停止服务再复制，以确保数据完整。

#### 升级

使用新版本代码覆盖原有文件（保留 `data` 目录），然后重新执行 `docker compose up -d --build`。

`docker-compose.yml` 中设置了 `pull_policy: build`，每次启动都会先构建镜像，因此通过 NAS 的 Docker 管理界面重新启动项目同样会应用新代码。依赖未发生变化时会使用构建缓存，通常十余秒即可完成。

#### 制作部署包

在仓库根目录执行以下命令。`release/` 目录已被 `.gitignore` 忽略，不会提交到仓库。

```powershell
New-Item -ItemType Directory -Force release | Out-Null
git archive --format=zip -o release\inkboard-docker-20261006.zip HEAD:server
```

### 使用 Node.js 直接运行

需要 Node.js 22.5 或更高版本，推荐使用 24。在 `server` 目录下执行：

```powershell
npm install
npm run build; npm start
```

运行后端的计算机需要与墨水屏处于同一局域网。首次运行时，Windows 防火墙会弹出提示，请勾选“专用网络”并允许访问。

### 公网访问

后端仅提供 HTTP 服务。如需从公网访问，应部署反向代理并启用 HTTPS。以 Caddy 为例：

```
board.example.com {
    reverse_proxy 192.168.1.10:8080
}
```

设备配网时，服务器地址填写 `https://board.example.com`。

配置反向代理时需注意以下事项：

- **证书**：固件内置 38 个常用根证书（包括 Let's Encrypt、Google、Amazon、DigiCert、Sectigo、GlobalSign 等，见 `firmware/src/cert_bundle.cpp`），支持主流证书颁发机构签发的证书，不支持自签名证书。
- **响应内容**：请勿压缩 `/api/render` 的响应，也不要修改 `ETag` 响应头。否则画面未变化时设备无法获得 304 响应，每次唤醒都会重新下载画面。这不影响显示效果，但会增加耗电。

### 环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `PORT` | `8080` | 监听端口 |
| `DATA_DIR` | `./data` | 数据库所在目录 |
| `TZ` | 系统时区 | 时区，例如 `Asia/Shanghai` |

## 开发

```powershell
npm run dev            # 开发模式，代码变更后自动重启
npm test               # 运行测试
npx tsc --noEmit -p .  # 类型检查
```

### 辅助脚本

| 脚本 | 用途 |
|---|---|
| `scripts/bench-render.ts` | 测量各布局的渲染耗时 |
| `scripts/render-gallery.ts` | 使用示例内容渲染各布局的预览图，输出到仓库根目录的 `pic/` |
| `scripts/export-firmware-calendar.ts` | 生成固件离线日历所需的数据 |
| `scripts/make-fonts.py` | 将大字号字体栅格化为点阵字体 |

### 代码结构

| 位置 | 内容 |
|---|---|
| `src/server.ts`、`src/app.ts` | 程序入口与路由 |
| `src/api/` | 设备接口：`compat.ts` 兼容 InkSight 固件，`v1.ts` 为新协议 |
| `src/deviceFrame.ts` | 确定屏幕当前显示的内容：播放列表 → 布局 → 画面 |
| `src/screens/` | 布局实现，每个布局对应一个文件 |
| `src/data/` | 数据模块：设备设置、按屏幕存储的内容与同步、留言、照片、天气、节假日和账号；单词相关功能位于 `src/data/vocab/` |
| `src/render/` | 画布、点阵字体、抖动处理，以及 2bpp、BMP 和预览用 PNG 的输出 |
| `src/admin/` | 网页后台 |
| `src/scope.ts` | 当前用户与屏幕的作用域，内容按屏幕存储，详见文件开头的注释 |
| `assets/` | 字体、节假日数据和内置英语词库 |

### 数据模型

- **账号隔离**：各账号的屏幕、照片和留言相互不可见。首个注册的账号为管理员。
- **按屏幕存储**：待办、倒数日、日程订阅、照片选择、天气城市等内容归属于具体屏幕，存储键为 `d:<MAC>:<key>`。
- **多屏同步**：可将多块屏幕的同一布局绑定为同步组，修改其中一块屏幕的内容后，组内其他屏幕同步更新。同步组信息的存储键为 `u:<用户ID>:sync:<布局>`。
- **设备绑定**：新设备首次连接时显示 6 位配对码。如果后台仅有一个账号，设备将自动绑定到该账号。

## 设备接口

| 接口 | 用途 |
|---|---|
| `POST /api/device/{mac}/token` | 注册设备并获取 token |
| `POST /api/device/{mac}/claim-token` | 上报设备配网时生成的配对码 |
| `POST /api/device/{mac}/heartbeat` | 上报电池电压和信号强度 |
| `GET /api/config/{mac}` | 查询设备是否保持唤醒（实时模式） |
| `GET /api/render?...` | 获取一帧画面，格式为 2bpp 或 1 位 BMP |
| `GET /api/holidays/{year}` | 获取离线日历使用的节假日数据 |
| `POST /api/v1/register`、`GET /api/v1/frame` | v1 协议，每次请求返回一帧画面，内容未变化时返回 304 |
| `GET /healthz` | 健康检查 |

前五个接口用于兼容 InkSight 固件，InkBoard 固件目前也使用这组接口。

### 画面接口的响应头

`GET /api/render` 的响应包含以下响应头：

| 响应头 | 说明 |
|---|---|
| `X-Refresh-Minutes` | 距下次唤醒的分钟数，供 InkSight 固件使用 |
| `X-Next-Wake` | 下次唤醒的时刻（Unix 时间戳，单位为秒），供 InkBoard 固件使用 |
| `X-Orientation` | 屏幕方向：`0` 横向，`1` 纵向，`2` 横向倒置，`3` 纵向倒置；固件据此绘制离线日历 |
| `X-Mode-Id` | 当前布局的标识 |
| `ETag` | 画面内容的标识；请求携带相同的 `If-None-Match` 时返回 304 |

### 节假日接口的响应格式

`GET /api/holidays/{year}` 返回纯文本，每行对应一天：`YYYYMMDD 1` 表示休假，`YYYYMMDD 2` 表示调休上班。数据范围包括上一年 12 月。该年度安排尚未公布时返回 404。

## 字体

- **正文**：文泉驿点阵宋体（12 像素和 16 像素）与 Fusion Pixel。
- **大字号**：霞鹜文楷、思源黑体、Inter 和 Barlow Condensed，由 `scripts/make-fonts.py` 按固定像素字号栅格化为点阵字体。霞鹜文楷另有日文和韩文补充字形（`*-extra`），加载时自动合并。

各字体的许可证见 `assets/fonts/`。
