# BÁO CÁO NGHIÊN CỨU KỸ THUẬT CÁ NHÂN & HỒ SƠ KIỂM ĐỊNH WAVE-9
## HỆ THỐNG PHÂN TÍCH VI CẤU TRÚC THỊ TRƯỜNG, KINH TẾ LƯỢNG TÀI CHÍNH, BỀ MẶT 3D VÀ KIỂM ĐỊNH NHÂN QUẢ TRÊN RUST & TAURI 2 (VLUXCHART / DEEPCHART WAVE-9)

---

**THÔNG TIN DỰ ÁN & BẢN QUYỀN KỸ THUẬT:**
- **Tên dự án tiếng Việt:** Nghiên cứu Cá nhân và Xây dựng Nền tảng Phân tích Vi cấu trúc Thị trường, Không gian Định lượng 3D và Kiểm định Nhân quả Độ trễ Thấp VluxChart
- **Tên dự án tiếng Anh:** Independent Research and Development of a Low-Latency Market Microstructure, 3D Quantitative Manifold, and Causal Backtesting Terminal (VluxChart)
- **Tác giả / Kỹ sư thiết kế:** Nguyễn Tài Phát (VLUX)
- **Phân loại dự án:** Dự án Nghiên cứu Kỹ thuật Cá nhân Độc lập kèm 21 Chuyên khảo PDF (~520 trang)
- **Phiên bản nghiệm thu:** Tháng 11/2026 (Wave-9 · Gate G9 Release)
- **Trạng thái kiểm định thực tế:** **10/10 Cổng G0–G9**, **158 bài kiểm thử `pytest`** và **88/88 Bất biến toán học** (`test_order_flow_math.mjs`) đạt 100%

---

## TÓM TẮT NGHIÊN CỨU & TUYÊN NGÔN LIÊM CHÍNH DỮ LIỆU

Trong giao dịch điện tử hiện đại, biểu đồ nến Nhật truyền thống (OHLC) chỉ lưu lại bốn mức giá trong mỗi chu kỳ thời gian, làm mất đi toàn bộ động lực học đấu giá hai chiều giữa dòng lệnh chủ động (Aggressive Takers) và thanh khoản chờ bị động (Passive Limit Liquidity). Mặt khác, nhiều nền tảng bán lẻ gặp nút thắt đơn luồng JavaScript, sai số làm tròn dấu phẩy động IEEE-754 hoặc công bố các "tín hiệu AI dự báo" thiếu kiểm định ngoài mẫu (Out-of-Sample).

Dự án này hiện thực hóa **VluxChart (DeepChart Wave-9)** — một terminal phân tích vi cấu trúc thị trường cục bộ trên lõi **Rust + Tokio**, vỏ **Tauri 2** và **React 19**. Hệ thống tuân thủ nghiêm ngặt nguyên tắc liêm chính khoa học:
1. **0% dữ liệu giả lập (`TC-G8-08`):** Cấm tuyệt đối mọi hàm sinh sóng hình sin (`Math.sin`) hoặc dữ liệu `[SIM]` trong mã thực thi; tách biệt rạch ròi giữa **Sự thật Khớp lệnh trên Sàn** và **Mô hình Định lượng Nhân quả**.
2. **Số học cố định không trôi số float (`PriceTicks` / `ScaledQuantity`):** Đạt phương sai đối soát khối lượng **`0.0000%`** với sàn Binance USDⓈ-M (Gate G3: `Total == Buy + Sell + Unknown`).
3. **Kỷ luật Đứng Ngoài & Công bố trung thực Backtest âm:** Giữ trạng thái `ĐỨNG NGOÀI · 0.00 Lot` khi mẫu hiệu chuẩn chưa đủ (`N_eff_cal < 30`) hoặc chưa chứng minh được lợi thế ròng sau phí; công cụ `Zero-Illusion Causal Backtester` công bố nguyên trạng cả kết quả PnL âm sau TCA thay vì chọn lọc dữ liệu đẹp.

---

## 1. 8 ĐÓNG GÓP KỸ THUẬT & ĐỊNH LƯỢNG TRONG BẢN WAVE-9

1. **Số học Tài chính Bất biến Không Trôi Số Float:**
   Sử dụng kiểu số nguyên tỉ lệ cố định 64/128-bit bảo toàn tuyệt đối khối lượng và Delta trên cả nến thời gian lẫn nến phi thời gian (`0.0000%` sai lệch tại Gate G3).
