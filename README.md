# Đọc Bill Nhật

Đọc chữ trên bill / hóa đơn tiếng Nhật bằng OCR, chạy ngay trên trình duyệt — không cần cài đặt, không cần máy chủ.

Mở app tại: https://khoahuynhanh.github.io/bill-ocr-jp/ (bật GitHub Pages cho repo này để có link)

## Cách dùng

1. Mở app, thêm ảnh bill hoặc file PDF (bấm chọn, kéo thả, hoặc dán Ctrl+V). Thêm được nhiều ảnh cùng lúc; file PDF tự tách thành từng trang, mỗi trang là 1 bill.
2. Chọn cách đọc:
   - **Miễn phí — Tesseract**: chạy ngay trên máy bạn, không cần key. Đọc chữ in khá tốt; bill mờ, chữ viết tay hoặc bảng phức tạp thì kém chính xác hơn.
   - **Gemini — chính xác hơn**: dùng key Google AI Studio của bạn (giống key đã dùng trong app PPTist). Đọc bảng, chữ dọc và chữ viết tay tốt hơn hẳn. Key chỉ lưu trong trình duyệt của bạn. Gemini luôn tự nhận diện: đọc HẾT mọi chữ trên trang (cả trong bảng và ngoài bảng) và tự tìm mọi bảng, không cần chọn loại giấy tờ.
3. Bấm **Đọc tất cả bill**. Mỗi bill cho ra toàn bộ chữ đã đọc (chữ ngoài bảng + từng bảng) + nút sao chép và tải file .txt / Word / Excel.

## Đọc biểu mẫu thuế Nhật ra file Excel

App không còn ô chọn loại giấy tờ — Gemini mặc định tự nhận diện mọi bảng trên trang, kể cả bảng E 減価償却費の計算 và bảng F 果樹・牛馬等の育成費用の計算 của tờ khai FA3150 (đã kiểm thật bằng ảnh FA3150 p3: tìm đủ 5 bảng, giữ lại 3 bảng có dữ liệu, 166 ô khớp 92,2% với Excel chuẩn). Định dạng Excel riêng cho biểu mẫu (sheet **明細結果** 1 ô = 1 hàng: ファイル | 読取対象 | Index | 項目 | AIOCR | 正解データ | %... + sheet **合計**) vẫn giữ trong code cho bước so sánh với Excel chuẩn làm sau, và nút **Tải file Excel** của các bill cũ trong lịch sử vẫn xuất được định dạng này.

## Tự nhận diện bảng (bất kỳ biểu mẫu nào)

Gemini là chế độ đọc mặc định: tự tìm TẤT CẢ bảng trên trang — không cần mẫu cố định — hiện từng bảng trong kết quả, nút **Tải file Excel** tải về file `.xlsx` với mỗi bảng là 1 sheet (tên sheet = tiêu đề bảng). Bảng trống (không có dòng dữ liệu) được bỏ qua. Đã kiểm thật bằng ảnh FA3150 p3: tìm đủ 5 bảng, giữ lại 3 bảng có dữ liệu (E 12 dòng, F 4 dòng, G 2 dòng), các giá trị chính đều đúng (作業場, 7,200,000, 331,200, トラクターB, 667,333, さくら, 27,708, G: 小作料 500,000 / 賃借料 250,000).

**Đọc hết mọi chữ, kể cả ngoài bảng (04/12):** chế độ tự nhận diện giờ đọc HẾT chữ trên trang — chữ ngoài bảng (tiêu đề, số hiệu, ngày tháng, ô thông tin đầu/cuối trang, ghi chú) gom vào mục "Chữ ngoài bảng" hiện trong kết quả + sheet riêng trong file Excel. Kiểm thật bằng ảnh 出納帳 (xoay ngang): đọc được 21 dòng chữ ngoài bảng (gồm cả phần đầu trang 整理番号, 団体コード, 事業者コード, 236512, 出本農園...) + bảng chính 15 dòng. Ảnh chụp bị xoay/ngang thì bấm nút ↻ trên ảnh thu nhỏ để xoay 90° cho thẳng trước khi đọc (xoay xong đọc chính xác hơn).

**Lưu ý:** trang từng thiếu thẻ nạp thư viện SheetJS nên mọi tính năng Excel (tải file Excel lên để so sánh, nút Tải file Excel) đều lỗi im lặng — đã thêm lại thẻ này (04/12), cả 2 tính năng Excel đều chạy lại được.

## Xuất Excel

