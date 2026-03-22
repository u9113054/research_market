# XDMA Codec 驗證環境架構圖 — 以 Chisel 開發為例

## 1. 系統總覽架構圖

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                          HOST 工作站 (x86 Linux)                            ║
║                                                                            ║
║  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────────────┐   ║
║  │  Test Stimulus   │  │  Reference Model │  │  Bit-Exact Comparator   │   ║
║  │  Generator       │  │  (SW Codec)      │  │                        │   ║
║  │                  │  │                  │  │  FPGA Output  vs  Ref  │   ║
║  │  Raw YUV Frame   │  │  x264 / x265    │  │       ↓            ↓   │   ║
║  │  Sequence        │  │  ffmpeg          │  │   ┌──────────────────┐ │   ║
║  │  (.yuv files)    │  │  Golden C Model  │  │   │  PASS / FAIL    │ │   ║
║  └───────┬──────────┘  └────────┬─────────┘  │   │  PSNR / SSIM    │ │   ║
║          │                      │             │   └──────────────────┘ │   ║
║          │                      │             └───────────▲────────────┘   ║
║          ▼                      ▼                         │               ║
║  ┌───────────────────────────────────────────────────────────────────┐     ║
║  │                    Host Test Application                          │     ║
║  │                   (C / C++ / Python)                              │     ║
║  │                                                                   │     ║
║  │  1. 寫入 Codec 設定 → /dev/xdma0_user (AXI-Lite BAR1)           │     ║
║  │  2. 送出原始影像   → /dev/xdma0_h2c_0 (H2C DMA)                 │     ║
║  │  3. 接收編碼結果   ← /dev/xdma0_c2h_0 (C2H DMA)                 │     ║
║  │  4. 等待中斷通知   ← /dev/xdma0_events_0                        │     ║
║  └──────────────────────────────┬────────────────────────────────────┘     ║
║                                 │                                         ║
║  ┌──────────────────────────────┴────────────────────────────────────┐     ║
║  │                    XDMA Linux Driver (xdma.ko)                    │     ║
║  │  • Scatter-Gather DMA descriptor 管理                            │     ║
║  │  • MSI-X 中斷處理                                                │     ║
║  │  • Character device: h2c_0, c2h_0, control, user, events        │     ║
║  └──────────────────────────────┬────────────────────────────────────┘     ║
╚═════════════════════════════════╪════════════════════════════════════════════╝
                                  │ PCIe Gen3 x8 (~7 GB/s)
                                  │
