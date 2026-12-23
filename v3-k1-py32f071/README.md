# UV-K5/K6 V3、UV-K1（PY32F071）救砖

V3/K1 主控 PY32F071，用 USB-C 数据线刷机（充电线不行，必须能传数据）。

## 假砖：还能进刷机模式

关机，按住 PTT 旋转开机，灯亮屏黑就是刷机模式。重刷对的 V3/K1 固件，
或用下面任一方式恢复原厂（原厂固件是原厂文件，只放链接）：

- K5TOOL 的 V3 恢复固件（工具 GPL-3.0）：https://github.com/qrp73/K5TOOL
  - `K5_V3_PY32F071_firmware.zip`，用 `-wrflashraw`
- 叮咚鸡（Dondji）刷机站：菜单「其它 → 恢复出厂 → 原厂 (OEM)」，
  再用泉盛官方写频软件 QSPortableStationCPS 的「设备 → 升级程序」刷原厂固件；
  刷机站底部「应急工具箱」有原厂固件和 K6 V3 校准文件。

## 引导区相关工具（进阶，慎用）

- muzkr/moto：开源替代 bootloader（Apache-2.0），把机器挂成 U 盘拖拽刷机，
  也可经 Ichi 恢复原厂 bootloader。https://github.com/muzkr/moto
- muzkr/ichi：bootloader 更新工具（Apache-2.0），可读出/备份当前 bootloader，
  仓库 archive 文件夹里有部分原厂 bootloader（原厂文件，去原仓库下）。
  https://github.com/muzkr/ichi

> 更新 bootloader 是高风险操作，刷一半断电机器就开不了机。没事别动引导区，
> 多系统固件改引导区，刷坏就是真砖。

## 真砖：串口没反应

先拔电池放一分钟、充满电、换数据线和电脑 USB 口，按住 PTT 开机再插线重试。
仍没反应，多半引导区损坏，需要拆机 SWD 或找卖家返修，
目前没有成熟公开的 V3 整机拆机救砖包，不要照 V1 的方法硬套。
