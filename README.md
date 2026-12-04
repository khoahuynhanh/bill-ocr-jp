# Đọc Bill Nhật

Đọc chữ trên bill / hóa đơn tiếng Nhật bằng OCR, chạy ngay trên trình duyệt — không cần cài đặt, không cần máy chủ.

Mở app tại: https://khoahuynhanh.github.io/bill-ocr-jp/ (bật GitHub Pages cho repo này để có link)

## Cách dùng

1. Mở app, thêm ảnh bill hoặc file PDF (bấm chọn, kéo thả, hoặc dán Ctrl+V). Thêm được nhiều ảnh cùng lúc; file PDF tự tách thành từng trang, mỗi trang là 1 bill.
2. Chọn cách đọc:
   - **Miễn phí — Tesseract**: chạy ngay trên máy bạn, không cần key. Đọc chữ in khá tốt; bill mờ, chữ viết tay hoặc bảng phức tạp thì kém chính xác hơn.
   - **Gemini — chính xác hơn**: dùng key Google AI Studio của bạn (giống key đã dùng trong app PPTist). Đọc bảng, chữ dọc và chữ viết tay tốt hơn hẳn. Key chỉ lưu trong trình duyệt của bạn.
3. Bấm **Đọc tất cả bill**. Mỗi bill cho ra toàn bộ chữ đã đọc + nút sao chép và tải file .txt. Chế độ Gemini còn cho bảng thông tin (tên cửa hàng, ngày, tổng tiền, món).

## Đọc biểu mẫu thuế Nhật ra file Excel

Ở bước 2 chọn **Loại giấy tờ: Biểu mẫu thuế Nhật (bảng E + F)** (tự chuyển sang Gemini, cần key). App đọc bảng E 減価償却費の計算 (8 hàng × 19 trường) và bảng F 果樹・牛馬等の育成費用の計算 (2 hàng × 12 trường) ra JSON có cấu trúc, hiện từng bảng trong kết quả, nút **Tải file Excel** tải về file `.xlsx` đúng định dạng file mẫu: sheet **明細結果** (1 ô = 1 hàng: ファイル | 読取対象 | Index | 項目 | AIOCR | 正解データ | %...) + sheet **合計** (hàng 計 của bảng E/F). Đã kiểm thật bằng ảnh FA3150 p3: 166 ô, khớp 92,2% với Excel chuẩn, ghi/đọc lại bằng SheetJS khớp 100%.

**Lưu ý:** trang từng thiếu thẻ nạp thư viện SheetJS nên mọi tính năng Excel (tải file Excel lên để so sánh, nút Tải file Excel) đều lỗi im lặng — đã thêm lại thẻ này (04/12), cả 2 tính năng Excel đều chạy lại được.

## Tự nhận diện bảng (bất kỳ biểu mẫu nào)

Ở bước 2 chọn **Loại giấy tờ: Tự nhận diện bảng** (tự chuyển sang Gemini, cần key). Gemini tự tìm TẤT CẢ bảng trên trang — không cần mẫu cố định — hiện từng bảng trong kết quả, nút **Tải file Excel** tải về file `.xlsx` với mỗi bảng là 1 sheet (tên sheet = tiêu đề bảng). Bảng trống (không có dòng dữ liệu) được bỏ qua. Đã kiểm thật bằng ảnh FA3150 p3: tìm đủ 5 bảng, giữ lại 3 bảng có dữ liệu (E 12 dòng, F 4 dòng, G 2 dòng), các giá trị chính đều đúng (作業場, 7,200,000, 331,200, トラクターB, 667,333, さくら, 27,708, G: 小作料 500,000 / 賃借料 250,000).

**Đọc hết mọi chữ, kể cả ngoài bảng (04/12):** chế độ tự nhận diện giờ đọc HẾT chữ trên trang — chữ ngoài bảng (tiêu đề, số hiệu, ngày tháng, ô thông tin đầu/cuối trang, ghi chú) gom vào mục "Chữ ngoài bảng" hiện trong kết quả + sheet riêng trong file Excel. Kiểm thật bằng ảnh 出納帳 (xoay ngang): đọc được 21 dòng chữ ngoài bảng (gồm cả phần đầu trang 整理番号, 団体コード, 事業者コード, 236512, 出本農園...) + bảng chính 15 dòng. Ảnh chụp bị xoay/ngang thì bấm nút ↻ trên ảnh thu nhỏ để xoay 90° cho thẳng trước khi đọc (xoay xong đọc chính xác hơn).

## Xuất Excel

Mỗi kết quả có nút **Tải file Excel**: file .xlsx xếp đúng hàng đúng cột như bảng mẫu — hàng Ngày, hàng Tổng tiền, rồi mỗi món 1 hàng dạng "tên món — giá" (cột đầu là nhãn Ngày/Tổng tiền/Món, cột sau là giá trị). Chế độ Gemini dùng thẳng thông tin đã tách; chế độ Tesseract thì app tự tách Ngày/Tổng tiền/Món từ chữ đọc được (bỏ các dòng tiền phụ như 項目總計, 加一服務費, 現金, 找回). Trước khi tải, bảng này hiện ngay trong kết quả để bạn xem trước.

## Lịch sử

Các bill đã đọc xong tự lưu vào mục **Lịch sử đã đọc** (tối đa 20 bill gần nhất, lưu trong trình duyệt của bạn). Bấm **Xem** để mở lại chữ đã đọc mà không cần đọc lại, bấm **Xóa** để xóa từng bill, hoặc xóa hết lịch sử.

## So sánh với Excel

Mục **So sánh với Excel** dùng để kiểm tra độ chính xác của OCR: tải file Excel đã có text chuẩn của bill lên (mỗi dòng trên bill là 1 dòng trong Excel), chọn bill vừa đọc, bấm **So sánh**. Hai kết quả hiện song song 2 cột: dòng nào khớp tô xanh, dòng nào khác nhau tô đỏ, kèm % giống nhau và số dòng khớp/khác.

## Công nghệ

- Trang web tĩnh duy nhất (`index.html`), không có backend.
- [Tesseract.js](https://github.com/naptha/tesseract.js) v5 (WebAssembly) với dữ liệu tiếng Nhật `jpn` + `jpn_vert`.
- Gemini API (`gemini-3.5-flash-lite`) cho chế độ chính xác cao.

## Lưu ý

- Ảnh quá lớn sẽ tự thu nhỏ (cạnh dài tối đa 2000px) trước khi đọc cho nhanh.
- Tesseract chạy local nên ảnh không rời khỏi máy bạn; chế độ Gemini thì ảnh được gửi lên Google để đọc.
