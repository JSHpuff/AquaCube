# AquaCube

> 掌上型超低功耗全像桌面水族箱

<p align="center">
  <img src="proto/aquacube_3d_product.jpg" alt="AquaCube 3D Product Render" width="46%" />
  &nbsp;&nbsp;
  <img src="proto/aquacube_exploded_view.jpg" alt="AquaCube Exploded View" width="46%" />
</p>

## Overview

AquaCube 是一款無線長續航的掌上型全像桌面水族箱。以 Lattice `iCE40UP5K` FPGA 負責 60 FPS 硬體渲染與感測中斷，搭配 1.5 吋 `SSD1351` OLED 裸屏與 30 mm 分光稜鏡呈現純黑懸浮視覺；`ESP32-S3` 平時維持 Deep Sleep，僅於按鍵喚醒時開啟 BLE 設定與定時量測電量，目標無線續航 9–12 天。

## Hardware

| 項目 | 規格 |
| --- | --- |
| **FPGA** | Lattice `iCE40UP5K-SG48I` |
| **外部儲存** | Winbond `W25Q32` 4 MB SPI Flash |
| **無線 MCU** | `ESP32-S3-MINI-1-N8` |
| **顯示與光學** | 1.5" `SSD1351` OLED 裸屏 ＋ 30×30×30 mm 分光稜鏡 |
| **感測器** | `LIS3DH` ＋ `VEML7700` |
| **電源樹** | `TLV62569` ×2 ＋ `TPS61040` ＋ `TP4056` ＋ `AO3401A` |
| **電池** | `603040` 3.7V 800 mAh 鋰聚合物電池 |
| **工具鏈** | `OSS CAD Suite`、`ESP-IDF`、`KiCad 8/9` |

## Development Toolchain

| 工具 | 用途 |
| --- | --- |
| **OSS CAD Suite** | FPGA 合成、佈局繞線、模擬與波形檢視 |
| **ESP-IDF** | ESP32-S3 Deep Sleep、BLE 與 ADC 韌體開發 |
| **KiCad 8/9** | 電路圖與 4 層 PCB Layout 設計 |
| **Antigravity IDE** | Verilog / C 程式開發與終端機建置 |

## Milestones

- [x] **M1**：規格定案、BOM 確認與 PoC 零件採購
- [ ] **M2**：FPGA RTL 開發與模擬驗證
- [ ] **M3**：PoC 實機點亮與全功能整合
- [ ] **M4**：Rev 1.0 自製 4 層 PCB 打板與回流焊
- [ ] **M5**：3D 外殼組裝、續航實測與發布
