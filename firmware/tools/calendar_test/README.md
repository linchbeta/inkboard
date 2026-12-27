# 离线日历一致性测试

本测试用于验证固件的离线日历（`src/calendar_render.cpp`）与服务器渲染的日历逐字节一致。设备端和服务器端分别渲染指定年份范围内每一天的画面，再比较发送给屏幕的画面数据的 FNV-1a 校验值。

当后端的日历版式或节假日数据发生变化时，需要运行 `server/scripts/export-firmware-calendar.ts` 重新生成 `src/calendar_data.h`（日历数据和字形），并重新执行本测试。

## 环境要求

- 可在计算机上运行的 C++ 编译器，例如 w64devkit
- Node.js，并已在 `server` 目录下安装依赖

以下命令均从 `firmware` 目录开始执行。

## 日历画面对比

1. 编译设备端程序，并生成两端的校验值：

   ```powershell
   g++ -O2 -o caltest.exe tools\calendar_test\main.cpp src\calendar_render.cpp
   .\caltest.exe 2025 2074 > actual.txt
   cd ..\server; npx tsx ..\firmware\tools\calendar_test\expected.ts 2025 2074 > ..\firmware\expected.txt
   cd ..\firmware
   ```

2. 比较两个文件（忽略行尾差异），无输出即表示结果一致：

   ```powershell
   Compare-Object (gc expected.txt) (gc actual.txt)
   ```

### 参数

`caltest.exe` 与 `expected.ts` 使用相同的参数，对比时两端的参数必须一致：

| 位置 | 取值 | 说明 |
|---|---|---|
| 1、2 | 年份 | 起始年份和结束年份 |
| 3 | `ours`（默认）、`all` | 屏幕范围：`ours` 仅包含 3.98 寸 SE0398NZ07 和 4.2 寸 HINK SSD1683，`all` 包含固件中所有支持离线日历的屏幕规格 |
| 4 | `landscape`（默认）、`portrait`、`landscape-flip`、`portrait-flip` | 屏幕方向；指定该参数时，必须同时指定第 3 个参数 |

`all` 在 `ours` 的基础上增加以下屏幕规格：

| 颜色 | 屏幕 |
|---|---|
| 彩色（使用黑白黄红四色） | 5.65 寸、7.3 寸 |
| 黑白黄红 | 4.2 寸、5.83 寸 |
| 黑白红 | 5.83 寸、7.5 寸、5.83 寸 V1、7.5 寸 V1、7.5 寸 HD、9.7 寸 |
| 黑白 | 4.2 寸、5.83 寸、7.5 寸、5.83 寸 V1、7.5 寸 V1、7.5 寸 HD、5.76 寸、10.2 寸、13.3 寸 |

例如，对比所有屏幕规格的竖版画面：

```powershell
.\caltest.exe 2025 2030 all portrait > actual.txt
cd ..\server; npx tsx ..\firmware\tools\calendar_test\expected.ts 2025 2030 all portrait > ..\firmware\expected.txt
cd ..\firmware
```

### 分段渲染校验

设备端的每一帧画面会渲染两次：一次整帧渲染，一次按每段 24 行分段渲染，后者对应逐行写入的屏幕所使用的方式。两次结果不一致时，输出 `BANDS DIFFER`。

### 导出原始画面

以下命令将指定日期在 `ours` 所含两块屏幕上的原始画面导出为 `cal_*.raw`，用于排查差异：

```powershell
.\caltest.exe dump 2026 10 4
```

## 节假日数据对比

该测试验证设备端与服务器端对节假日的判断一致，重点覆盖跨年的假期安排：

- `holidays.mts` 在服务器端加入两份虚构的假期安排（2027 年的安排从 2026 年 12 月开始，2028 年的安排从 2027 年 12 月 31 日开始），并保存 `/api/holidays/<年份>` 的实际响应，以及服务器端每一天的休假和调休状态。
- `holidays.cpp` 使用固件的节假日查询代码（`src/holiday_table.h` 与内置数据表）逐日对比，并比较两次跨年前后的日历画面。

`$out` 须为一个空目录的绝对路径：

```powershell
cd ..\server; npx tsx ..\firmware\tools\calendar_test\holidays.mts $out
cd ..\firmware
g++ -O2 -o holtest.exe tools\calendar_test\holidays.cpp src\calendar_render.cpp
.\holtest.exe $out device > got_device.txt
.\holtest.exe $out download > got_download.txt
.\holtest.exe $out frames > got_frames.txt
```

各模式的输出与对应的预期文件比较：

| 模式 | 说明 | 预期文件 |
|---|---|---|
| `device` | 使用内置年份的数据，其余年份使用下载数据 | `$out\holidays_expected.txt` |
| `download` | 不使用内置数据，所有年份均使用下载数据 | `$out\holidays_expected.txt` |
| `frames` | 比较跨年前后的日历画面 | `$out\holidays_frames.txt` |
