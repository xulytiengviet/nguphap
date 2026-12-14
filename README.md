# Ngữ pháp & ma trận tiếng Việt — VLM 1.1

Một trang tham chiếu kỹ thuật lâu dài cho xử lý chữ Quốc ngữ, ngữ âm, âm tiết, từ vựng, NLP và AI trong hệ sinh thái CVNSS4.0.

- [Trang HTML nguồn](index.html)
- Địa chỉ dự kiến sau khi bật GitHub Pages: https://xulytiengviet.github.io/nguphap/
- Phiên bản nội dung: 1.1 — 14/12/2026.

## Nội dung

Phần A gồm 6 chương theo giáo trình Bùi Minh Toán (chủ biên), Nguyễn Thị Lương (2008), NXB Đại học Sư phạm; có dẫn số trang in, bảng đối chiếu từ loại/UPOS, ma trận dán nhãn ba bình diện và 15 mục checklist ngữ pháp bổ sung. Phần B giữ 13 chương kỹ thuật: tổng kiểm kê; Unicode và dấu; âm vị; thanh điệu; vần và âm tiết; từ vựng; NLP; văn bản và corpus; đối chiếu Quan thoại; ma trận ứng dụng/KPI; CVNSS4.0 và Base27; checklist; nguồn tham khảo.

Trang có 49 dòng kiểm kê, bảng 72 dạng nguyên âm, công cụ kiểm tra Unicode, mô phỏng sinh ứng viên âm tiết, tính dung lượng ID trit/bit và embedding, 48 mục checklist kỹ thuật và 15 mục checklist ngữ pháp lưu cục bộ, tải CSV và checklist. Các số liệu công bố, mốc tham chiếu và mục tiêu dự án được phân biệt rõ.

## Sử dụng

Mở `index.html` bằng trình duyệt hiện đại. Không cần npm, backend, API key hoặc build. Nội dung chính là HTML tĩnh; các công cụ tương tác dùng JavaScript thuần. Noto Sans và Noto Serif được tải từ Google Fonts nếu có mạng, với font hệ thống dự phòng. Trang không gửi dữ liệu nhập vào máy chủ ứng dụng; khi tải font, trình duyệt kết nối Google Fonts.

## Xuất bản GitHub Pages

Trong repository, chọn **Settings → Pages → Build and deployment → Deploy from a branch**, chọn **main / (root)** rồi **Save**. Khi GitHub báo triển khai thành công, truy cập địa chỉ dự kiến trên. Không cần cấu hình Jekyll hoặc workflow riêng.

## Nguồn và phạm vi

- Nguồn ngữ pháp chính: *Giáo trình Ngữ pháp tiếng Việt* (2008), Bùi Minh Toán (chủ biên), Nguyễn Thị Lương, NXB Đại học Sư phạm. Bản người dùng cung cấp có 243 trang PDF, trang in thường bằng trang PDF trừ 1; lưu chiểu tháng 8/2008.
- Chương I–VI lần lượt: tr. 9–21, 22–62, 63–109, 110–171, 172–207, 208–240. Nội dung diễn giải, không tái phát hành PDF.
- Các số liệu ngữ âm, Unicode, âm tiết, lexicon và UD không được gán cho giáo trình. Các schema AI là đề xuất kỹ thuật. Bảng UPOS không ánh xạ 1:1 với từ loại giáo trình.

## Bảo trì

- Nội dung, CSS và JS ở một tệp `index.html`. Giữ UTF-8 và `lang="vi"`.
- Giữ ID mục lục ổn định; khi thêm chương, cập nhật liên kết điều hướng.
- Mỗi số liệu cần nêu đơn vị, nguồn, phiên bản và phương pháp đếm. Không thay số liệu công bố bằng mục tiêu xây dựng.
- Khi cập nhật bảng kiểm kê, kiểm tra CSV xuất ra; khi thay đổi checklist, duy trì ID ổn định hoặc đổi phiên bản khóa lưu trữ.
- Kiểm tra trên Chrome desktop/mobile, bàn phím, chế độ tối, in và khi mất mạng; thử chuỗi tiếng Việt NFC/NFD, dấu câu, dữ liệu không dấu và số đầu vào ngoài phạm vi.
- Chỉ gọi dữ liệu là Gold khi đã audit nguồn, giấy phép, loại trùng, kiểm định và checksum. Không tái phân phối từ điển có bản quyền nếu chưa có quyền.

VLM là kiến trúc tham chiếu đề xuất, không phải tiêu chuẩn quốc gia. Công cụ sinh âm tiết chỉ kiểm tra một phần quy tắc, không phải bộ xác thực production. Trang không chứa kho đầy đủ 8K/19K/101K hay corpus 20M.

Dự án CVNSS4.0 · Long Ngo · [Chữ Việt Nhanh](https://chuvietnhanh.sourceforge.net/).