Mỗi kết quả có nút **Tải file Excel**: file .xlsx xếp đúng hàng đúng cột như bảng mẫu — hàng Ngày, hàng Tổng tiền, rồi mỗi món 1 hàng dạng "tên món — giá" (cột đầu là nhãn Ngày/Tổng tiền/Món, cột sau là giá trị). Chế độ Gemini dùng thẳng thông tin đã tách; chế độ Tesseract thì app tự tách Ngày/Tổng tiền/Món từ chữ đọc được (bỏ các dòng tiền phụ như 項目總計, 加一服務費, 現金, 找回). Trước khi tải, bảng này hiện ngay trong kết quả để bạn xem trước.

## Lịch sử

Các bill đã đọc xong tự lưu vào mục **Lịch sử đã đọc** (tối đa 20 bill gần nhất, lưu trong trình duyệt của bạn). Bấm **Xem** để mở lại chữ đã đọc mà không cần đọc lại, bấm **Xóa** để xóa từng bill, hoặc xóa hết lịch sử.

## Xóa trang để làm mới

Nút **Xóa trang** ở đầu trang: xóa hết ảnh, kết quả và file Excel đang hiển thị để đọc nội dung khác. Lịch sử đã đọc và key Gemini vẫn giữ nguyên (lịch sử có nút xóa riêng). Đang đọc bill thì chưa xóa được — chờ đọc xong rồi bấm.

## So sánh với Excel

Mục **So sánh với Excel** có 3 tab, cách hiển thị kết quả giống nhau (hàng khớp tô xanh, hàng khác nhau tô đỏ, kèm % khớp):

- **So sánh với bản dịch của app** (tab cũ): so cột **AIOCR** trong file Excel gốc với bản dịch của app — tức cột **正解データ** sau khi đã điền kết quả OCR (tab Điền kết quả). Chỉ so các hàng của bill đang chọn trong ô thả xuống (theo cột ファイル); nếu tên file không khớp thì so hết các hàng.
- **So sánh cột trong Excel** (tab mới): chỉ cần tải 1 file Excel chuẩn lên rồi bấm **So sánh** — app lấy nội dung có sẵn ở cột **AIOCR** và cột **正解データ** trong sheet chi tiết (tab 3, vd ファイルよりの明細結果 / ファイルよりの結果) so với nhau từng hàng, không cần chọn bill, không liên quan đến bản đã điền. Hai tab này khác nhau ở cột 正解データ: tab cũ dùng cột 正解データ đã điền bản dịch của app, tab mới dùng cột 正解データ gốc có sẵn trong file.
- **So sánh 2 Excel** (tab mới): so cột **AIOCR của file Excel gốc** (file đã tải ở trên) với cột **正解データ của file Excel thứ 2** — bấm **Chọn file Excel thứ 2** để tải thêm 1 file rồi bấm **So sánh**. Hai file được ghép từng hàng theo đúng thứ tự dòng trong sheet chi tiết của mỗi file; nếu 2 file lệch số hàng thì app so tới hàng dài hơn (bên thiếu hiện ∅) và ghi chú rõ số hàng mỗi file; nếu hàng tiêu đề ở vị trí khác nhau thì số dòng hiện theo file gốc. Cột đích tìm theo tên (AIOCR / 正解データ), không quan tâm chữ cái.

Mỗi hàng kết quả hiện **số dòng trong Excel** (nhãn "Dòng N") để tra cứu đúng dòng trong file; hàng nào lệch thì **ký tự khác nhau được bôi vàng** ở cả 2 cột (so từng ký tự), khoảng trắng lệch hiện thành ␣, bên trống hiện ∅ — kể cả khi 2 ô nhìn giống nhau vẫn thấy được chỗ lệch. Khi so sánh, app chuẩn hóa trước khi kết luận: dấu chấm giữa · (thường) được coi như ・ (tiếng Nhật), ký tự vô hình (zero-width space, BOM) được bỏ qua — nên 2 ô chỉ khác nhau ở những ký tự đó vẫn tính là khớp.

App tìm 2 cột theo tên nên file nào cũng đúng vị trí — file FA3150 thì 2 cột này ở G/H, file 出納帳 thì ở D/E; tên cột hiện trên đầu mỗi cột kết quả. So sánh có chuẩn hóa trước: bỏ khoảng trắng thừa, "331, 200" = "331,200", "-" tính là ô trống.