╔═════════════════════════════════╪════════════════════════════════════════════╗
║   FPGA (e.g. Kintex UltraScale+)│                                          ║
║                                 ▼                                          ║
║  ┌──────────────────────────────────────────────────────────────────┐      ║
║  │                        XDMA IP Core                              │      ║
║  │                  (Xilinx DMA/Bridge for PCIe)                    │      ║
║  │                                                                  │      ║
║  │  ┌────────────┐  ┌─────────────────────────────────────────┐    │      ║
║  │  │  PCIe Hard │  │            DMA Engine                    │    │      ║
║  │  │   Block    │  │                                         │    │      ║
║  │  │            │  │  ┌─────────┐        ┌─────────┐        │    │      ║
║  │  │  SerDes    │◄►│  │ H2C Ch0 │        │ C2H Ch0 │        │    │      ║
║  │  │  TLP       │  │  │ Desc Eng│        │ Desc Eng│        │    │      ║
║  │  │  Parser    │  │  │ DataMov │        │ DataMov │        │    │      ║
║  │  │            │  │  └────┬────┘        └────▲────┘        │    │      ║
║  │  │  BAR0:     │  │       │                  │              │    │      ║
║  │  │   XDMA Reg │  │  m_axis_h2c_0      s_axis_c2h_0       │    │      ║
║  │  │  BAR1:     │  │  (AXI-Stream)      (AXI-Stream)       │    │      ║
║  │  │   User Reg │  │  256b @250MHz      256b @250MHz        │    │      ║
║  │  │            │  │                                         │    │      ║
║  │  └────────────┘  │  m_axi_lite ──► AXI-Lite Master        │    │      ║
║  │                  │  usr_irq_req[15:0] ◄── IRQ Input        │    │      ║
║  │                  └─────────────────────────────────────────┘    │      ║
║  └──────┬──────────────────┬──────────────────┬───────────────────┘      ║
║         │ AXI-Stream H2C   │ AXI-Stream C2H   │ AXI-Lite                 ║
║         ▼                  ▲                   ▼                          ║
║  ┌─────────────┐    ┌─────────────┐    ┌──────────────────────────┐      ║
║  │ Async FIFO  │    │ Async FIFO  │    │   CSR Register Block     │      ║
║  │ (CDC)       │    │ (CDC)       │    │   (Chisel Generated)     │      ║
║  │ 250MHz →    │    │ → 250MHz    │    │                          │      ║
║  │ 200MHz      │    │ 200MHz      │    │  • codec_mode    [7:0]  │      ║
║  └──────┬──────┘    └──────▲──────┘    │  • frame_width  [15:0]  │      ║
║         │                  │           │  • frame_height [15:0]  │      ║
║         ▼                  │           │  • qp_value      [7:0]  │      ║
║  ┌──────────────┐          │           │  • start_trigger  [0]   │      ║
║  │    Frame     │          │           │  • done_status    [0]   │      ║
║  │ Depacketizer │          │           │  • error_flags   [7:0]  │      ║
║  │              │          │           └──────────┬───────────────┘      ║
║  │ • 256b→pixel │          │                      │ config bus            ║
║  │ • Strip hdr  │          │                      │                      ║
║  │ • Align data │          │                      │                      ║
║  └──────┬───────┘          │                      │                      ║
║         │                  │                      │                      ║
║         ▼                  │                      ▼                      ║
║  ┌══════════════════════════════════════════════════════════════════┐     ║
║  ║                                                                  ║     ║
║  ║              CODEC CORE (DUT) — Chisel Generated                 ║     ║
║  ║                                                                  ║     ║
║  ║   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────────┐  ║     ║
║  ║   │  Input   │──►│Transform │──►│ Quantize │──►│  Entropy   │  ║     ║
║  ║   │  Buffer  │   │  (DCT/   │   │          │   │  Coding    │  ║     ║
║  ║   │          │   │   Wavelet)│   │          │   │ (CABAC/    │  ║     ║
║  ║   └──────────┘   └──────────┘   └──────────┘   │  CAVLC)    │  ║     ║
║  ║                                                 └─────┬──────┘  ║     ║
║  ║        ▲                                              │         ║     ║
║  ║        │            ┌──────────────────┐              │         ║     ║
║  ║        └────────────│ Reference Frame  │              │         ║     ║
║  ║       (Inter-pred)  │ Buffer (BRAM/DDR)│              │         ║     ║
║  ║                     └──────────────────┘              │         ║     ║
║  ║                                                       │         ║     ║
║  ╚═══════════════════════════════════════════════════════╪═════════╝     ║
║                                                          │               ║
║                                                          ▼               ║
║                                                   ┌──────────────┐      ║
║                                                   │    Frame     │      ║
║                                                   │  Packetizer  │      ║
║                                                   │              │      ║
║                                                   │ • Add header │      ║
║                                                   │ • Set tlast  │      ║
║                                                   │ • Pad to 256b│      ║
║                                                   └──────┬───────┘      ║
║                                                          │               ║
║                                              C2H FIFO ◄──┘               ║
║                                                                          ║
║  ┌────────────────────────────────────────────────────────────────┐      ║
║  │  usr_irq_req[0] ← Frame Done    usr_irq_req[1] ← Error       │      ║
║  └────────────────────────────────────────────────────────────────┘      ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## 2. Chisel 開發流程圖

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │                     Chisel / Scala 開發環境                          │
 │                                                                      │
 │   src/main/scala/                                                    │
 │   ├── codec/                                                         │
 │   │   ├── CodecTop.scala          ← 頂層模組 (AXI-Stream I/O)       │
 │   │   ├── InputStage.scala        ← Frame Depacketizer              │
 │   │   ├── TransformUnit.scala     ← DCT / Wavelet 轉換              │
 │   │   ├── QuantizerUnit.scala     ← 量化器                          │
 │   │   ├── EntropyCoder.scala      ← CABAC / CAVLC 熵編碼            │
 │   │   ├── OutputStage.scala       ← Frame Packetizer                │
 │   │   └── CSRBlock.scala          ← AXI-Lite 暫存器                 │
 │   ├── common/                                                        │
 │   │   ├── AxiStreamIO.scala       ← AXI-Stream Bundle 定義          │
 │   │   └── AxiLiteSlaveIO.scala    ← AXI-Lite Bundle 定義            │
 │   └── Top.scala                   ← Elaboration entry point         │
 │                                                                      │
 │   src/test/scala/                                                    │
 │   ├── CodecTopTest.scala          ← ChiselTest 整合測試              │
 │   ├── TransformUnitTest.scala     ← 單元測試                        │
 │   └── ...                                                            │
 └──────────────────────────┬───────────────────────────────────────────┘
                            │
                     sbt "runMain elaborate"
                            │
                            ▼
 ┌──────────────────────────────────────────────────────────────────────┐
 │                         FIRRTL Compiler                              │
 │                                                                      │
 │   .scala  ──►  FIRRTL IR (.fir)  ──►  Optimization Passes  ──►  .v │
 └──────────────────────────┬───────────────────────────────────────────┘
                            │
              ┌─────────────┼─────────────────┐
              ▼                               ▼
 ┌────────────────────────┐    ┌──────────────────────────────────────┐
 │   Pre-Synthesis 驗證    │    │         Vivado TCL Flow              │
 │                        │    │                                      │
 │  ChiselTest            │    │  1. create_project                   │
 │  + Treadle (快速)       │    │  2. add_files (Chisel *.v)          │
 │  + Verilator (精確)     │    │  3. create_ip (XDMA configuration)  │
 │                        │    │     • PCIe Gen3 x8                   │
 │  ┌──────────────────┐  │    │     • 1x H2C + 1x C2H (Stream)     │
 │  │  Unit Tests      │  │    │     • BAR1: AXI-Lite 64KB           │
 │  │  • 驅動 tvalid   │  │    │     • 256-bit AXI-Stream            │
 │  │  • 檢查 tready   │  │    │  4. add top_wrapper.v               │
 │  │  • 比對 golden   │  │    │  5. add constraints (.xdc)          │
 │  └──────────────────┘  │    │  6. synth_design                    │
 │                        │    │  7. place_design                    │
 │  ┌──────────────────┐  │    │  8. route_design                   │
 │  │  Waveform Debug  │  │    │  9. write_bitstream                 │
 │  │  (VCD → GTKWave) │  │    │                                      │
 │  └──────────────────┘  │    │  Output: design.bit                  │
 └────────────────────────┘    └──────────────────┬───────────────────┘
                                                  │
                                                  ▼
                               ┌──────────────────────────────────────┐
                               │       FPGA 部署 & 執行驗證            │
                               │                                      │
                               │  $ vivado -mode batch                │
                               │      -source program.tcl             │
                               │                                      │
                               │  $ sudo insmod xdma.ko               │
                               │  $ ls /dev/xdma0_*                   │
                               │                                      │
                               │  $ ./codec_test                      │
                               │      --input test_1080p.yuv          │
                               │      --reference ref_bitstream.h264  │
                               │      --compare bit-exact             │
                               └──────────────────────────────────────┘
