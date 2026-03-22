# Xilinx XDMA 架構 FPGA 採購指南

## 什麼是 XDMA

Xilinx XDMA (DMA/Bridge Subsystem for PCI Express) 是 Xilinx (現為 AMD) 提供的 PCIe DMA IP，支援透過 PCIe 介面在 Host (PC) 與 FPGA 之間進行高速資料傳輸。

主要特點：

- **H2C (Host-to-Card)** 和 **C2H (Card-to-Host)** 多通道 DMA
- 支援 PCIe Gen2 / Gen3 / Gen4（依 FPGA 系列而定）
- 開源 Linux/Windows 驅動程式（`dma_ip_drivers` on GitHub）
- AXI4 Memory Mapped 及 AXI4-Stream 介面

---

## 支援 XDMA 的 FPGA 開發板

| 開發板 | FPGA 晶片 | PCIe 規格 | 大約價格 (USD) | 適合用途 |
|--------|-----------|-----------|---------------|----------|
| **Xilinx/AMD Alveo U50** | XCU50 (UltraScale+) | PCIe Gen3 x16 / Gen4 x8 | ~$2,000–3,000 | HPC、AI 推論、網路加速 |
| **Xilinx/AMD Alveo U200** | XCU200 | PCIe Gen3 x16 | ~$4,000–6,000 | 資料中心加速 |
| **Xilinx/AMD Alveo U55C** | XCU55C | PCIe Gen3 x16 / Gen4 x8 | ~$3,000–5,000 | HBM 高頻寬應用 |
| **Xilinx KCU116** | XCKU5P (UltraScale+) | PCIe Gen3 x8 | ~$3,000–4,000 | 評估/開發用 |
| **Xilinx KCU1500** | XCKU115 | PCIe Gen3 x8 | ~$5,000+ | 資料中心原型 |
| **Xilinx AC701** | XC7A200T (Artix-7) | PCIe Gen2 x4 | ~$1,000–1,500 | 入門學習 |
| **Xilinx KC705** | XC7K325T (Kintex-7) | PCIe Gen2 x8 | ~$1,500–2,500 | 中階開發 |
| **第三方：Alinx / AXKU 系列** | Kintex UltraScale+ | PCIe Gen3 x8 | ~$500–1,500 | 性價比高、學習開發 |
| **第三方：Sqrl Acorn** | XC7A200T | PCIe Gen2 x4 | ~$50–150 (二手) | 極低成本入門 |

---

## 個人工作站開發適用性分析

### 結論：非常適合

XDMA 可以說是個人工作站上 FPGA 開發的主流方案。

### 優勢

1. **標準 PCIe 介面** — 直接插入桌機主機板的 PCIe 插槽，無需額外介面卡或嵌入式平台
2. **成熟驅動程式** — Xilinx 官方提供開源 `xdma` Linux 驅動，社群支援良好
3. **Vivado 免費版** — Vivado ML Standard (免費) 支援 Artix-7、Kintex-7 等系列，足以進行 XDMA 開發
4. **豐富範例** — Xilinx 提供完整的 XDMA example design，可快速上手
5. **軟硬體協同開發** — 在同一台工作站上寫 Host 端 C/Python 程式 + FPGA 韌體，開發迴圈短

### 注意事項

| 考量 | 說明 |
|------|------|
| **散熱** | 高階板卡 (Alveo) 需要良好機殼散熱，部分需主動風扇 |
| **電源** | 部分板卡需要額外 PCIe 6/8-pin 供電 |
| **授權** | UltraScale+ 系列需要 Vivado 付費授權（約 $2,995/年），7 系列免費 |
| **IOMMU** | Linux 上若啟用 IOMMU/VT-d，需正確設定才能讓 XDMA 驅動正常運作 |
| **PCIe 插槽** | 確認主機板有對應的 PCIe x8/x16 實體插槽 |

---

## 推薦入門路線

```
入門 (預算 < $500)
  → 二手 Sqrl Acorn / Alinx 7 系列板卡
  → PCIe Gen2, Vivado 免費版

中階 (預算 $1,000–3,000)
  → KC705 / KCU116 / Alinx KU 系列
  → PCIe Gen2/Gen3

進階 (預算 $3,000+)
  → Alveo U50 / U55C
  → PCIe Gen3/Gen4, HBM
```

---

## 替代方案比較

| 方案 | 優點 | 缺點 |
|------|------|------|
| **XDMA (PCIe)** | 高頻寬、低延遲、主流方案 | 需 PCIe 插槽、除錯需 JTAG |
| **USB (FT601/FX3)** | 便宜、攜帶方便 | 頻寬低 (~400 MB/s)、延遲高 |
| **Ethernet (10G)** | 遠端存取方便 | 開發門檻高、延遲不穩定 |
| **嵌入式 SoC (Zynq)** | 內建 ARM、自成一體 | 無法直接利用 Host CPU 資源 |