Đã kiểm thật (04/12): file giả lập đúng mẫu FA3150 (7 hàng: khớp 5 — '331, 200' vs '331,200' tính là khớp, '-' vs ô trống tính là khớp; lệch 2 — 'R 5.' vs 'R5.1', '7' vs trống) và file giả lập đúng mẫu 出納帳 (6 hàng: khớp 4, lệch 2 — 山本農園 vs 出本農園, 1 vs 2). Tab mới kiểm riêng: cùng 1 file, tab cũ sau khi điền 'R 5.' vào cột 正解データ thì khớp 5/7, tab mới so với cột 正解データ gốc thì khớp 4/7 — lệch đúng ở hàng 取得年月; bản gốc không bị ảnh hưởng khi điền vào bản chính.

## Điền kết quả OCR vào file Excel (cột 正解データ)

Tab **Điền kết quả OCR vào cột 正解データ** trong cùng mục So sánh: nút **Điền kết quả OCR vào cột 正解データ** ghi kết quả OCR của app vào file Excel đã tải lên: app mở sheet **ファイルよりの結果** (tìm đúng tên sheet, nếu không có thì tìm sheet nào có đủ 3 cột 項目 / AIOCR / 正解データ), đọc danh sách trường ở cột 項目, rồi dán giá trị OCR vào cột **正解データ** đúng hàng với cột **AIOCR** — cột AIOCR lúc nào cũng đã có sẵn kết quả nên chỉ điền những hàng có tên trường + đã có giá trị ở cột AIOCR. **Cột đích tìm theo tên 正解データ, không quan tâm nó nằm ở chữ cái nào.** File tải về giữ nguyên định dạng gốc (màu tiêu đề, độ rộng cột, bộ lọc, công thức...) — app vá trực tiếp file gốc, chỉ thay giá trị các ô ở cột 正解データ, không ghi lại toàn bộ file; các sheet khác giữ nguyên. Gemini đọc giá trị theo đúng tên trường (trường là tên cột trong bảng thì lấy hàng dữ liệu đầu tiên; 年月日 viết dạng MM/DD, vd 08/01); Tesseract thì dò theo dòng chữ đã đọc. File tải về tên `<tên gốc>_da-dien-ocr.xlsx`. Trường nào không đọc được thì để trống và báo rõ trong dòng trạng thái.

Đã kiểm thật (04/12): logic điền cột 正解データ test bằng file Excel giả lập đúng mẫu ảnh user gửi — tìm đúng sheet, đúng 3 cột, điền đúng 9 hàng, cột AIOCR không đổi, đọc/ghi lại khớp 100%. Đọc giá trị theo tên trường bằng Gemini trên ảnh 出納帳 (xoay ngang, chưa xoay thẳng): đúng các trường ở đầu trang (事業者コード 236512, 様式ID SOR0001, ページ数 5, 年月日 08/01); 事業者名 đọc lúc đúng 山本農園 lúc lệch thành 出本農園 do ảnh xoay — bấm ↻ xoay thẳng ảnh trước khi đọc thì chính xác hơn; 3 trường (団体名, 採取日, 補助科目) hệ thống chuẩn lấy giá trị từ hàng đầu của bảng theo cách riêng của họ nên app để trống và báo để bạn kiểm tay; riêng 消費税 app đọc là 2 (hàng đầu của cột 消費税率) trong khi cột AIOCR ghi 1 — lệch này để bước so sánh đối chiếu.

## Xuất Word

Mỗi kết quả (kể cả bill cũ mở lại từ lịch sử) có nút **Tải file Word**: file `.docx` bố trí y như giấy tờ gốc — chữ ngoài bảng thành từng đoạn văn, mỗi bảng thành 1 bảng Word đúng hàng/cột (tiêu đề đậm, nền xám nhạt, có viền); bảng nhiều hơn 10 cột thì trang xoay ngang cho đủ chỗ. Thư viện Word chỉ tải về khi bấm nút lần đầu.

## Công nghệ

- Trang web tĩnh duy nhất (`index.html`), không có backend.
- [Tesseract.js](https://github.com/naptha/tesseract.js) v5 (WebAssembly) với dữ liệu tiếng Nhật `jpn` + `jpn_vert`.
- Gemini API (`gemini-3.5-flash-lite`) cho chế độ chính xác cao.

## Lưu ý

- Ảnh quá lớn sẽ tự thu nhỏ (cạnh dài tối đa 2000px) trước khi đọc cho nhanh.
- Tesseract chạy local nên ảnh không rời khỏi máy bạn; chế độ Gemini thì ảnh được gửi lên Google để đọc.
