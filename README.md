# InkBoard

InkBoard 是一套自托管的家用墨水屏看板系统，由后端服务和 ESP32 固件两部分组成。后端部署在 NAS 或局域网内的计算机上，负责生成画面；墨水屏设备定时唤醒、获取画面并刷新显示，随后进入深度睡眠，适合电池供电。

固件内置离线月历，与服务器渲染的月历逐像素一致。网络或后端不可用时，设备自动切换为离线月历。

## 主要特性

- **17 种布局**：涵盖日历、天气、相框、待办、课程表、古诗词、外语单词等，均提供横版和竖版。
- **原生分辨率渲染**：文字使用点阵字体按屏幕原生分辨率绘制，不经缩放，小字号仍保持清晰；照片按屏幕支持的颜色进行抖动处理。
- **多用户、多屏幕**：各账号的数据相互隔离，每块屏幕拥有独立的播放列表和内容，也可按布局在多块屏幕之间同步。
- **网页后台**：适配手机浏览器，用于管理设备、内容和账号。
- **部署简单**：数据存储使用 Node.js 内置的 SQLite，无需单独安装数据库，支持通过 Docker Compose 部署。

## 仓库结构

| 目录 | 内容 |
|---|---|
| [`server/`](server/README.md) | 后端服务与网页后台，基于 TypeScript 和 Hono |
| [`firmware/`](firmware/README.md) | 设备固件，基于 [InkSight](https://github.com/datascale-ai/inksight) 固件修改，支持 ESP32-C3、ESP32-WROOM-32E 和 ESP32-S3 |
| [`docs/使用说明.md`](docs/使用说明.md) | 用户手册，涵盖后端部署、固件烧录、配网和日常使用 |
| `pic/` | 实物照片和布局预览图 |

## 快速开始

### 1. 部署后端

需要 Docker：

```bash
cd server
docker compose up -d --build
```

启动完成后，在浏览器中访问 `http://服务器IP:8080`，并按提示创建管理员账号。也可以不使用 Docker，直接通过 Node.js 运行（推荐 Node.js 24），详见[后端文档](server/README.md)。

### 2. 烧录固件

需要 [PlatformIO](https://platformio.org/)。根据屏幕型号选择对应的编译环境：

```bash
cd firmware
pio run -e epd_398_se0398nz07a0_c3_promini -t upload   # 3.98 寸
pio run -e epd_42_hink_ssd1683_c3_promini -t upload    # 4.2 寸
```

其他屏幕和开发板的编译环境见[固件文档](firmware/README.md#支持的屏幕)。

### 3. 配置网络

固件烧录完成后，屏幕会显示设备的 WiFi 热点名称。使用手机连接该热点，填写家庭 WiFi 信息和后端服务器地址即可。详细步骤见[使用说明](docs/使用说明.md)。

## 支持的屏幕

以下屏幕已通过实机验证：

| 屏幕 | 分辨率 | 颜色 | 备注 |
|---|---|---|---|
| 3.98 寸 SE0398NZ07 | 768×552 | 黑白黄红 | A0、A1 两个版本均已验证 |
| 4.2 寸 HINK SSD1683 | 400×300 | 黑白红 | |
| 4.2 寸 UC8176 | 400×300 | 黑白红 | 驱动移植自 EPD-nRF5 |
| 5.83 寸 UC8179 | 648×480 | 黑白红 | 使用 WROOM-32E 开发板验证 |

以下屏幕已完成适配，但尚未经过实机验证：

| 类型 | 屏幕 |
|---|---|
| 七色、六色 | 5.65 寸七色、7.3 寸七色、7.3 寸六色（Spectra 6）；目前仅使用黑、白、黄、红四种颜色 |
| 黑白黄红 | 4.2 寸、5.83 寸 JD79665、7.5 寸 JD79665 |
| 黑白红 | 4.2 寸（WFT0420CZ15、SSD1680）、5.83 寸 V1（600×448）、7.5 寸、7.5 寸 V1（640×384）、7.5 寸 HD（880×528）、9.7 寸电子价签屏 |
| 黑白 | 4.2 寸、5.83 寸、7.5 寸的多种型号，以及 GxEPD2 库支持的 3.97 寸至 13.3 寸的多款屏幕 |

2.9 寸屏幕尺寸过小，无法容纳现有版面，暂未适配。各屏幕的具体型号、编译环境和驱动说明见[固件文档](firmware/README.md#支持的屏幕)。

### 外壳与硬件参考

- 3.98 寸黑白黄红屏幕的 3D 打印外壳与硬件：<https://makerworld.com.cn/zh/models/3248056>
- 4.2 寸黑白红屏幕的 3D 打印外壳与硬件：<https://makerworld.com.cn/zh/models/2462405>

## 实物展示

![三块不同尺寸的屏幕](pic/photos/family-1.jpg)

从左至右依次为：5.83 寸黑白红（古诗词）、4.2 寸黑白红（年度进度）、3.98 寸黑白黄红（日期牌）。

| | |
|---|---|
| ![](pic/photos/398-datecard.jpg)<br>3.98 寸 · 日期牌 | ![](pic/photos/398-weather.jpg)<br>3.98 寸 · 天气 |
| ![](pic/photos/398-poetry.jpg)<br>3.98 寸 · 古诗词 | ![](pic/photos/398-yearprogress.jpg)<br>3.98 寸 · 年度进度 |
| ![](pic/photos/398-photo.jpg)<br>3.98 寸 · 相框（照片按四色抖动） | ![](pic/photos/42-yearprogress.jpg)<br>4.2 寸 · 年度进度 |
| ![](pic/photos/583-weather.jpg)<br>5.83 寸 · 天气 | ![](pic/photos/583-words.jpg)<br>5.83 寸 · 外语单词 |

![三块 3.98 寸屏幕](pic/photos/398-trio.jpg)

三块 3.98 寸屏幕，分别显示外语单词、相框和日期牌。

![三块屏幕合影](pic/photos/family-2.jpg)

## 布局预览

以下预览图由后端生成。留言、日程、待办等内容为示例数据，天气、行情和资讯为生成时获取的联网数据。在 `server` 目录下运行 `npx tsx scripts/render-gallery.ts` 可重新生成预览图（已有的 `photo-*.png` 不会被覆盖）。

### 横版

左列为 3.98 寸屏幕（768×552，黑白黄红），右列为 4.2 寸屏幕（400×300，黑白红）。日历布局包含农历、节气、干支，以及法定节假日的休假和调休标记。

| 布局 | 3.98 寸 | 4.2 寸 |
|---|---|---|
| 日历 | <img src="pic/calendar-398.png" width="384"> | <img src="pic/calendar-42.png" width="200"> |
| 日期牌 | <img src="pic/datecard-398.png" width="384"> | <img src="pic/datecard-42.png" width="200"> |
| 天气 | <img src="pic/weather-398.png" width="384"> | <img src="pic/weather-42.png" width="200"> |
| 相框 | <img src="pic/photo-398.png" width="384"> | <img src="pic/photo-42.png" width="200"> |
| 年度进度 | <img src="pic/yearprogress-398.png" width="384"> | <img src="pic/yearprogress-42.png" width="200"> |
| 倒数日 | <img src="pic/countdown-398.png" width="384"> | <img src="pic/countdown-42.png" width="200"> |
| 留言板 | <img src="pic/messages-398.png" width="384"> | <img src="pic/messages-42.png" width="200"> |
| 待办作业 | <img src="pic/todo-398.png" width="384"> | <img src="pic/todo-42.png" width="200"> |
| 古诗词 | <img src="pic/poetry-398.png" width="384"> | <img src="pic/poetry-42.png" width="200"> |
| 外语单词 | <img src="pic/words-398.png" width="384"> | <img src="pic/words-42.png" width="200"> |
| 月相黄历 | <img src="pic/almanac-398.png" width="384"> | <img src="pic/almanac-42.png" width="200"> |
| 日程 | <img src="pic/agenda-398.png" width="384"> | <img src="pic/agenda-42.png" width="200"> |
| 课程表 | <img src="pic/timetable-398.png" width="384"> | <img src="pic/timetable-42.png" width="200"> |
| 看板 | <img src="pic/dashboard-398.png" width="384"> | <img src="pic/dashboard-42.png" width="200"> |
| 一言 | <img src="pic/hitokoto-398.png" width="384"> | <img src="pic/hitokoto-42.png" width="200"> |
| 行情 | <img src="pic/market-398.png" width="384"> | <img src="pic/market-42.png" width="200"> |
| 资讯 | <img src="pic/news-398.png" width="384"> | <img src="pic/news-42.png" width="200"> |

### 竖版

所有布局均提供竖版。在后台的“设备”页面将屏幕方向设为纵向，并将屏幕逆时针旋转 90° 放置即可；离线月历会同步切换为竖版。以下为 3.98 寸屏幕的竖版效果（552×768）。

| | | | |
|---|---|---|---|
| <img src="pic/portrait/calendar-398.png" width="180"><br>日历 | <img src="pic/portrait/datecard-398.png" width="180"><br>日期牌 | <img src="pic/portrait/weather-398.png" width="180"><br>天气 | <img src="pic/portrait/photo-398.png" width="180"><br>相框 |
| <img src="pic/portrait/yearprogress-398.png" width="180"><br>年度进度 | <img src="pic/portrait/countdown-398.png" width="180"><br>倒数日 | <img src="pic/portrait/messages-398.png" width="180"><br>留言板 | <img src="pic/portrait/todo-398.png" width="180"><br>待办作业 |
| <img src="pic/portrait/poetry-398.png" width="180"><br>古诗词 | <img src="pic/portrait/words-398.png" width="180"><br>外语单词 | <img src="pic/portrait/almanac-398.png" width="180"><br>月相黄历 | <img src="pic/portrait/agenda-398.png" width="180"><br>日程 |
| <img src="pic/portrait/timetable-398.png" width="180"><br>课程表 | <img src="pic/portrait/dashboard-398.png" width="180"><br>看板 | <img src="pic/portrait/hitokoto-398.png" width="180"><br>一言 | <img src="pic/portrait/market-398.png" width="180"><br>行情 |
| <img src="pic/portrait/news-398.png" width="180"><br>资讯 |  |  |  |

## 许可证

本项目采用 [GPL-3.0](LICENSE) 许可证。固件基于 InkSight（MIT）修改，月历部分移植自 EPD-nRF5（GPL-3.0），因此项目整体以 GPL-3.0 发布。字体、节假日数据、词库等第三方内容的来源与许可见 [NOTICE.md](NOTICE.md)。