```

---

## 3. 資料流詳細時序圖

```
時間軸 ──────────────────────────────────────────────────────────►

Host 端:
  ┌─────┐  ┌──────────┐  ┌───────────┐         ┌──────────┐  ┌─────────┐
  │ CFG │  │ H2C DMA  │  │  等待中斷  │         │ C2H DMA  │  │ 比對    │
  │寫CSR│─►│送 Frame 0│─►│ (poll     │────────►│讀編碼結果│─►│驗證     │
  │     │  │ Raw YUV  │  │  events)  │         │         │  │PASS/FAIL│
  └─────┘  └──────────┘  └───────────┘         └──────────┘  └─────────┘
     │          │              │                     ▲             │
     │          │    PCIe      │                     │    PCIe     │
─────┼──────────┼──────────────┼─────────────────────┼─────────────┼──────
     │          │    FPGA      │                     │             │
     ▼          ▼              │                     │             │
  ┌─────┐  ┌──────────┐  ┌────┴──────────────────────┴───┐
  │ CSR │  │ Depack   │  │         CODEC CORE              │
  │ Reg │  │ + Input  │─►│                                │
  │ Set │  │ FIFO     │  │  Transform → Quantize → Entropy │──► Packetizer
  └─────┘  └──────────┘  │                                │    → C2H FIFO
                          │  usr_irq_req[0] = 1 (完成!)    │    → XDMA
                          └────────────────────────────────┘

