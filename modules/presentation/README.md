# Công cụ tư vấn website F&B

Website tĩnh HTML, CSS, JavaScript thuần. Không cần build, package manager, backend hay secret để triển khai.

## Các tệp của bản trình bày

| Tệp | Vai trò |
|---|---|
| `index.html` | Điểm vào độc lập của module, chuyển tới bản trình bày báo giá |
| `fnb_quote_presentation-3.html` | Giao diện trình bày báo giá và lựa chọn Theme 3 theo 7 phần |
| `fnb_quote_presentation-3.css` | Giao diện và kiểu in |
| `fnb_quote_presentation-themes.css` | Bộ chọn theme và giao diện bổ sung cho các theme hiện có |
| `fnb_quote_presentation-showcase.css` | Kiểu trình bày riêng, responsive và in cho Theme 3 |
| `fnb_quote_presentation-3.js` | Điều hướng, hiển thị theme, chỉnh sửa, lưu và xuất JSON |
| `fnb_quote_presentation-3.json` | Dữ liệu báo giá mặc định |
| `fnb_quote_presentation-hosting.css` | Giao diện bảng Hosting và trình quản lý dữ liệu |
| `fnb_quote_presentation-hosting.js` | Hiển thị, chỉnh sửa, lưu và nhập/xuất dữ liệu Hosting |
| `data/hosting-data.json` | Dữ liệu mặc định của các gói Hosting và quyền lợi chăm sóc |

Các tài nguyên được tham chiếu bằng đường dẫn tương đối để hoạt động tại cả domain gốc lẫn URL GitHub Pages dạng `/ten-repository/`.

Mở **Chỉnh sửa nội dung báo giá** để chọn **Default**, **Verdelo Inspired** hoặc **Theme 3 · Báo giá**. Lựa chọn giao diện được lưu riêng trong `localStorage` bằng key `fnbQuotePresentationThemeV1`; lựa chọn theme không thay đổi nội dung báo giá, key `webQuoteDataV2` hoặc cấu trúc JSON hiện có. Theme 1 và 2 giữ nguyên đường hiển thị; Theme 3 sắp xếp lại cùng các thành phần và dữ liệu báo giá trong một bố cục editorial cuộn theo phần.

Theme 3 dùng trực tiếp dữ liệu hiện có: thương hiệu/khách hàng, tiêu đề và mô tả, phạm vi dịch vụ, chi phí, gói thiết kế, website có sẵn, minh họa tính năng, tiến độ, điều khoản thanh toán, ghi chú và bảng Hosting/chăm sóc. Các khối được chuyển vào bố cục Theme 3 thay vì sao chép hoặc tạo schema báo giá thứ hai. Ảnh và liên kết demo chỉ dùng khi đã có trong trường dữ liệu tương ứng. Có điều hướng theo phần, tiến độ, phím mũi tên, chế độ toàn màn hình và in/lưu PDF.

Theme 3 dùng bố cục cuộn theo phần để giữ nội dung đọc được ở màn hình thấp, tablet và mobile; bản in chia nội dung thành từng trang. Các chuyển động tuân theo `prefers-reduced-motion`. Không có video mặc định hoặc nội dung media mới; các minh họa và demo website tiếp tục dùng nội dung sẵn có của báo giá.

Mỗi nhóm trong `scope` được hiển thị thành một thẻ; các đầu việc liên quan nằm trong nhóm tương ứng. Dữ liệu `scope` dạng danh sách hạng mục cũ được chuyển đổi khi đọc dữ liệu đã lưu trong trình duyệt.

## Chạy thử trên máy

Trong thư mục dự án, chạy:

```sh
python3 -m http.server 8000
```

Mở `http://localhost:8000/` hoặc `http://localhost:8000/fnb_quote_presentation-3.html`. Cần dùng web server vì trình duyệt không cho trang `file://` đọc dữ liệu JSON bằng `fetch`.

## Triển khai GitHub Pages

