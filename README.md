# AquaCube

> **掌上型超低功耗全像桌面水族箱 — Lattice `iCE40UP5K` FPGA 硬體渲染 × 無線長續航光學裝飾品**

<p align="center">
  <img src="proto/aquacube_3d_product.jpg" alt="AquaCube 3D Product Render" width="46%" />
  &nbsp;&nbsp;
  <img src="proto/aquacube_exploded_view.jpg" alt="AquaCube Exploded View" width="46%" />
</p>

## 專案簡介（Overview）

**AquaCube** 是一款從零自研的掌上型偽全像桌面水族箱，專注於「**無線長續航**」與「**純黑懸浮光學質感**」的桌面光學裝飾品定位：

- **純黑懸浮視覺**：採用 1.5 吋 `SSD1351`（128×128）自發光 OLED 裸屏搭配 30×30×30 mm 45° 分光立方體稜鏡，徹底消除 TFT LCD 背光灰底漏光。
- **超低功耗雙晶片架構**：
  - **Lattice `iCE40UP5K-SG48I` FPGA**：全時負責 60 FPS 硬體渲染、8080 8-bit 並口局部刷新（Dirty Rectangle）、`W25Q32` Sprite 讀取，以及直接處理感測器中斷（平均電流 < 0.5 mA）。
  - **`ESP32-S3-MINI-1` MCU**：平時 100% 處於 Deep Sleep（~10 µA），僅在長按側鍵時喚醒開啟 BLE 更換魚種，或每小時喚醒 10 ms 量測電池電壓。
- **物理互動與智慧節電**：
  - 單顆 **`LIS3DH`** 三軸加速度計（直連 FPGA `I2C + INT1`）同時辨識稜鏡頂敲（Z 軸餵食）、左右側敲（±X/±Y 軸定向嚇魚）與晃動機身。
  - **`VEML7700`** 環境光感測器自動依室內亮度調整 OLED 對比度，節省 30–45% 面板功耗。
  - **零實體電源 LED**：低電量（< 3.4V）、充電狀態與 BLE 配對直接繪製於 OLED 角落，兼顧省電與光學純淨。
- **極致緊湊雙倉機構**：40×40 mm 4 層單板 PCB（0.8 mm）＋ 0.6 mm 無銅 FR4 實體中層隔板 ＋ `603040`（800 mAh）鋰電池，收納於 46×46×15 mm 底座中，目標 60 FPS 常亮無線續航 **9–12 天**。

---

## 核心硬體規格（Hardware Summary）

| 項目 | 規格 |
|---|---|
| **FPGA** | Lattice `iCE40UP5K-SG48I` (QFN-48, 128 KB SPRAM) |
| **外部儲存** | Winbond `W25Q32` (32Mbit / 4MB SPI Flash) |
| **無線與管理 MCU** | `ESP32-S3-MINI-1-N8` (Deep Sleep ~10 µA, BLE 5) |
| **顯示與光學** | 1.5" `SSD1351` OLED 裸屏 (8080 並口, 12V) ＋ 30×30×30 mm 50:50 分光稜鏡 |
| **感測器** | `LIS3DH`（三軸敲擊／晃動）＋ `VEML7700`（環境光自動調光） |
| **電源樹 (Rev 1.0)** | `TLV62569` ×2 (3.3V / 1.2V Low-Iq Buck) ＋ `TPS61040` (12V OLED Boost) ＋ `TP4056` + `AO3401A` Power-Path |
| **電池** | `603040` 3.7V 800 mAh 鋰聚合物電池 (BSMI) |
| **開源工具鏈** | `OSS CAD Suite` (`Yosys` + `nextpnr-ice40` + `icepack` + `iverilog` + `GTKWave`)、`ESP-IDF`、`KiCad 8/9` |

---

## 開發工具介紹（Development Toolchain）

本專案全面採用開源與免費工程工具鏈，兼顧快速迭代與版控自動化：

| 工具 | 用途 | 說明 |
| --- | --- | --- |
| **OSS CAD Suite** | FPGA 全流程開源工具鏈 | 整合 `Yosys`（RTL 合成）、`nextpnr-ice40`（佈局繞線與時序分析）、`icepack`（產出 `.bin` Bitstream）、`iverilog` / `vvp`（模擬測試）與 `GTKWave`（波形檢視），編譯 `iCE40UP5K` 僅需 2–5 秒。 |
| **ESP-IDF** | ESP32-S3 韌體開發框架 | 負責 Deep Sleep 超低功耗休眠、BLE GATT 設定服務、側鍵喚醒與定時 ADC 電池電壓量測。 |
| **KiCad 8/9** | 電路圖與 4 層 PCB 設計 | 繪製 PoC 與 Rev 1.0 電路圖、40×40 mm 4 層單板 Layout，並匯出 Gerber 與 0.10 mm 無框鋼網 `F_Paste` 製造檔。 |
| **Antigravity IDE** | 統一開發環境 | 搭配 `Verilog-HDL/SystemVerilog` 擴充功能與內建終端機，一站式撰寫 Verilog、C、Makefile 與執行自動化模擬。 |

---

## 專案進度（Milestones）

- [x] **M1 — 需求定案與 PoC 採購**：完成 PRD、雙階段 BOM、PoC 原理圖、Rev 1.0 PCB 佈局規劃與 PoC 零件下單
- [ ] **M2 — FPGA RTL 開發與模擬驗證**：建置 OSS CAD Suite、撰寫 SSD1351 8080 驅動、W25Q32 SPI、I2C Master 與 60 FPS 動畫引擎
- [ ] **M3 — PoC 實機點亮與系統整合**：完成麵包板實機驗證、LIS3DH 門檻調校、VEML7700 調光與 ESP32-S3 BLE 整合
- [ ] **M4 — Rev 1.0 自製 4 層 PCB 打板與回流焊**：KiCad 4 層板設計、0.10 mm 鋼網＋熱風槍手工回流焊與電源 Bring-up
- [ ] **M5 — 3D 雙倉外殼組裝與續航實測**：完成外殼組裝、9–12 天連續續航實測與成果發布

---

## 檔案與目錄索引（Repository Structure）

```text
AquaCube/
├── README.md                              # 專案總覽（本文件）
├── HARDWARE_SPEC.md                       # 硬體架構與雙階段 BOM（Markdown 版）
├── AquaCube_BOM.xlsx                      # PoC / Rev 1.0 雙分頁採購 BOM（含連結）
├── docs/
│   ├── AquaCube_PRD_v1.0.docx             # 產品需求規格書（含 3D 與爆炸圖）
│   ├── AquaCube_WBS.xlsx                  # 工作分解結構（5 大里程碑 / 23 工作包）
│   └── AquaCube_Gantt.xlsx                # 10 週專案甘特圖排程
└── proto/
    ├── aquacube_3d_product.jpg            # 3D 產品外觀示意圖
    ├── aquacube_exploded_view.jpg         # 7 層結構爆炸圖
    ├── pcb_layout_rev1.html               # 1:1 比例互動式 40×40 mm PCB 佈局圖
    ├── poc_circuit_schematic.drawio       # Draw.io 版 PoC 元件級原理圖
    └── kicad_poc/                         # KiCad 8/9 版 PoC 電路原理圖專案
```