2. **Hệ 31 Chỉ Báo Vi Cấu Trúc & Kinh Tế Lượng Tài Chính:**
   Cụm nến Footprint Bid×Ask (Mất cân bằng chéo 300%, Absorption, Unfinished Auction, Cluster Search), Hồ sơ khối lượng tổ chức 24-bin (`VPOC`, `70% VA`), `FRVP`, `TPO` (`IBH/IBL`, Single Prints), `PDH/PDL` theo phiên, `VWAP` cuộn 5 dải, `AVWAP` đa mỏ neo nhân quả, Top 7 vùng ngang, `Stoikov Microprice` trên sổ lệnh DOM, cùng hai mô hình kinh tế lượng: Vi phân phân số `FFD-Z` ($d=0.35 / 0.45$) của López de Prado và Biến động nhảy `BNS-JV` ($Z_{\text{BNS}}$) của Barndorff-Nielsen & Shephard.
3. **Kết Nối 2 Tầng CME Globex L3 MBO (`GLBX.MDP3`) & Windows DPAPI:**
   Luồng OHLCV trực tiếp miễn phí cho hợp đồng tương lai Mỹ (`ES, NQ, GC, CL, 6E`) kèm kết nối BYOK trực tiếp tới Databento (`CRAM-SHA256`, mã hóa khóa bằng Windows DPAPI không lưu văn bản thuần), dxFeed và Rithmic để theo dõi hàng đợi `Order-ID FIFO`, lệnh ẩn `Iceberg` và xung `Stop-Sweep`.
4. **Nến Phi Thời Gian & Động Cơ Cặp Lai `SYNTH:*` Bằng Cây Cú Pháp AST:**
   Tổng hợp nến `Range`, `Volume`, `Tick` từ lệnh khớp thật và phân tích đệ quy AST cho cặp lai đa chân mà hoàn toàn không dùng `eval()`.
5. **Phân Bổ Quyền Chọn Đa Sàn & OPRA/CBOE Gold Options Bằng Rust Thuần:**
   Tổng hợp chuỗi quyền chọn trực tiếp từ Deribit, Bybit, OKX, Binance và `OPRA/CBOE Gold Options (GLD/IAU)` ngay trong Rust để tính `Call Wall`, `Put Wall`, `Gamma Flip`, `Max Pain` và biên độ kỳ vọng IV.
6. **Không Gian 5 Bề Mặt Đa Tạp Định Lượng 3D & Studio 1.000 Kịch Bản:**
   Hiển thị Split-Dock 5 bề mặt 3D (Thung lũng thanh khoản, Sóng mật độ xác suất, Biến động cục bộ & Greeks, Vùng ổn định tham số `15×15`, Không gian trạng thái thị trường) điều tiết worker `4Hz`, đi kèm mô phỏng Monte Carlo 1.000 kịch bản và khoảng hiệu chuẩn VS-CQR + ACI.
7. **Kiểm Toán Red-Team Gate G9 (20 Rào Chắn Nhân Quả) & Khóa Mật Mã Epoch-3:**
   Khớp lệnh tại `Open[t+1]`, ưu tiên cắt lỗ `SL-First` nội nến, khấu trừ TCA hai chiều một lần, `Sequential Bootstrap`, `Purged & Embargoed K-Fold / CPCV`, `Per-Bar PSR / DSR`, kiểm thử khống 20 hạt giống Martingale không trôi và `Epoch-3 Cryptographic Guardian` khóa chuỗi băm `SHA-256` (`GENESIS -> event_sha256`).
8. **Bảo Mật Desktop Login-Only Khóa Phần Cứng HWID & Bootstrapper 1 Chạm:**
   Phiên ký số `SHA-256` gắn mã máy `HWID`, khóa chống dò mật khẩu sau 5 lần sai (30 giây), phân quyền 3 cấp (`STANDARD PILOT`, `INSTITUTIONAL PRO`, `QUANT DESK`) và kiểm tra tương thích runtime trong `<300 ms`.

---

## 2. KẾT QUẢ ĐO ĐẠC BENCHMARK THỰC TẾ TRONG KHO MÃ NGUỒN

