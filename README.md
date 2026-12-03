# Đọc Bill Nhật

Đọc chữ trên bill / hóa đơn tiếng Nhật bằng OCR, chạy ngay trên trình duyệt — không cần cài đặt, không cần máy chủ.

Mở app tại: https://khoahuynhanh.github.io/bill-ocr-jp/ (bật GitHub Pages cho repo này để có link)

## Cách dùng

1. Mở app, thêm ảnh bill (bấm chọn, kéo thả, hoặc dán Ctrl+V). Thêm được nhiều ảnh cùng lúc.
2. Chọn cách đọc:
   - **Miễn phí — Tesseract**: chạy ngay trên máy bạn, không cần key. Đọc chữ in khá tốt; bill mờ, chữ viết tay hoặc bảng phức tạp thì kém chính xác hơn.
   - **Gemini — chính xác hơn**: dùng key Google AI Studio của bạn (giống key đã dùng trong app PPTist). Đọc bảng, chữ dọc và chữ viết tay tốt hơn hẳn. Key chỉ lưu trong trình duyệt của bạn.
3. Bấm **Đọc tất cả bill**. Mỗi bill cho ra toàn bộ chữ đã đọc + nút sao chép và tải file .txt. Chế độ Gemini còn cho bảng thông tin (tên cửa hàng, ngày, tổng tiền, món).

## Công nghệ

- Trang web tĩnh duy nhất (`index.html`), không có backend.
- [Tesseract.js](https://github.com/naptha/tesseract.js) v5 (WebAssembly) với dữ liệu tiếng Nhật `jpn` + `jpn_vert`.
- Gemini API (`gemini-3.5-flash-lite`) cho chế độ chính xác cao.

## Lưu ý

- Ảnh quá lớn sẽ tự thu nhỏ (cạnh dài tối đa 2000px) trước khi đọc cho nhanh.
- Tesseract chạy local nên ảnh không rời khỏi máy bạn; chế độ Gemini thì ảnh được gửi lên Google để đọc.
