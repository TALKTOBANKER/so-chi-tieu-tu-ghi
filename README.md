# Sổ Chi Tiêu — tự ghi từ thông báo ngân hàng, loa đọc số tiền

App sổ chi tiêu cho người Việt: khi app ngân hàng báo biến động số dư, app tự đọc thông báo, ghi vào sổ và đọc to số tiền bằng loa (loa điện thoại hoặc loa Bluetooth), giống loa báo tiền ở quầy thu ngân.

## Tính năng
- Tự ghi giao dịch từ thông báo ngân hàng (Vietcombank, Techcombank, MB, ACB, VPBank, VIB, BIDV, Agribank, TPBank...), thông báo lạ đưa vào hàng "Duyệt tay" cho người dùng xác nhận, app học dần theo lần sửa.
- Loa đọc to số tiền mỗi khi có biến động, phát qua loa Bluetooth nếu đang kết nối.
- Sổ giao dịch, ngân sách (hạn mức) từng danh mục, ví/tài khoản tiền, tổng kết biểu đồ.
- Trợ lý AI tùy chọn: người dùng tự nhập khóa API OpenRouter/Gemini của mình (lưu trên máy), nhập/xóa/sửa/đánh giá chi tiêu bằng chữ hoặc giọng nói.
- Dữ liệu chỉ lưu trên điện thoại. App không hỏi mật khẩu ngân hàng, không đọc OTP.

## Cấu trúc repo
- `index.html` — toàn bộ giao diện + logic web (một file, tự chứa).
- `prompt-aistudio.txt` — prompt đóng gói Android (WebView + NotificationListenerService + TextToSpeech gốc) cho Aistudio.
- `app-icon-512.png` — biểu tượng app 512×512.

## Trạng thái
Bản test cho chủ app dùng trước. Chưa gắn thu phí; gói tháng 39.000đ + dùng thử 10 ngày qua Google Play Billing sẽ gắn ở bản sau.