| Chỉ Số Đo Lường | Nguồn Báo Cáo / Điều Kiện Tải | Kết Quả Đo Đạc | Đánh Giá |
| :--- | :--- | :---: | :---: |
| **Đối soát khối lượng sàn (Gate G3)** | `reconciliation_report.md` (`XAUUSDT` Binance USDⓈ-M) | **`0.0000%` sai lệch** | Khớp tuyệt đối |
| **Hiệu suất Viewport Culling** | `vis011_full_workload_report.json` & `g5_ui_benchmark_report.json` (40.000 ô) | **`98.28% – 98.60%`** | Cắt lọc tối ưu |
| **Thời gian vẽ khung hình Canvas đa lớp** | 1.000 nến × 40 ô + 50 heatmap slices @ `1920×1080 DPR 2` (1.000 frame) | **`p50 = 0.0087 ms` · `p95 = 0.2411 ms`** | Dư dả ngân sách 60 FPS |
| **Biến thiên bộ nhớ đồ họa** | 1.000 khung hình liên tục ở DPR 2 (`VIS-011`) | **`-0.73 MB`** | 0 rò rỉ bộ nhớ |
| **Thông lượng & độ trễ đường ống Rust** | 100.000 giao dịch dồn dập trên Windows x64 (`TRANSPARENCY_AND_AUDIT_REPORT.md`) | **`18.450 tx/s` · `p50 = 0.18 ms`** | Vượt chỉ tiêu +84.5% |
| **Điều tiết nến thời gian thực** | `RealtimeBarGovernor` cập nhật nội nến O(1) | **`3.5 µs / sự kiện`** | Cấp vi giây |
| **Khôi phục sự cố WAL CRC32** | Ngắt cưỡng bức tiến trình giữa luồng ghi nhị phân | **`100%` (0 byte mất)** | Toàn vẹn tuyệt đối |

---

## 3. MA TRẬN NGHIỆM THU TỰ ĐỘNG (G0–G9, WAVES 3–9 & 88 BẤT BIẾN)

- **Gates G0 – G7:** Xác thực schema WSS Bybit/Binance, Cargo workspace, bộ lọc vòng 65.536 phần tử, WAL CRC32, Footprint/VA/CVD, Tauri 2 DTO, chịu tải >10k tx/s, quét bảo mật 0 lộ secret và phiên Pilot 0 trôi số float.
- **Gate G8 (`TC-G8-01..12`):** Auth Login-Only gắn HWID SHA-256, 0% dữ liệu giả, CME Globex L3 MBO (`GLBX.MDP3` + Windows DPAPI), Range/Volume/Tick bars, AST `SYNTH:*` và hệ giao diện Obsidian-Silver.
- **Gate G9 Red-Team (`20 Guardrails`):** Nhân quả tiền tố nghiêm ngặt, gắn cờ `NON_PIT` dữ liệu vĩ mô sửa đổi, Purged K-Fold/CPCV, TCA 1 vòng, PSR/DSR và 20-seed Martingale Null Suite.
- **Waves 3 – 9 (`158 bài pytest` tổng cộng):** Đồng bộ nhân quả 5 khung MTF, 5 bề mặt đa tạp 3D, chia tách lịch cứng OOS `<= 2024-12-31`, `Epoch-3 Cryptographic Guardian`, phanh dừng nghiên cứu 50 lệnh và `Wave9ShadowPaperRunner`.
- **Kiểm toán Toán học (`test_order_flow_math.mjs`):** **`88/88` bất biến toán học ĐẠT 100%** (Volume/Delta, Steidlmayer 70% VA, 300% Imbalance, FRVP, TPO, Options GEX, L3 FIFO Queue, Avellaneda-Stoikov & Almgren-Chriss).

---

## 4. TÀI LIỆU KHOA HỌC THAM CHIẾU

1. **Kyle, A. S. (1985).** *Continuous auctions and insider trading.* Econometrica, 53(6), 1315–1335.
2. **Steidlmayer, J. P., & Koy, K. (1986).** *Markets and Market Logic.* Porcupine Press, Chicago.
3. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quantitative Finance, 8(3), 217–224.
4. **Almgren, R., & Chriss, N. (2001).** *Optimal execution of portfolio transactions.* Journal of Risk, 3, 5–40.
5. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and bipower variation with stochastic volatility and jumps.* Journal of Financial Econometrics, 2(1), 1–37.
6. **López de Prado, M. (2018).** *Advances in Financial Machine Learning.* Wiley.
7. **Black, F., & Scholes, M. (1973).** *The pricing of options and corporate liabilities.* Journal of Political Economy, 81(3), 637–654.
