# Radioddity GD-77 / RD-5R / DM-1801（OpenGD77）救砖

> 本页只整理公开资料。原厂固件为专有软件，本仓库不镜像，只放链接；OpenGD77 固件请到其官方站点下载。未在本仓库做实机验证。

## 机型

- Radioddity GD-77（同 TYT MD-760）、GD-77S
- Baofeng RD-5R（同 Baofeng DM-5R Tier 2）
- Baofeng DM-1801 / DM-1801A（同 Baofeng DM-860）——**仅第一版硬件**；2022 年后的新版 DM-1801/DM-1801A 内部硬件完全不同，**不兼容 OpenGD77，刷了必砖且无公开救法**，刷前务必确认硬件版本。

这几款是 MK22 平台 DMR 手台。OpenGD77 是替换原厂固件的第三方固件，刷入和恢复都走机器自带的 DFU（固件升级）模式，所以绝大多数"砖"是假砖：只要还能进 DFU，就能重刷 OpenGD77 或刷回原厂。

## 假砖恢复（能进 DFU 模式）

### 进入 DFU 模式的按键

关机状态下按住对应按键再开机，屏幕保持黑屏即进入 DFU：

| 机型 | 按键 |
| --- | --- |
| GD-77 / GD-77S | PTT 旁边的两个小键（S1 + Fn） |
| DM-1801 / DM-860 | PTT 下方的两个小键 |
| RD-5R / DM-5R Tier 2 | 橙色 S1（Call）键 + 黑色 Fn（Moni/S2）键，分别在 PTT 两侧 |

DFU 模式走 USB HID，GD-77/GD-77S/DM-1801/RD-5R 不需要另外装驱动。接线要插到底，接触不良是"电脑不识别"的常见原因。

### 路线一：重刷 OpenGD77

1. 准备 donor file（见下节，这是硬性要求，没有它刷不了带 DMR 语音的 OpenGD77）。
2. 安装 OpenGD77 CPS（安装时勾选安装 OpenGD77 串口驱动）。
3. 机器进 DFU 模式并接电脑。
4. 打开 OpenGD77 CPS，选对机型，进 `Extras -> Firmware Loader`，先指定 donor file 位置，再选对应机型的 OpenGD77 固件压缩包（**固件 zip 不要解压**，直接选 zip），开始写入。
5. 写完关机，正常开机。**在写 codeplug 之前，先用 OpenGD77 CPS 备份 EEPROM、Flash、MCU/ROM 和校准数据（Calibration）四项**——这是以后刷回原厂或出问题恢复的保险。
6. 再写入 OpenGD77 格式的 codeplug。注意：刷了 OpenGD77 后原厂 CPS 不能再用，必须用 OpenGD77 CPS；原厂 codeplug 格式也不兼容，要用 OpenGD77 CPS 新建/转换。

### 路线二：刷回原厂固件

1. 从 Radioddity 官方下载页下载对应型号的原厂固件整包（链接见下）。
2. 机器进 DFU 模式，接电脑。
3. 用整包里的原厂升级工具（Update.exe，建议以管理员身份运行），Browse 选整包里的 `.sgl` 固件文件，点 Download 写入。
4. 写完正常开机，用原厂 CPS 写回原厂 codeplug。

官方用户指南的说法是：只要刷 OpenGD77 后立刻做了完整备份，原厂固件通常可以刷回去。没做备份就刷回原厂，可能出现校准数据对不上等问题，风险自担。

### donor file 要求（必读）

OpenGD77 本身不包含 DMR 的 AMBE 语音编解码器（版权原因不能开源分发）。刷机时，OpenGD77 CPS 会从你提供的一份**原厂固件文件（donor file）**里提取 AMBE 编解码部分，合并进 OpenGD77 固件再写入机器。没有 donor file，要么刷不进去，要么只能用 FM、没有 DMR 语音。

具体要求：

- GD-77 / GD-77S / DM-1801 / DM-1801A / RD-5R **共用同一个 donor file**：原厂固件包里的 `GD-77_V4.3.6.sgl` 文件。
- 获取方式：下载 Radioddity 官方 GD-77 固件整包，解压后在 "Firmware software V4.3.6" 文件夹里找到 `GD-77_V4.3.6.sgl`，单独存好记住路径。官方下载页：https://www.radioddity.com/pages/radioddity-download
- donor 文件需要**解压出来**供 CPS 选择；与之相对，OpenGD77 固件 zip **不要解压**。
- 本仓库不提供、不镜像 donor file（它是原厂专有固件），请自行到官方页面下载。

## 真砖情况

- 只要还能进 DFU（黑屏 + 电脑能识别 USB 设备），都算假砖，按上面两条路线恢复。
- 如果按住按键开机毫无反应、电脑完全不识别、换线换口换电脑都一样：公开渠道**没有成熟的真砖救砖包**（没有公开的拆机 JTAG/SWD 刷写方案可照抄），**建议返修/找卖家**。
- 2022 年后新版 DM-1801/DM-1801A 误刷 OpenGD77 属于硬件不兼容，同样无公开救法，找卖家处理。
- 刷机中断电、拔线后先别慌，重新进 DFU 重刷一次，多数能恢复；反复失败再考虑返修。

## 链接（官方/原厂，专有二进制不镜像）

- OpenGD77 固件下载（MK22 平台，GD-77/DM-1801/RD-5R/GD-77S）：https://www.opengd77.com/downloads/releases/MK22/
- OpenGD77 CPS 下载：https://www.opengd77.com/downloads/PC_CPS/Latest/
- OpenGD77 用户指南（安装、donor file、备份章节）：https://github.com/LibreDMR/OpenGD77_UserGuide/blob/master/OpenGD77_User_Guide.md
- Radioddity 官方下载页（原厂固件整包，donor file 出处）：https://www.radioddity.com/pages/radioddity-download
- GD-77 刷 OpenGD77 图文流程（含刷回原厂步骤）：https://farewell-ladmin.com/upgrading-the-gd-77-to-the-opengd77-firmware/

## 警告

- **DM-1801 先确认硬件版本**：只有第一版硬件能刷 OpenGD77，2022 年后新版刷了必砖且无公开救法。
- 刷 OpenGD77 必须用 OpenGD77 CPS 的 `Extras -> Firmware Loader`，原厂升级工具刷不了 OpenGD77；反过来刷回原厂要用原厂工具。
- 刷完 OpenGD77 第一件事是备份 EEPROM/Flash/MCU/校准四项，再写 codeplug；顺序反了可能覆盖掉恢复所需的数据。
- 刷前先用原厂 CPS 读出并保存原厂 codeplug；OpenGD77 与原厂 codeplug 格式不互通。
- 写入过程不要断电拔线；电量充足再刷。
- 本页步骤来自 OpenGD77 官方用户指南与公开教程整理，未实机验证；操作风险自担。
