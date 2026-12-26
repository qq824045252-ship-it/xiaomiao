# 来源与署名 / Attribution

本仓库是把小喵掌机（学而思编程机 / XiaoMiao）的公开资料与两个 ESP-IDF 工程合并整理而成。**所有代码与文档的版权归原作者所有。**

## 上游项目

| 内容 | 原作者 | 来源 | 许可 |
|------|--------|------|------|
| `firmware/`（ESP-IDF 固件、GD32 工程、硬件协议资料、`firmware/README.md`、`docs/xueersi-xiaomiao-schematic.pdf`） | ZYoungInc (Yang Zhong) | <https://github.com/ZyoungInc/xueersi-idf> | 无 LICENSE 文件；作者在 README 的「使用与署名要求」中声明：完全免费提供给爱好者学习、交流和等非营利目的，二次开发、转载、分发、商用或以任何形式使用本项目内容时，必须保留并明确引用原作者与本项目来源 |
| `lvgl-demo/`（LVGL 动画演示工程、`lvgl-demo/README.md`） | xuyuejia (hellx) | <https://github.com/xuyuejia/XUEERSI_ESP32_Board> | 仓库未声明许可证 |
| `docs/xiaomiao-dev-manual.md`（开发手册 v1.5） | hellx / 社区整理 | 同上仓库 + 微信公众号「PY学习笔记」等 | 文档内注明「非学而思官方资料」 |
| `docs/xueersi-xiaomiao-schematic.pdf`（原理图） | ID「我为电波狂」测量绘制 | 经 ZYoungInc/xueersi-idf 公开 | — |
| `docs/xueersi-xiaomiao.md`（硬件/协议笔记） | 社区整理 | 参考 `pysn2012/xueersi-xiaomiao`（Apache-2.0）、`diegosanzmartin/Reversing-Meowbit-v1`（MIT）、`initdc/mpy-xueersi-coding-esp32`（MPL-2.0）等 | 整理稿，引用关系见文中链接 |
| `docs/xiaomiao.png` | 上游标注图 | `pysn2012/xueersi-xiaomiao`（`image/xiaomiao.png`） | Apache-2.0 |

## 本仓库内的第三方组件

- `lvgl-demo/components/esp_lvgl_port/` — Espressif `esp_lvgl_port` v2.8.0，Apache-2.0（见目录内 `license.txt`）
- `lvgl` — LVGL 9，MIT；未随仓库提供，由 ESP-IDF 组件管理器按 `firmware/main/idf_component.yml`（`lvgl/lvgl: "9.5.0"`）拉取
- `firmware/GD32_firmware/Firmware/` — GigaDevice GD32F3x0 标准外设库与 ICE/USBFS 库，BSD-3-Clause（见 `GD32_firmware/Project/readme.txt` 内版权声明）
- `lvgl-demo/main/main.c` 中 ST7735 初始化序列等参考资料来自社区公开仓库（见文内注释）

## 本仓库整理时所做的改动

- 把原本两份独立的工程目录合并为一个仓库：`xueersi-idf-demo` → `firmware/`，`XUEERSI_ESP32_Board-master` → `lvgl-demo/`
- 把通用文档（`xueersi-xiaomiao.md`、`xiaomiao-dev-manual.md`、原理图 PDF、标注图）统一放到 `docs/`，重写根 `README.md`，新增本文件
- 修正 `lvgl-demo/README.md` 的构建/烧录章节为通用 `idf.py` 命令（原文写死了 Windows 路径），开发手册中的串口号改为 `/dev/ttyUSB0` 示例
- **未删除任何原始文件**：`esptool-windows-amd64/`（含 `rom/letsgo.bin`）、`lvgl-demo/build.{bat,ps1,py}`、`flash.py`、`all.py` 均随仓库提供（仅对 Linux/macOS 无用，路径需自行改）；`firmware/` 下保留与 `docs/` 重复的 `xueersi-xiaomiao.md` 与原理图，与原快照一致
- 未改动任何一行 `main.c` / GD32 源码/ sdkconfig。若需向上游对齐（`ZyoungInc/xueersi-idf` 的 main 分支已新增 ESP-NOW pairing 与 motion_level 模块），请直接从上游拉取。

## 版权与联系

- 原作者 ZYoungInc 在 `firmware/README.md` 中留的联系方式（wechat/tel: 15657325738）保持原样，请勿滥用。
- 如果原作者认为本仓库的整理方式不妥，欢迎提 Issue 或联系删除。
