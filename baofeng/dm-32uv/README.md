# 宝锋 DM-32UV（DM-32）救砖

> 专有二进制不镜像，只放链接。刷机前先备份；本页未做实机验证，步骤以链接原文为准。

## 机型

- 宝锋 DM-32UV / DM-32：DMR + 模拟双段手台，可通过写频线升级固件。注意与外形相近的模拟机 UV-32 不是同一台，固件不能混刷。
- 同名机器有不同硬件/固件分支（如 `DM32.01.*`、`DM32.NRF.*`、`DM32.00.*`、新硬件 `DM32.NRFB.01.050` 等），刷错分支会假砖（能进升级模式但不能正常开机/收发）。内部型号字符串相同，不能只靠它区分，先看原厂固件版本号再选文件。

## 假砖恢复（能进升级模式，优先试这个）

1. **进升级模式**：关机，按住 `PTT + SK1` 再开机，绿灯亮表示已进升级模式。
2. **重刷/恢复**，任选其一：
   - 网页刷机工具（Chrome/Edge 桌面版，Web Serial）：打开工具选 **Restore**，选第一次刷机前保存的完整备份文件（含原厂固件、声码器和出厂校准）；没有完整备份时，也可用原厂固件文件恢复原厂固件。装到一半中断/开不了机时选 **Troubleshooting** 恢复；卡在升级模式选 **Radio Stuck in Update Mode** 重启。
   - 原厂 CPS / 原厂升级工具：从宝锋官方下载区下对应 DM-32UV 的 CPS 与固件，按官方说明在升级模式下重刷原厂固件。
   - 开源固件路线（OpenDMR 等）：按其安装手册先备份两颗 SPI Flash，再刷；手册明确警告备份含本机独有收发校准，丢了无法从别的机器恢复。
3. 多数“连不上”是线没插到底、浏览器不支持 Web Serial（Firefox/Safari/手机不行）、或线缆不稳导致中断；换好线、插到底、重跑一次安装通常即可。公开资料称网页安装器不写 bootloader，所以中断后可重新进升级模式再刷——但这不等于百分百不砖，仍要先备份。

## 真砖情况

- 若按住 `PTT + SK1` 开机也无绿灯、电脑完全无反应，先换电池/充电、换写频线、换电脑端口排除供电与线缆问题。
- 本次检索未找到成熟公开的“拆机编程器救砖包/教程”（如 SPI Flash 编程器全量恢复的成套公开包）。无公开救砖包时，建议返修/找卖家，不要盲目拆机写 Flash——校准数据是本机独有的，写别人的全量备份会把校准也写错。

## 链接（来自公开搜索结果原文）

- DM-32UV 故障排查/恢复原厂：https://www.flashmydm32.com/guides/dm-32uv-troubleshooting/
- 网页刷机工具与说明：https://www.flashmydm32.com/
- 刷机步骤页：https://www.flashmydm32.com/guides/how-to-flash-dm-32uv/
- OpenDMR（开源固件，含备份警告）：https://github.com/va3bpf/OpenDMR
- N2UGS CPS/刷机工具源码：https://github.com/einsteine77/n2ugs-cps
- 固件分支与假砖风险整理：https://github.com/Chicago-Offline/dm32-info/blob/main/FIRMWARE.md
- 社区资料索引（含官方下载区链接）：https://github.com/Chicago-Offline/dm32-info
- 宝锋官方下载区（CPS/固件/手册，搜索结果原文链接）：https://www.baofengradio.com/pages/download
- 宝锋 DM-32UV 产品页：https://www.baofengradio.com/products/dm-32uv?_pos=1&_psq=DM&_ss=e&_v=1.0

## 警告

- **先备份再刷**：完整备份含原厂固件、声码器与出厂校准，是回原厂的路；没备份就刷，后悔成本最高。
- 认准硬件分支与固件前缀，UV-32 的固件不要往 DM-32UV 上刷，反之亦然。
- 刷机时电量充足、线插到底，中途不要拔线/断电。怕就别刷，刷就别怕，但备份这一步不能省。
