# BĐS – xây dựng – dự án

Trang học cụm BĐS – xây dựng – dự án (cum_id BDS, 7 môn): Đất đai bds-01, Nhà ở bds-02, Kinh doanh bất động sản bds-03, Xây dựng bds-04, Phát triển đô thị (quy hoạch) bds-05, Môi trường bds-06, Giao dịch dân sự về BĐS bds-07. Khuôn chép từ trang Tố tụng – hình sự (repo to-tung-hinh-su), 29/12/2026.

- Bộ não dữ liệu: Google Sheet mã HT-022 (link, ID lấy ở DANH_MUC_NAO; tab MUC, NOI_DUNG, CSPL, SUY_LUAN, HUONG_DAN).
- Cụm này có mốc 01/7/2027: Luật Đất đai 31/2024/QH15, Luật Nhà ở 27/2023/QH15, Luật Kinh doanh BĐS 29/2023/QH15 thay bằng 47/2026/QH16, 56/2026/QH16, 48/2026/QH16; giá đất theo luật cũ đến hết 31/12/2027. Luật Xây dựng 135/2025/QH15 áp dụng từ 01/7/2026.
- Kho văn bản là Aqua (DA-001); cột ma_aqua tab CSPL trỏ theo số hiệu. Không chép bảng quy trình dự án của Aqua vào đây.

## Quy tắc
- Sửa nội dung ở Sheet, không sửa cứng trong `index.html`.
- Trang đọc Sheet qua bộ đọc chung (LT-09): `/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js`. Trang chỉ khai `SHEET_ID`, `CUM='BDS'`, `TABS`; không chép lại hàm đọc vào trang.
- Sheet phải để "Bất kỳ ai có đường liên kết – Người xem" thì trang mới đọc trực tiếp; không đọc được thì trang hiện bản lưu nhúng trong `<script id="snap">` (khóa ngay, muc, nd, cs, sl; dòng đầu là tiêu đề).
- Liên kết sâu: `#mã nhóm`, `#mã mục`, `#ND-…`, `#CS-…`, `#SL-…`. Kiểm liên kết gãy: mở trang với `?kiem=1`.
- Cột `lien_quan` nhận mã nhóm có trên trang này, hoặc mã cụm khác có tiền tố (DS:mã, TT:mã, DNTM:mã, KN:mã).
- Mỗi căn cứ gắn nhãn "quy định rõ" / "quan điểm hoặc thực tiễn áp dụng" / "chưa xác minh". Đợt đầu chỉ đọc được một phần mỗi luật (HUONG_DAN dòng "Phần chưa đọc được"); điều ngoài phần đó ghi chưa xác minh.
- Sửa CSS phải kiểm tra lại toàn trang ở cỡ hẹp (360), thường, rộng (1440, 2560 px).

## Lỗi đã gặp
- 2026-12-29: trang văn bản chỉ đọc được khoảng 120.000 ký tự mỗi tệp; Luật Đất đai đọc qua 3 phần Công báo, còn hở Điều 57–90 và 138–170.
