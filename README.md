# AnchorRemit v7 — Global USDC Escrow & Stellar Testnet DApp

## Tính năng nổi bật
1. **Cổng Đăng nhập / Đăng ký chuẩn Web App (`Auth Gateway`):**
   - Yêu cầu người dùng đăng nhập hoặc tạo tài khoản mới trước khi truy cập không gian làm việc.
   - Khi đăng ký tài khoản mới, hệ thống tự động tạo cặp khóa **Stellar Testnet** thật và gọi **Friendbot** cấp `10,000 XLM` thử nghiệm.
2. **Tích hợp Stellar SDK, Freighter & Horizon Testnet API:**
   - Kết nối ví **Freighter** hoặc sử dụng ví Testnet tích hợp sẵn.
   - Thiết lập **Trustline USDC Testnet** (`Operation.changeTrust`).
   - Chuyển khoản on-chain thật (`Operation.payment`) giữa các ví Stellar Testnet và tra cứu trực tiếp trên **Stellar Expert Explorer**.
3. **Smart Contract Soroban (`contracts/escrow_penalty/src/lib.rs`):**
   - Ký quỹ USDC, tự động giải ngân khấu trừ phí dịch vụ `2%`, và xử lý tranh chấp với phí khởi tạo khiếu nại `0.5%`.

## Hướng dẫn đưa lên Link Online miễn phí (Render.com / Vercel / GitHub Pages)
- Đẩy thư mục dự án lên GitHub.
- Trên **Render.com**: chọn **New → Static Site**, kết nối repo và đặt **Publish Directory** là `frontend` (hoặc dùng sẵn file `render.yaml` đi kèm).
- Ngay khi deploy xong, bạn sẽ nhận được đường link công khai `https://...onrender.com` để gửi cho mọi người mở và giao dịch trực tiếp trên Stellar Testnet.
