# AnyTone AT-D878UV / AT-D168UV 救砖

> 本页只整理公开资料。原厂固件、CPS 均为专有软件，本仓库不镜像，只放链接，请到原厂/经销商页面自行下载。未在本仓库做实机验证。

## 机型

- AnyTone AT-D878UV（含 AT-D878UVII / II Plus 等子型号，**固件互不通用**，见下方警告）
- AnyTone AT-D168UV（下文简称 D168UV）

两款都是 DMR 双段手台，固件通过 Windows 版 CPS 的升级功能写入，CPS 版本必须与固件版本对应。

## 假砖恢复（能进升级模式 / 能开机但异常）

先分清三种按键组合，搞混是最常见的误判来源：

### AT-D878UV 系列

| 目的 | 按键（关机状态下按住再开机） | 现象 |
| --- | --- | --- |
| 主固件升级模式 | PTT + PF3（顶部按键） | 屏幕黑、顶部红灯闪烁 |
| 图标/字库（Icon）升级模式 | PTT + PF2（侧面下键） | 屏幕显示 `UPDATE MODE` |
| MCU 复位（恢复出厂初始化） | PTT + PF1（侧面上键） | 出现是否 Initialize 的确认提示 |

假砖恢复步骤（刷错版本、升级中断、开机异常，但还能进升级模式时）：

1. 先备份：机器还能正常开机时，用当前 CPS 读出 codeplug 并存到电脑。MCU 复位会清空 codeplug，这一步不能省。
2. 下载与你机器**确切子型号**对应的固件+CPS 整包（链接见下）。D878UV 用 `D878UV_Vx.xx` 固件，D878UVII 用 `D878UVII_Vx.xx` 固件，不能混刷。
3. 安装与固件同版本的 CPS（旧版 CPS 先卸载，避免版本错配）。
4. 关机，按住 PTT + PF3 开机进主固件升级模式（红灯闪烁），接写频线。
5. CPS 里选对 COM 口，`Tool -> Firmware and Icon Update`，`Open Update File` 选整包里的 `.spi` 固件文件，点 `Write` 写入。写入过程不要断电、不要拔线。
6. 写完后做 MCU 复位：关机，按住 PTT + PF1 开机，确认 Initialize，等它重启完成（中途不要关机）。这一步会清掉 codeplug。
7. 重新设置时区/日期时间，再用同版本 CPS 把备份的 codeplug 写回。

如果只是图标/字库损坏、屏幕显示 `UPDATE MODE` 出不来，按 PTT + PF2 进图标升级模式，用同一菜单重写整包里的 Icon `.spi` 文件，再重启。

### AT-D168UV

| 目的 | 按键（关机状态下按住再开机） | 现象 |
| --- | --- | --- |
| 固件升级模式 | PF1 + PF2（PTT 下方两个键） | 红灯闪烁 |
| MCU 复位 | PTT + PF1 | 屏幕显示 MCU Reset 提示 |

步骤与 878 类似，区别：

1. 先备份 codeplug；带 APRS/GPS 的版本，升级前先在设置里关掉 APRS/GPS（原厂升级说明如此要求，称可避免 CPU/存储芯片损坏）。
2. 用 USB-C 线连接电脑和机器，CPS 里 `Set -> Set Com` 选对端口。
3. 关机，按住 PF1 + PF2 开机进升级模式（红灯闪烁）。
4. CPS 里 `Tool -> Firmware and Icon Update`，`Open Update File` 选 FW 文件夹里的 `.spi` 文件，点 `Write`。
5. 写完机器重启后**必须**做 MCU 复位激活新固件，不做可能出现行为异常或死机：关机，按住 PTT + PF1 开机完成复位（会清 codeplug）。
6. 用与固件同版本的 CPS 写回 codeplug。

## 真砖情况

- 公开渠道**没有成熟的真砖救砖包**（没有公开的 bootloader 修复包、拆机刷写教程合集之类可照抄的方案）。
- 如果机器卡在 `UPDATE MODE`、电脑不识别 COM 口、PTT+PF3 / PF1+PF2 都进不了升级模式，或刷错子型号固件后完全无反应：先换线、换 USB 口、确认驱动（Win10/11 一般免装驱动，插上自动识别），再按上面假砖流程重试一次。
- 仍无反应，或提示校准数据丢失一类问题，属于需要经销商/原厂处理的情况：**无公开救砖包，建议返修/找卖家**，不要照网上其他品牌（如 Connect Systems）的拆机短接教程乱试，那不是 AnyTone 的机器。

## 链接（原厂/经销商，专有软件不镜像）

- BridgeCom 产品支持总页（AnyTone 各型号 CPS 与固件下载入口）：https://support.bridgecomsystems.com/product-support
- AT-D878UV 固件/CPS 更新日志（含版本对应关系）：https://support.bridgecomsystems.com/hubfs/Tech%20(AnyTone)/AT-D878UV/Change%20Log%20-%20D878UV%20FW_CPS.pdf?hsLang=en
- AT-D168UV 固件/CPS 更新日志：https://support.bridgecomsystems.com/hubfs/Tech%20(AnyTone)/AT-D168UV/Change%20Log%20-%20D168UV%20FW_CPS.pdf
- AT-D168UV 原厂固件升级与 MCU 复位说明 PDF：https://hamradiosouthernrepeaters.co.uk/images/Anytone/AT-D168UV_Firmware_update_and_MCU_Reset.pdf
- AT-D878UV 快速参考（含复位与恢复）：https://www.n6jet.com/at-d878uv-quick-reference.html
- AT-D168UV 编程快速参考：https://www.n6jet.com/at-d168uv-quick-reference.html
- 开机提示/按键模式对照（UPDATE MODE 等含义）：https://cps.aes.app/manual/en/boot-screens

## 警告

- **子型号固件不能混刷**：D878UV、D878UVII、D878UVII Plus 是不同固件，刷错是假砖变真砖的主要原因。刷前对着机器铭牌和菜单里的设备信息确认确切型号。
- **CPS 与固件版本必须对应**，版本错配写 codeplug 可能写坏信道数据。
- MCU 复位会清空 codeplug，没备份就复位等于数据全丢。
- 升级全程保持电量充足、不要拔线断电；升级是可选操作，机器正常就没必要追新版，BridgeCom 下载页也明确提示有问题先联系支持再考虑刷固件。
- 本页步骤来自公开的原厂升级说明与经销商资料整理，未实机验证；操作风险自担。
