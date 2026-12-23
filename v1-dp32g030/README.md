# UV-K5 / UV-K6 V1（DP32G030）救砖

老版机器，主控 DP32G030。V3/K1 的固件（比如 F4HWN Fusion 版）刷进 V1 会真砖：
黑屏、进不了刷机模式、串口没反应。

## 假砖：还能进刷机模式

按住 PTT 开机灯亮，就重刷 V1 固件。原厂恢复固件在 qrp73 的 K5TOOL 说明里，
按你的 bootloader 版本选（工具 GPL-3.0 开源，恢复固件是原厂文件，只放链接）：

- K5TOOL 仓库（下载工具 + 恢复固件链接都在 README 里）：https://github.com/qrp73/K5TOOL
  - bootloader 2：`RT590_v2.01.32_publish.zip`，用 `-wrflash`
  - bootloader 5：`ORIGINAL_v5.00.05.bin.zip`，用 `-wrflash`

## 真砖：串口没反应，拆机 SWD 救

用 F4HWN 作者 armel 的救砖工具包（仓库 Apache-2.0；包里的 bootloader.bin 是原厂
引导程序，只放原作者链接，不镜像）：

- 救砖说明（接线图、工具包下载、OpenOCD 命令）：https://github.com/armel/uv-k1-k5v3-firmware-custom/blob/main/tools/unbrick_k5_v1/README.md
- 另一套 OpenOCD 配置（Lar-Sen 的 unbrick-toolkit，该仓库无许可证，只放链接）：https://github.com/Lar-Sen/Quansheng_UV-K5_Kitchen

### 步骤概要（细节看上面原作者说明）

1. 拆机，找到主板正面的 4 个 SWD 焊点：GND、SWCLK、SWDIO、VCC(3.3V)。
2. **不要装电池**。ST-LINK V2 对应接：GND→GND，SWCLK→SWCLK，SWDIO→SWDIO，3.3V→VCC。
3. 电脑装 OpenOCD，下载救砖工具包解压。
4. 在工具包目录运行脚本，或手动执行：
   `openocd -f ./interface/stlink.cfg -f ./target/dp32g030.cfg -c "init; reset halt; uv_flash_bl bootloader.bin; shutdown"`
5. 没报错就是 bootloader 写回去了。拔掉 ST-LINK，装回电池，
   按住 PTT 开机应能进刷机模式，再刷原厂或 V1 版第三方固件。

Windows 用户要用管理员权限运行 OpenOCD。
