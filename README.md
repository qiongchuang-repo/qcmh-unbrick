# 琼窗救砖仓库 · qcmh-unbrick

各品牌对讲机刷机变砖后的救砖说明，按品牌/机型分文件夹。

配套刷机站：[琼窗电台 qcmh.us.ci](https://qcmh.us.ci)

> 本仓库只放中文说明和原作者/官方直达链接。救砖用的 bootloader、原厂固件是原厂专有文件，
> 不在本仓库镜像，请到各文件夹里给的链接下载。开源项目注明作者与许可证。

## 先判断你是哪种砖

### 1. 假砖（最常见，不用拆机）

还能进刷机/DFU/升级模式（泉盛 K 系列是按住 PTT 开机灯亮屏黑），串口能选、软件能握手，
重刷一遍**对机型、对代数**的固件即可，不用编程器。

### 2. 真砖（要拆机或返修）

进不了刷机模式，串口没反应，软件一直超时。多半引导区坏了：
刷错代数固件、刷多系统刷一半断电，都会这样。

有公开拆机救砖包的机型（泉盛 K5/K6 V1）在对应文件夹写了 ST-LINK 救法；
没有的机型如实标注“无公开救砖包”，别照搬别家机型的教程，建议返修/找卖家。

## 机型索引

### 泉盛 Quansheng

| 机型 | 主控 | 文件夹 |
| --- | --- | --- |
| UV-K5 / K6 老版 V1（含 512KB 扩容版） | DP32G030 | [v1-dp32g030](v1-dp32g030/) |
| UV-K5 / K6 V2 | PY32F030 | [v2-py32f030](v2-py32f030/) |
| UV-K5 / K6 新版 V3、UV-K1 | PY32F071 | [v3-k1-py32f071](v3-k1-py32f071/) |
| UV-K10 Pro | PY32F071 | [quansheng/uv-k10-pro](quansheng/uv-k10-pro/) |
| TK11（TK115 / TK118 太空大金刚） | AP8048 | [quansheng/tk11](quansheng/tk11/) |

### 宝锋 Baofeng

| 机型 | 说明 | 文件夹 |
| --- | --- | --- |
| DM-32UV | DMR 数字机 | [baofeng/dm-32uv](baofeng/dm-32uv/) |
| UV-5R 系列 | 写频机，固件不可刷 | [baofeng/uv-5r](baofeng/uv-5r/) |
| UV-82 | 写频机，固件不可刷 | [baofeng/uv-82](baofeng/uv-82/) |
| BF-888S | 写频机，固件不可刷 | [baofeng/bf-888s](baofeng/bf-888s/) |
| DM-1701 / DM-1702 | DMR / OpenGD77 | [baofeng/dm-1701](baofeng/dm-1701/) |
| UV-5R Mini / UV-5RH / 5RM | 新一代，原厂固件不公开 | [baofeng/uv-5r-mini-5rh](baofeng/uv-5r-mini-5rh/) |

### 其他品牌

| 机型 | 说明 | 文件夹 |
| --- | --- | --- |
| AnyTone AT-D878UV / AT-D168UV | DMR，官方 CPS 升级 | [other/anytone](other/anytone/) |
| 欧讯 KG-UV9D / KG-UV8D | 无公开固件包 | [other/wouxun](other/wouxun/) |
| Radioddity GD-77 / RD-5R / DM-1801 | OpenGD77 | [other/opengd77](other/opengd77/) |

## 真砖救砖工具清单（泉盛 V1 等有公开包的机型）

- ST-LINK V2 编程器（仿的就行，十几二十块）
- 杜邦线或弹簧探针测试线 4 根
- 小螺丝刀（拆机）
- 电脑 + OpenOCD（Windows / macOS / Linux 都行）

## 警告

- 拆机接 SWD 时**不要装电池**，ST-LINK 的 3.3V 给主板供电，接反/短路会烧板。
- 焊点是平的，线头按住接触即可，不用焊死；手抖可点一点焊锡临时粘，写完吸掉。
- 救砖有风险，操作不当可能彻底损坏。没把握先找卖家问返修。
- 刷机前先备份校准数据；校准丢了机器能开机也可能频率不准、功率不对。
- 各机型固件互不通用，刷错代数/分支是变砖主因。没写救法的机型不要拿别家教程硬套。
- 本仓库说明多为整理公开资料，未全部实机验证，操作前请对照链接原文。
