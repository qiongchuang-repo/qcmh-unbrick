# 宝锋 UV-82 系列救砖

> 专有二进制不镜像，只放链接。

## 机型

- UV-82 / UV-82HP / UV-82III 等：与经典 UV-5R 同平台的双段模拟手台，128 信道，双 PTT。**写频机，固件不可刷**——公开资料中 UV-82 与 UV-5R 共用同一套微处理器/RF 芯片平台说明，宝锋不发布其固件更新，能改的只有信道与设置。
- 与 UV-5R 的区别主要是外壳、双 PTT 与菜单细节（如无 VFO/MR 键，关机按住 MENU 开机切换频率/信道模式），救砖思路与 UV-5R 相同。

## 假砖恢复（写频写坏/设置乱）

1. **恢复出厂设置**（还能进菜单时）：菜单中找到 `RESET` 项，选 `ALL` 恢复出厂（清空信道与设置）或 `VFO` 只重置 VFO 设置；具体菜单号以本机说明书为准。重置前先备份信道表。
2. **恢复已知良好的内存镜像**：CHIRP 中选 Vendor=Baofeng、Model=UV-82（HP 版选 UV-82HP），把本机第一次读出保存的 .img 写回。第一次连接先 Download From Radio 并立即另存备份，再改信道。
3. **跨版本/跨机型写镜像假砖**：UV-5R/UV-82 系列内存布局随固件版本变化，整表套用别的机器（哪怕同型号不同固件）的 .img 可能导致不接收等异常；恢复需写回与本机固件版本匹配的 factory 镜像，之后以该镜像为模板只复制频率。细节见 UV-5R 页链接中的 Miklor/CHIRP 恢复说明（UV5R/UV82 共用）。
4. 连不上先查：K 头线是否插到底、COM 口是否选对、线缆芯片驱动（CH340/FTDI 较稳，仿冒 Prolific 常见驱动问题）。

## 真砖情况

- 固件不可刷，无公开固件救砖包；本次检索未找到成熟公开的编程器/拆机救砖教程。
- 完全不开机先查电池与充电；仍不行：**无公开救砖包，建议返修/找卖家**。

## 链接（来自公开搜索结果原文）

- UV-82 CHIRP 写频指南：https://www.survivalfrog.com/blogs/survival/how-to-program-a-two-way-ham-radio
- UV-82 写频指南（原厂软件/CHIRP）：https://www.onesdr.com/baofeng-uv-82-programming-guide/
- CHIRP 写频与 UV5R/UV82 跨版本警告（Miklor）：https://www.miklor.com/COM/UV_CHIRP.php
- 恢复出厂设置说明：https://www.onesdr.com/how-to-reset-baofeng-walkie-talkie-radio/
- 宝锋官方下载区（写频软件/手册，搜索结果原文链接）：https://www.baofengradio.com/pages/download
- BTECH/宝锋写频软件下载页（按型号选）：https://baofengtech.com/software/

## 警告

- 不要套用 UV-5R 的菜单号与按键教程到 UV-82 上（如 VFO/MR 切换方式不同），CHIRP 里也要选准 UV-82/UV-82HP 型号。
- 不要整表写入别的机器的 .img；先读出备份再改，用最新版 CHIRP。
- 网上所谓 UV-82“固件升级包”多为信道表/写频软件，刷之前先看清是什么，别把别的机型文件写进来。
