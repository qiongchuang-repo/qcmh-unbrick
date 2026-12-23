# 宝锋 DM-1701 / DM-1702 救砖

> 专有二进制不镜像，只放链接。DM-1701 与 DM-1702 是两个不同平台，升级按键与工具不同，不要混用。

## 机型

- **DM-1701**（含 DM-1701B，与 Retevis RT-84 同平台）：STM32 平台 DMR 双段手台，可刷原厂固件，也可刷 OpenGD77（OpenDM1701）。写频线是直通 USB（不是 USB 转串口），电脑里表现为 STM DFU 设备，没有 COM 口。
- **DM-1702**（含 DM-1702A/B、DM-X 系列）：另一平台 DMR 手台，用原厂 CPS 升级固件；公开资料较老、版本分支多（V02/L02/L05 等），刷错分支/工具版本有变砖报告。

## 假砖恢复

### DM-1701

1. **进 DFU 模式**：关机接线，按住 `PTT + PTT 上方侧键` 开机，指示灯红绿闪烁即进 DFU；电脑需装 STM DFU 驱动（Dfuse 3.0.6）。
2. **重刷原厂固件**：用宝锋官方下载区的 DM-1701 CPS/固件升级包，在 DFU 模式下用官方升级工具重刷对应版本原厂固件，再用原厂 CPS 写回之前备份的 codeplug。
3. **从 OpenGD77 回原厂**（顺序不能乱）：先在 OpenGD77 还能运行时，用 OpenGD77 CPS 的 Extras → OpenGD77 Support 做 **Backup Flash + Backup MCU ROM**（刷 OpenGD77 后、写 codeplug 前就该做）；回原厂时先在 OpenGD77 CPS 里 Restore Flash（及 EEPROM，如有备份），再进 DFU 用官方工具刷原厂固件，最后写回原厂 codeplug。公开资料强调：没做 Flash 备份，原厂固件刷回去也可能跑不起来。
4. **刷 OpenGD77 恢复/重刷**：OpenGD77 CPS → Extras → Firmware loader，机型选 DM-1701/RT84，先选 donor 文件 `MD9600-CSV(2571V5)-V26.45.bin`（显示 [+DMR] 才对），再选 OpenDM1701 固件更新。刷完先备份 Flash/MCU ROM，再写 OpenGD77 codeplug（与原厂格式不兼容，需新建）。

### DM-1702

1. **进升级模式**：接线后按住 `#` 键开机，绿灯亮、屏幕保持黑屏即升级模式。
2. **CPS 升级**：原厂 CPS 中 Program → Tool 打开固件升级工具，选与本机分支匹配的原厂固件升级，完成后关机重开。写频前先读出并保存出厂 codeplug 作备份。
3. 版本分支（V02/L02/L05、bootloader 版本）与 CPS/固件加密与否必须对应；公开工具 MD1702-tools 明确警告不要对 L05 + MD1706-V2 bootloader 的机器写入，有变砖报告，也不要删其安全检查。

## 真砖情况

- DM-1701：DFU 由 bootloader 提供，固件刷坏一般仍能进 DFU 重刷；公开开发资料提到 STM32 SWD 调试点（拆机焊线 + OpenOCD 探针）可做底层调试/恢复，但那是开发向做法，且写错区域可能擦掉 bootloader——普通用户不要尝试。进不了 DFU 且换线/换电脑无效时，**无成熟公开救砖包，建议返修/找卖家**。
- DM-1702：按住 `#` 开机无绿灯、电脑无反应，或刷错分支后黑屏且升级模式进不去时，本次检索未找到成熟公开救砖包，**建议返修/找卖家**；论坛里有改 model 文件重试等个案经验，未经验证，不要当成通用救砖法照做。

## 链接（来自公开搜索结果原文）

- DM-1701 OpenGD77 安装说明（含 DFU/备份）：https://sa0bux.se/Ham/opengd77/DM1701_install.pdf
- DM-1701 OpenGD77 刷机记录：https://skunkworks.w2mmd.org/dmr/open-gd77-on-baofeng-dm1701/
- DM-1701 原厂 CPS 使用与备份：https://skunkworks.w2mmd.org/using-dm-1701-cps-program/
- OpenGD77 备份/恢复原厂说明：https://www.besthamradio.com/opengd77-firmware/
- 网页版 OpenGD77 CPS（DFU 按键说明）：https://grid.radio/opengd77/
- DM-1702 编程/升级指南：https://www.scribd.com/document/483642470/DM-X-Programming-Guide-pdf
- MD1702-tools（第三方工具与变砖警告）：https://GitHub.com/OK2MOP/MD1702-tools
- 宝锋官方下载区（CPS/固件，搜索结果原文链接）：https://www.baofengradio.com/pages/download

## 警告

- DM-1701 刷 OpenGD77 前：先用原厂 CPS 备份 codeplug 与校准数据，并备好原厂固件；刷完第一件事备份 Flash/MCU ROM。没备份就别想着还能回原厂。
- donor 文件只用于在本地合并声码器，不要分发合并后的固件；本仓库不镜像任何专有二进制。
- DM-1702 先确认固件分支与 bootloader 版本再动手，工具的安全检查不要绕过。
- 升级时电量充足、中途不拔线。