1. Đẩy các tệp trong repository lên nhánh `main`.
2. Trên GitHub, mở **Settings → Pages**.
3. Trong **Build and deployment**, chọn **Deploy from a branch**, chọn nhánh `main` và thư mục `/(root)`, rồi bấm **Save**.
4. Sau khi GitHub Pages hoàn tất deploy, mở `https://<username>.github.io/<ten-repository>/modules/presentation/`. Trang `index.html` trong thư mục module sẽ chuyển tới bản trình bày. Có thể mở trực tiếp `https://<username>.github.io/<ten-repository>/modules/presentation/fnb_quote_presentation-3.html`.

## Chỉnh sửa và cập nhật JSON

1. Mở bánh răng trên trang, chọn nhóm nội dung và chỉnh sửa. Nhóm **Web gói** cho phép cấu hình mẫu website, ảnh/liên kết xem trước, mô tả, hosting và giá; chọn gói thiết kế đối chiếu khi nhập giá. Tab Web gói mặc định được ẩn và chỉ hiện khi bật **Hiển thị tab Web gói**.
2. Bấm **Lưu chỉnh sửa** để áp dụng lên giao diện và lưu trong `localStorage` của trình duyệt hiện tại.
3. Bấm **Xuất JSON** để tải toàn bộ dữ liệu thành `fnb_quote_presentation-3.json`.
4. Tự upload file JSON vừa tải lên repository (ghi đè file cũ), rồi commit/push để website trên Pages nhận dữ liệu mới.

Không có upload tự động tới GitHub. Thay đổi chỉ được lưu trong trình duyệt cho tới khi JSON được xuất và cập nhật thủ công trong repository. Không đưa dữ liệu nhạy cảm vào repository công khai.

Màn hình giá có minh họa nội bộ cho Website cơ bản, Responsive và SSL; không tải website bên ngoài. JSON cũ không có cấu hình mới vẫn được mở với Web gói tắt, danh sách Web gói rỗng và các minh họa bật. Chỉ nhập giá, thông tin hosting, ảnh và liên kết mẫu đã được xác nhận; giá Web gói để trống sẽ hiển thị là chưa cấu hình. Giá đã nhập phải thấp hơn gói thiết kế được chọn làm đối chiếu.

## Bảng Hosting và chăm sóc website

Trong màn hình **02 / Chi phí**, chọn **Hosting** hoặc **Chăm sóc website** để xem dữ liệu theo gói. Gói đang chọn được giữ khi chuyển giữa hai mục; các gói không có dữ liệu chăm sóc sẽ hiển thị rõ trạng thái chưa cấu hình thay vì mượn quyền lợi của gói khác.

Trong màn hình **Quy trình**, đợt thanh toán thứ hai kết hợp danh mục gói từ `../income/config.json` và `./data/hosting-data.json`, gộp các gói trùng dung lượng rồi sắp tăng dần từ 3GB. Thẻ chỉ hiển thị các gói 3GB, 5GB và 10GB để minh họa chi phí, gồm tên/dung lượng và giá 1 năm đã gồm VAT 8%; danh sách giá đầy đủ trên màn hình Hosting không bị thay đổi. Giá gốc đã gồm VAT trong `hosting-data.json` được giữ nguyên, còn giá trong cấu hình Sales Desk được nhân 1,08. Toàn bộ dữ liệu gói vẫn được giữ nguyên.

Nút **Chỉnh sửa bảng giá** mở trình quản lý riêng. Có thể sửa nhóm, giá, thông số, quyền lợi/định mức; thêm, nhân bản hoặc xóa gói; chỉnh sửa, sắp xếp và gán quyền lợi. **Lưu thay đổi** lưu trong `localStorage` bằng key `fnbPresentationHostingDataV1`, độc lập với dữ liệu báo giá cũ `webQuoteDataV2`. **Hủy** bỏ bản nháp chưa lưu. Có thể xuất/nhập riêng `hosting-data.json` hoặc khôi phục dữ liệu mặc định. Việc lưu trình duyệt không tự cập nhật repository; để thay đổi thành dữ liệu mặc định cho mọi người, hãy xuất file rồi thay `data/hosting-data.json` trong repository.
