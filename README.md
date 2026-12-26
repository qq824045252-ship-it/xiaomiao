# 小喵掌机（学而思编程机）ESP32 资料与固件

本仓库整理学而思「小喵掌机 / XiaoMiao」的 ESP32 资料：两套 ESP-IDF 工程（固件 + LVGL 演示）、硬件资料与开发手册。
**非官方资料**，全部来自原作者与社区的开源整理与逆向工程。

## 目录

| 路径 | 内容 |
|------|------|
| [`firmware/`](firmware/) | ESP-IDF 固件工程（`main/main.c`、`main/CMakeLists.txt`、`sdkconfig.defaults`、`GD32_firmware/` Keil 工程、`go.py` 硬件探查脚本）。硬件与协议资料见 [`firmware/README.md`](firmware/README.md) |
| [`lvgl-demo/`](lvgl-demo/) | LVGL v9 动画演示工程（`main/main.c`、`components/esp_lvgl_port`），踩坑记录见 [`lvgl-demo/README.md`](lvgl-demo/README.md) |
| [`esptool-windows-amd64/`](esptool-windows-amd64/) | 原快照里的 Windows 版 esptool 工具（exe ×4、LICENSE/README、`rom/letsgo.bin`）；Linux/macOS 用户可直接 `pip install esptool` |
| [`docs/`](docs/) | 硬件资料与文档：`xueersi-xiaomiao.md`（引脚/协议笔记）、`xiaomiao-dev-manual.md`（开发手册）、`xueersi-xiaomiao-schematic.pdf`（原理图）、`xiaomiao.png`（标注图） |

## 硬件概要

- ESP32-WROVER-B（240 MHz、8MB PSRAM），ST7735 SPI 屏 128×160（横屏 160×128），LVGL 9.x
- GD32F350G8 协处理器：USB-CDC 转 ESP32 UART0 + 自动下载/复位，I2C 从机 `0x40` 控制板载 LED1/LED2 与两路电机（HR8833/DRV8833）
- 6 键（上 GPIO2 / 下 GPIO13 / 左 GPIO27 / 右 GPIO35 / A GPIO34 / B GPIO12）、蜂鸣器 GPIO14、光照 ADC GPIO36、热敏 ADC GPIO39、MicroSD（与 TFT 共用 SPI2）、I2C（SCL 15 / SDA 21，MPU6050 `0x68`）
- 详细引脚表与 GD32 协议见 [`firmware/README.md`](firmware/README.md) 与 [`docs/xueersi-xiaomiao.md`](docs/xueersi-xiaomiao.md)

## 构建（Linux / macOS，ESP-IDF v5.4+）

```bash
# 固件工程（依赖 lvgl 9.5.0，由组件管理器自动拉取）
cd firmware
idf.py set-target esp32
idf.py build
idf.py -p /dev/ttyUSB0 -b 460800 flash monitor

# LVGL 演示工程
cd lvgl-demo
idf.py set-target esp32
idf.py build
idf.py -p /dev/ttyUSB0 -b 460800 flash monitor
```

串口按实际设备修改（Linux 一般是 `/dev/ttyUSB0`，macOS 一般是 `/dev/tty.usbserial-*`）。

已编译的 merged bin 见原作者的 Releases：<https://github.com/ZyoungInc/xueersi-idf/releases/latest>（`xiaomiao-merged.bin`，从 `0x0` 刷入）。

## 来源与署名

本仓库是对以下公开项目的整理合并，**版权归原作者所有**，请保留下列署名与来源：

- **ESP-IDF 固件与硬件协议资料**：ZYoungInc（杨钟）— <https://github.com/ZyoungInc/xueersi-idf>
  - 原作者的《使用与署名要求》原文见 [`firmware/README.md`](firmware/README.md#使用与署名要求)：本项目完全免费提供给爱好者学习交流，二次开发、转载、分发、商用或以任何形式使用本项目内容时，**务必保留并明确引用原作者与本项目来源**。
- **LVGL 动画演示工程与开发手册**：xuyuejia（hellx）— <https://github.com/xuyuejia/XUEERSI_ESP32_Board>
- **原理图**：ID「我为电波狂」测量绘制
- **资料汇总**：`docs/xueersi-xiaomiao.md` 基于 `pysn2012/xueersi-xiaomiao`（Apache-2.0）、`diegosanzmartin/Reversing-Meowbit-v1`（MIT）、`initdc/mpy-xueersi-coding-esp32`（MPL-2.0）与微信公众号「PY学习笔记」等社区资料整理
- **第三方组件**：`lvgl`（MIT，通过 ESP-IDF 组件管理器获取）与 `esp_lvgl_port`（Apache-2.0，含 `license.txt`，来自 Espressif esp-bsp）

更完整的出处清单见 [`ATTRIBUTION.md`](ATTRIBUTION.md)。
