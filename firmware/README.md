# InkBoard 固件

InkBoard 固件运行于 ESP32 墨水屏设备，基于 InkSight 固件修改。其工作流程为：唤醒设备，连接 WiFi，从后端获取一帧画面并刷新显示，随后进入深度睡眠，直至下一次定时唤醒。

相关文档：

- 使用方法与配网步骤：[docs/使用说明.md](../docs/使用说明.md)
- 后端：[server/README.md](../server/README.md)

## 参考硬件

主要开发和验证环境为 ESP32-C3 promini 开发板，搭配以下屏幕：

| 屏幕 | 编译环境 |
|---|---|
| 3.98 寸 SE0398NZ07 A0，768×552，黑白黄红 | `epd_398_se0398nz07a0_c3_promini` |
| 3.98 寸 SE0398NZ07 A1，768×552，黑白黄红 | `epd_398_se0398nz07a1_c3_promini` |
| 4.2 寸 HINK SSD1683，400×300，黑白红 | `epd_42_hink_ssd1683_c3_promini` |

3.98 寸屏幕的 A1 版本使用 JD79661 驱动芯片，排线上印有“A1”字样。

其他屏幕和开发板的编译环境见[支持的屏幕](#支持的屏幕)。

## 编译与上传

编译需要 [PlatformIO](https://platformio.org/)，可使用 VS Code 插件或命令行版本。通过 USB 连接开发板后，在 `firmware` 目录下执行：

```powershell
$pio = "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe"
& $pio run -e epd_398_se0398nz07a0_c3_promini -t upload   # 3.98 寸
& $pio run -e epd_42_hink_ssd1683_c3_promini -t upload    # 4.2 寸
```

`$pio` 指向 PlatformIO 自带的命令行工具，安装 VS Code 插件后即可使用。

### 常用命令

| 命令 | 作用 |
|---|---|
| `& $pio run` | 仅编译默认环境（上述 3.98 寸 A0 和 4.2 寸），不上传 |
| `& $pio device monitor -b 115200` | 查看串口日志，按 Ctrl+C 退出 |
| 在上传命令后附加 `--upload-port COM5` | 连接多块开发板时指定串口，串口号可在设备管理器的“端口”中查看 |
| `& $pio run -e <环境> -t erase` | 擦除整个 Flash，包括已保存的 WiFi 和服务器地址；擦除后需重新上传固件 |

### 进入下载模式

如果无法连接串口，可手动进入下载模式：按住 BOOT 键，按一下 RESET 键，再松开 BOOT 键，然后重新上传。上传完成后按一下 RESET 键。

### 使用网页工具烧录

编译产物位于 `.pio/build/<环境>/`。其中 `firmware_merged.bin` 已合并引导程序和分区表，在未安装开发环境的计算机上，可使用 [ESP 网页烧录工具](https://espressif.github.io/esptool-js/) 将其写入地址 `0x0`。

### 编译环境变体

| 后缀 | 适用范围 | 说明 |
|---|---|---|
| `_led5` | 所有 `_c3_promini` 和 `_c3_std` 环境 | 适用于 LED 连接至 GPIO5 的旧版开发板；新版开发板的 LED 连接至 GPIO3 |
| `_test` | 3.98 寸 A0、4.2 寸 HINK | 每分钟唤醒一次，配合 `tools/mock_server.py` 进行功能测试 |
| `_selftest` | 3.98 寸 A0 和 A1、4.2 寸 HINK | 不连接网络，直接显示包含 1 像素线条、小字号文字和色块的测试图，用于检查屏幕自身的显示效果 |

## 按键与指示灯

### 按键

开发板提供 RESET 和 BOOT 两个按键：

| 操作 | 作用 |
|---|---|
| 按一下 RESET | 立即唤醒并刷新 |
| 设备处于唤醒状态时按住 BOOT 两秒 | 进入配网模式 |
| 按一下 RESET 后立即按住 BOOT，直至 LED 常亮 | 进入配网模式 |
| 在配网模式下短按 BOOT | 跳过配网，直接显示日历 |

### 指示灯

| LED 状态 | 含义 |
|---|---|
| 常亮 | 处于配网模式，等待手机连接热点 `InkBoard-XXXX` |
| 慢闪 | 正在连接 WiFi |
| 亮一秒后熄灭 | 刷新成功，设备随后进入睡眠 |
| 快闪五次 | 刷新失败，无法连接 WiFi 或服务器，设备稍后自动重试 |

## 配网

配网热点名称为 `InkBoard-XXXX`，其中 `XXXX` 为 MAC 地址的最后两段。连接热点后访问 `http://192.168.4.1` 即可打开配网页面。设备最多保存 5 个 WiFi 网络，启动时按顺序依次尝试连接。

配网模式下如果无人操作，10 分钟后自动切换为显示日历；如果因无法连接 WiFi 而进入配网模式，则等待时间为 3 分钟。

页面内容位于 `data/portal_html.h`，接口实现位于 `src/portal.cpp`，包括以下接口：

- WiFi 管理：`/scan`、`/wifi_list`、`/save_wifi`、`/connect_saved`、`/add_wifi`、`/delete_wifi`
- 设备信息与控制：`/info`、`/restart`、`/reset_portal`
- 时间与日历：`/settime`（使用手机时间校时）、`/calendar_only`（仅作为日历使用）

## 支持的屏幕

除 2.9 寸屏幕外，下列屏幕均可显示后端画面，并支持离线日历。离线日历与服务器渲染结果逐像素一致，已通过 `tools/calendar_test` 对比验证。

表格说明：

- **编译环境**：以 `_` 开头的条目表示将前一个完整环境名末尾的 `_c3_promini` 替换为该后缀；`*` 表示该系列提供多个开发板版本。除参考硬件外，其余环境均在 `boards/other_panels.ini` 中定义。
- **写入方式**：“逐行写入”表示每接收一行数据即写入屏幕控制器，不占用整帧内存；其他方式标注了所需的缓冲区大小。
- **开发板**：`_yd_s3_n16r8` 对应 YD-ESP32-S3 N16R8 开发板，引脚定义见 `src/config.h`，串口日志通过板载 USB 转串口接口输出。该开发板尚未经过实机验证。

### 黑白黄红及多色屏幕

七色和六色屏幕目前仅使用黑、白、黄、红四种颜色。

| 屏幕 | 编译环境 | 写入方式 | 实机验证 |
|---|---|---|---|
| 3.98 寸 SE0398NZ07 A0 | `epd_398_se0398nz07a0_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 逐行写入 | 是 |
| 3.98 寸 SE0398NZ07 A1 | `epd_398_se0398nz07a1_c3_promini`、`_yd_s3_n16r8` | 逐行写入 | 是（C3 promini） |
| 4.2 寸 GDEM042F52 | `epd_42_gdem042f52_jd79668_c3_promini`、`_c3_std`、`_wroom32e` | 整帧缓冲，30 KB | 否 |
| 4.2 寸 DKE DEPG0420RY683 | `epd_42_depg0420ry683_ssd1683_c3_promini` | 整帧缓冲，30 KB | 否 |
| 5.65 寸七色 ACeP（UC8159C，微雪 5.65inch F、GDEP0565D90） | `epd_565_uc8159_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 5.83 寸 JD79665（648×480） | `epd_583_jd79665_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 7.3 寸七色 ACeP（微雪 7.3inch F、GDEY073D46） | `epd_73_acep_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 7.3 寸六色 Spectra 6（微雪 7.3inch E、GDEP073E01） | `epd_73_spectra6_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 7.5 寸 JD79665（GDEM075F52） | `epd_75_jd79665_c3_promini`、`_wroom32e` | 逐行写入 | 否 |

### 黑白红屏幕

| 屏幕 | 编译环境 | 写入方式 | 实机验证 |
|---|---|---|---|
| 4.2 寸 HINK SSD1683 | `epd_42_hink_ssd1683_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 逐行写入 | 是 |
| 4.2 寸 UC8176（微雪 4.2inch B V1、GDEW042Z15） | `epd_42_uc8176_bwr_c3_promini`、`_wroom32e` | 黑白层逐行写入，红色层缓冲 15 KB | 是 |
| 4.2 寸 WFT0420CZ15 | `epd_42_wft0cz15_bwr_c3_promini`、`_c3_std`、`_c3_wroom02`、`_wroom32e` | 整帧缓冲，30 KB；刷新时另需临时占用 30 KB | 否 |
| 4.2 寸 SSD1680（400×300，DKE DEPG0420RWS830F0） | `epd_42_ssd1680_bwr_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 5.83 寸 UC8179（微雪 V2，648×480） | `epd_583_uc8179_bwr_c3_promini`、`_wroom32e` | 黑白层逐行写入，红色层缓冲 39 KB | 是（WROOM-32E） |
| 5.83 寸 V1（UC8159，600×448，微雪 5.83inch B V1、GDEW0583Z21） | `epd_583_uc8159_bwr_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 7.5 寸 GDEY075Z08 | `epd_75_uc8179_c3_promini`、`_wroom32e` | 黑白层逐行写入，红色层缓冲 48 KB | 否 |
| 7.5 寸 V1（UC8159，640×384，微雪 7.5inch B V1、GDEW075Z09） | `epd_75_uc8159_bwr_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 7.5 寸 HD（SSD1677，880×528，微雪 7.5inch HD B、GDEH075Z90） | `epd_75hd_ssd1677_bwr_c3_promini`、`_wroom32e` | 逐行写入 | 否 |
| 9.7 寸电子价签屏（Solum，960×672） | `epd_97_ssd_bwr_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 逐行写入；`imgBuf` 需占用 80 KB，建议使用 ESP32-S3 | 否 |

### 黑白屏幕

以下屏幕均使用固件原有的整帧黑白缓冲区，均未经过实机验证。

| 屏幕 | 编译环境 | 缓冲区 |
|---|---|---|
| 4.2 寸微雪 V2 | `epd_42_wsv2_ssd1683_*` | 15 KB |
| 4.2 寸中景园 | `epd_42_zhongjingyuan_bw_*` | 15 KB |
| 4.2 寸 GDEY042T81、GDEW042T2、GDEW042M01 | `epd_42_gxepd2_*` | 15 KB |
| 4.2 寸 WFT0420CZ15 黑白版 | `epd_42_wft0cz15_bw_*` | 15 KB |
| 4.2 寸 SSD1680（DKE DEPG0420RWS830F0，以黑白模式驱动） | `epd_42_ssd1680_bw_c3_promini`、`_wroom32e` | 15 KB |
| 5.83 寸 | `epd_583_c3_promini`、`_wroom32e` | 38 KB |
| 5.83 寸 UC8179 三色屏（以黑白模式驱动） | `epd_583_uc8179_c3_promini`、`_c3_std`、`_c3_wroom02`、`_wroom32e` | 38 KB |
| 5.83 寸 V1（UC8159，600×448，微雪 5.83inch V1、GDEW0583T7） | `epd_583_uc8159_bw_c3_promini`、`_wroom32e` | 33 KB |
| 7.5 寸 | `epd_75_c3_promini`、`_wroom32e` | 48 KB |
| 7.5 寸 V1（UC8159，640×384，微雪 7.5inch V1、GDEW075T8） | `epd_75_uc8159_bw_c3_promini`、`_wroom32e` | 30 KB |
| 7.5 寸 HD（SSD1677，880×528） | `epd_75hd_ssd1677_bw_c3_promini`、`_wroom32e` | 58 KB |

以下为基于 GxEPD2 库新增的型号，同样未经过实机验证：

| 屏幕 | 编译环境 | 缓冲区 |
|---|---|---|
| 3.97 寸 GDEM0397T81 | `epd_397_gdem0397t81_c3_promini`、`_wroom32e` | 48 KB |
| 4.2 寸 SE0420NQ04 | `epd_42_se0420nq04_c3_promini`、`_wroom32e` | 15 KB |
| 4.26 寸 GDEQ0426T82 | `epd_426_gdeq0426t82_c3_promini`、`_wroom32e` | 48 KB |
| 5.83 寸 GDEW0583T8 | `epd_583_gdew0583t8_c3_promini`、`_wroom32e` | 38 KB |
| 7.5 寸 GDEY075T7 | `epd_75_gdey075t7_c3_promini`、`_wroom32e` | 48 KB |
| 5.76 寸 GDEH0576T81（920×680，不支持局部刷新） | `epd_576_gdeh0576t81_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 78 KB，建议使用 ESP32-S3 |
| 10.2 寸 GDEM102T91（960×640） | `epd_102_gdem102t91_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 76 KB，建议使用 ESP32-S3 |
| 11.6 寸 GDEH116T91（960×640） | `epd_116_gdeh116t91_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 76 KB，建议使用 ESP32-S3 |
| 13.3 寸 GDEM133T91（960×680） | `epd_133_gdem133t91_c3_promini`、`_wroom32e`、`_yd_s3_n16r8` | 81 KB，建议使用 ESP32-S3 |

### 未适配的屏幕

2.9 寸黑白屏幕（`epd_29_c3_promini`、`_wroom32e`）保留了上游的编译环境，但其尺寸无法容纳后端版面，也不支持离线日历。

### 型号辨识

- **5.83 寸屏幕**分为两代：V1 为 600×448，使用 UC8159；V2（背面贴有“V2”标识）为 648×480，使用 UC8179，对应 `epd_583_uc8179_*`。
- **微雪 4.2inch B V2** 存在两种控制器：新版与 HINK 相同，属于 SSD1683 类，使用 `epd_42_hink_ssd1683_*`；旧版为 UC8176，使用 `epd_42_uc8176_bwr_*`。

### 颜色处理

颜色由后端按屏幕类型换算：在黑白红屏幕上，黄色显示为红色；在黑白屏幕上，红色和黄色均显示为黑色。照片同样按屏幕可显示的颜色进行抖动处理。

### 驱动说明

#### UC8159 与 7.3 寸彩色屏幕

- 5.65 寸七色、7.5 寸 V1 和 5.83 寸 V1 屏幕均使用 UC8159 系列芯片，驱动位于 `src/epd_driver_uc8159.cpp`。
- 7.3 寸七色和六色屏幕的驱动位于 `src/epd_driver_73_color.cpp`。厂商未公开这两款屏幕的驱动芯片型号，其初始化命令与 3.98 寸 A1 使用的 JD79661 基本一致。
- 上述屏幕的控制器以每像素 4 位的格式顺序接收整帧数据。固件每接收一行 2bpp 数据，即转换为屏幕对应的颜色编号并直接写入，无需整帧缓冲。
- 如果 V1 三色屏幕画面发灰或对比度异常，可通过编译参数 `-DUC8159_VCOM=0x..` 调整 VCOM，默认值为 `0x28`。

#### JD79665 与 SSD1677

- JD79665 屏幕直接接收后端输出的 2bpp 数据，无需转换。
- SSD1677 HD 屏幕分辨率较高，在 ESP32-C3 上使用黑白版本时，仅黑白缓冲区即需 58 KB，可用内存少于普通 7.5 寸屏幕。

#### 4.2 寸 SSD1680（DKE DEPG0420RWS830F0）

驱动位于 `src/epd_driver_ssd1680.cpp`，提供两种工作模式：

- **三色模式**（`epd_42_ssd1680_bwr_*`）：遵循 DKE 规格书中的“LUT from OTP”流程，使用屏幕 OTP 中存储的三色波形，并根据板载温度传感器选择波形。红色层写入 RAM 0x26（1 表示红色）。规格书标注的刷新时间约为 17 秒（23 °C）。配网、报错等黑白画面也使用该波形，以避免残留上一帧的红色。
- **黑白模式**（`epd_42_ssd1680_bw_*`）：不使用 OTP 波形，由固件写入两套 LUT（参考 DKE DEPG0213RH 的序列）。FAST 用于定期全刷，执行完整的黑白翻转以清除残影；SOFT 用于日常刷新，驱动强度更低、时间更短，闪烁更少。两套 LUT 仅使用 VSH1 和 VSL，不使用驱动红色的 VSH2，因此无法显示红色，但刷新速度更快。

该屏幕不执行局部刷新，需要局部刷新的场景均以一次全刷代替。

#### 添加 GxEPD2 黑白屏幕

[GxEPD2](https://github.com/ZinggJM/GxEPD2) 库中尺寸足以容纳现有版面的横向黑白屏幕均已接入，定义位于 `src/epd_driver.cpp`，每款屏幕对应一行。如需添加其他型号，可参照现有定义增加相应的宏和编译环境。屏幕的原生分辨率必须与 `EPD_WIDTH`、`EPD_HEIGHT` 一致，编译时会进行检查。

#### 来源

- UC8176、JD79665、SSD1677 和 UC8159 V1 的初始化参数移植自 [EPD-nRF5](https://github.com/tsl0922/EPD-nRF5)（GPL-3.0），离线日历同样源自该项目。
- 9.7 寸价签屏的寄存器值取自 [atc1441/Tag_FW_nRF52811](https://github.com/atc1441/Tag_FW_nRF52811)。
- 上述屏幕的选型参考了 [MiaooAim](https://github.com/bluseliu50/MiaooAim_fork) 的支持列表，驱动代码按本项目的结构重新编写，未直接使用其源文件。
- GxEPD2 为固件原有依赖，采用 GPL-3.0 许可证。

## 离线日历

固件内置与服务器渲染结果完全一致的月历，数据覆盖至 2074 年。渲染代码位于 `src/calendar_render.cpp`，数据和字形位于 `src/calendar_data.h`。

### 离线显示与重试

无法连接 WiFi 或后端时，屏幕显示离线日历；如果设备此前收到过留言，则与留言板轮流显示。重试间隔从 15 分钟开始逐步延长，最长为 3 小时。无论处于哪个重试阶段，设备都会在每天零点后唤醒并更新日期。

### 仅作为日历使用

设备可以不连接网络，仅作为日历使用。以下任一操作均可进入该模式：

- 在配网页面点击“只当日历用”
- 设备未保存 WiFi 或服务器地址时，在配网模式下短按 BOOT，或等待配网超时

进入该模式后，设备仅在每天零点后唤醒一次。

如果设备已保存 WiFi 和服务器地址，短按 BOOT 或配网超时后仅临时显示日历，下次唤醒时仍会尝试连接后端。

### 屏幕方向

在后台的“设备”页面将屏幕设为纵向后，离线日历同步使用竖版，版式与服务器的竖版月历一致。屏幕方向由后端通过响应头 `X-Orientation` 下发，并保存在设备的 Flash 中。配网画面仅提供横版，不随屏幕方向变化。

### 时间校准

时间以中国时区为准，校时来源如下：

- 联网时优先使用服务器响应头中的 `Date`；该响应头不存在时，使用 NTP（`ntp.aliyun.com`、`ntp.tencent.com`、`cn.pool.ntp.org`）。
- 打开配网页面时，使用手机时间校准一次。

开发板没有配备时钟晶振，深度睡眠期间会产生计时偏差。固件通过校时测量偏差，并在后续睡眠中进行补偿。

### 唤醒时刻对齐

时钟校准后，设备的唤醒时刻与整点对齐。后端通过响应头 `X-Next-Wake` 下发下一次唤醒时刻，默认白天每 15 分钟一次，夜间每 2 小时一次，并在早晨设定的时间恢复白天的间隔。设备在该时刻之后 30 秒唤醒，以确保课程表、日程等内容已完成切换。例如，间隔为 15 分钟时，设备在每小时的 0、15、30、45 分过 30 秒时唤醒。

下载和刷新所需的时间不影响唤醒时刻。如果后端未提供该响应头，设备将根据刷新间隔自行对齐。

### 节假日数据

编译时内置已公布年份的节假日数据。后续年份的数据由设备联网后从后端的 `/api/holidays/<年份>` 获取，每年一次。

### 更新日历数据

后端的日历版式或节假日数据发生变化后，在 `server` 目录下运行 `npx tsx scripts/export-firmware-calendar.ts` 重新生成 `calendar_data.h`，然后按照[离线日历一致性测试](tools/calendar_test/README.md)的说明进行逐像素对比。

## 内存、Flash 与 HTTPS

### 内存占用

一条 HTTPS 连接约占用 45～50 KB 内存，其中包括框架固定分配的 16 KB 接收缓冲区和 16 KB 发送缓冲区，无法调小。为保留足够的内存，固件尽可能不缓存整帧画面，而是逐行写入屏幕控制器的显存：

- 3.98 寸屏幕每行 192 字节。
- 4.2 寸屏幕每行 100 字节，拆分为黑白层和红色层写入。
- 5.83 寸和 7.5 寸 UC8179 屏幕的黑白层逐行写入，红色层先缓存在内存中，接收完成后再写入。

离线日历和缓存的留言在关闭 WiFi 后绘制，此时才使用整帧缓冲区。

### 画面缓存

请求画面时，设备通过 `If-None-Match` 携带当前显示画面的 `ETag`。画面未变化时，服务器返回 304，设备不下载、不刷新，也不写入 Flash。

仅在画面下载并显示成功后才会记录 `ETag`。如果屏幕当前显示的是日历、缓存的留言或配网画面，则清除 `ETag`，下次唤醒时重新下载。

### Flash 写入

为减少 Flash 写入，画面数据仅缓存留言板一帧，并且仅在内容变化时写入。从网络获取的画面直接写入屏幕，不经过 Flash。

### 根证书

固件内置 38 个常用根证书，约 17 KB，以 ESP-IDF 证书包格式存储在 `src/cert_bundle.cpp` 中。握手时仅根据服务器证书链的签发者查找一个根证书，因此证书数量不会增加内存占用。

证书文件位于 `tools/certs/`，根据指定名单从 Windows 受信任的根证书中选取。相关操作如下：

- **添加证书**：将证书文件放入 `tools/certs/`，然后运行 `python tools/make_cert_bundle.py`。
- **验证证书包**：运行 `python tools/check_cert_bundle.py <中间证书目录>`，该脚本按照设备端的查找方式逐一验证签名。

当前框架不校验证书有效期，因此设备断电后时钟不准确不会影响 HTTPS 连接。

## 代码结构

| 文件 | 内容 |
|---|---|
| `src/main.cpp` | 启动流程、状态机、按键处理和深度睡眠 |
| `src/network.cpp` | WiFi 连接和后端通信，包括注册、心跳和获取画面 |
| `src/portal.cpp`、`data/portal_html.h` | 配网热点和配网页面 |
| `src/display.cpp`、`src/epd_driver*.cpp` | 显示逻辑和屏幕驱动。3.98 寸（A0 和 A1）、4.2 寸 HINK、UC8179、UC8159、7.3 寸彩色屏幕、JD79665、SSD1677 和 SSD1680 使用独立的驱动文件，其中 UC8176 三色屏幕与 UC8179 共用一个文件；其他屏幕的驱动位于 `epd_driver.cpp` |
| `src/storage.cpp` | WiFi、服务器地址和配对码的存储 |
| `src/offline_calendar.cpp` | 时钟、离线日历、仅日历模式、留言缓存和节假日更新 |
| `src/calendar_render.cpp`、`src/calendar_data.h` | 本地月历（服务器日历的 C++ 移植版本）及其数据 |
| `src/offline_cache.cpp` | 文件缓存 |
| `src/selftest.cpp` | `_selftest` 环境显示的测试图 |
| `src/config.h` | 引脚、超时等常量定义 |
| `src/cert_bundle.*`、`tools/certs/`、`tools/make_cert_bundle.py` | HTTPS 根证书及其生成工具 |
| `src/setup_screen_data.h`、`tools/make_setup_screen.py` | 配网时屏幕显示的画面（热点名称、网址和提示），由脚本生成并压缩存储 |
| `tools/mock_server.py` | 用于测试的模拟后端 |