典型延遲 (1080p H.264):
  • H2C 傳輸 3.1MB raw frame:  ~0.5 ms  (@ 7 GB/s PCIe Gen3 x8)
  • Codec 編碼延遲:            ~1-10 ms  (依實作 pipeline 深度)
  • C2H 傳輸 ~30KB 編碼結果:   ~0.005 ms
  • 總 round-trip:             ~2-11 ms per frame
```

---

## 4. Chisel 模組介面設計範例

```
                    ┌─────────────────────────────────────┐
                    │         CodecTop (Chisel)            │
                    │                                     │
    AXI-Stream H2C  │  ┌───────────┐    ┌──────────────┐ │  AXI-Stream C2H
   ─────────────────┤►│ Decoupled  │    │  Decoupled   │├──────────────────►
    tdata [255:0]   │  │  Input     │    │   Output     │ │  tdata [255:0]
    tkeep  [31:0]   │  │  (H2C)     │    │   (C2H)      │ │  tkeep  [31:0]
    tlast           │  │            │    │              │ │  tlast
    tvalid/tready   │  └─────┬─────┘    └──────▲───────┘ │  tvalid/tready
                    │        │                 │         │
    AXI-Lite Slave  │  ┌─────▼─────────────────┴───────┐ │  Interrupt Out
   ─────────────────┤►│        Processing Pipeline      │├──────────────────►
    awaddr/wdata    │  │                                │ │  usr_irq_req[1:0]
    araddr/rdata    │  │  InputStage → Transform →      │ │
                    │  │  Quantize → EntropyCoder →     │ │
                    │  │  OutputStage                    │ │
                    │  └────────────────────────────────┘ │
                    │                                     │
                    │  Chisel DecoupledIO 直接對應:       │
                    │    valid  ↔ tvalid                  │
                    │    ready  ↔ tready                  │
                    │    bits   ↔ {tdata, tkeep, tlast}   │
                    └─────────────────────────────────────┘
```

---

## 5. XDMA Codec 驗證環境的優劣分析

### 優勢

| 項目 | 說明 |
|------|------|
| **實際速度驗證** | FPGA 上跑 codec 可達接近 real-time，比 RTL simulation 快 100-1000x |
| **長時間壓力測試** | 可連續跑數千幀驗證穩定性，simulation 做不到 |
| **Host 端驗證邏輯簡單** | 透過標準 file I/O (`read`/`write`) 操作 XDMA device，C/Python 即可 |
| **與 SW codec 並行比對** | Host CPU 同時跑 reference model，即時 bit-exact 比較 |
| **Chisel 參數化** | 同一份 Chisel 程式碼可產生不同規格的 codec (解析度、色彩空間) |

### 注意事項

| 項目 | 說明 |
|------|------|
| **除錯困難** | FPGA 上除錯需用 Vivado ILA (Integrated Logic Analyzer)，不如 simulation 直觀 |
| **編譯時間長** | Vivado synthesis + implementation 可能需 30 分鐘 ~ 數小時 |
| **XDMA 無法用 ChiselTest** | XDMA 是 Xilinx 加密 IP，ChiselTest 只能測 codec core 本身 |
| **時鐘域交叉** | PCIe 250MHz ↔ Codec clock 需 async FIFO，設計需謹慎 |

---

## 6. 關鍵參數速查表

| 參數 | 典型值 |
|------|--------|
| PCIe Gen3 x8 有效頻寬 | ~7 GB/s |
| XDMA AXI-Stream 寬度 | 256-bit @ 250 MHz |
| 最大 H2C / C2H 通道數 | 各 4 個 |
| 1080p YUV420 幀大小 | ~3.1 MB |
| 4K YUV420 幀大小 | ~12.4 MB |
| 典型視頻壓縮比 | 50:1 ~ 200:1 |
| BAR0 (XDMA 暫存器) | 64 KB |
| BAR1 (User AXI-Lite) | 4 KB ~ 1 MB 可配置 |
| MSI-X 中斷向量 | 最多 32 個 (16 user + 16 DMA) |
