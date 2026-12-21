# Hướng dẫn phát triển dự án Xếp lịch (AGENTS.md)

Áp dụng cho toàn bộ repository. Khi tiếp tục dự án trong cuộc trò chuyện mới, đọc file này và mã nguồn mới nhất trước khi thực hiện yêu cầu. Các yêu cầu mới, rõ ràng của người quản lý dự án được ưu tiên nếu thay đổi những quy ước dưới đây.

## 1. Thông tin dự án

- Website Xếp lịch học của Khoa Tiếng Trung Quốc.
- Repository: https://github.com/tomo-no-miko/xeplichk49
- Bản chính thức (main): https://tomo-no-miko.github.io/xeplichk49/
- Bản thử nghiệm (dev): https://tomo-no-miko.github.io/xeplichk49/dev/
- Hosting: GitHub Pages; triển khai tự động bằng GitHub Actions (.github/workflows/pages.yml).
- Không sử dụng Netlify cho các bản triển khai mới.

## 2. Quy trình cập nhật bắt buộc

- Đọc và kiểm tra mã nguồn mới nhất trên GitHub trước khi chỉnh sửa, đặc biệt là nhánh dev.
- Sử dụng repository hiện tại, không tạo repository mới.
- Mọi chỉnh sửa mặc định thực hiện trên nhánh dev để kiểm thử.
- Không cập nhật main khi chưa có yêu cầu deploy chính thức.
- Sau khi chỉnh sửa, commit lên dev, kiểm tra GitHub Actions và xác nhận trang dev hoạt động. Nếu không kiểm tra được, thông báo rõ.
- Khi người dùng yêu cầu deploy chính thức, hợp nhất các thay đổi từ dev vào main, kiểm tra trạng thái GitHub Actions và website chính thức.
- Luôn sử dụng đường dẫn /dev/ cho bản thử nghiệm, không tạo thêm đường dẫn /preview/.
- Không thay đổi cấu hình triển khai, tên nhánh hoặc tên miền ngoài phạm vi yêu cầu.
- Lưu ý: workflow hiện tại có thể tái xuất bản cả hai đường dẫn khi push dev, nhưng nội dung bản chính thức phải luôn lấy từ main.

## 3. Nguyên tắc chỉnh sửa

- Chỉ thay đổi những nội dung được yêu cầu; giữ nguyên các chức năng, giao diện, thuật toán và thông số khác.
- Bảo đảm tương thích máy tính và điện thoại.
- Giữ thống nhất thuật toán hiển thị thông tin học phần giữa Xếp lịch và Toàn bộ lịch.
- Ưu tiên giữ cỡ chữ mặc định, tận dụng chiều cao, giữ quy tắc tách dòng và thu nhỏ chữ hiện có (không tiếp tục giảm cỡ chữ hoặc chiều rộng một cách lặp lại).
- Giữ chiều rộng ô lớp ở Toàn bộ lịch theo phiên bản đã điều chỉnh xuống 2/3 chiều rộng cũ.
- Trên điện thoại, khi chọn số phương án/trang hoặc chuyển trang, cuộn về dòng số phương án phù hợp; nút Lên đầu trang căn giữa. Giữ nguyên hành vi trên máy tính.

## 4. Quản lý dữ liệu học kỳ

- Mã nguồn giao diện và dữ liệu học kỳ được tách riêng.
- data/semesters.json quản lý học kỳ hiện tại thông qua currentSemester.
- Dữ liệu từng học kỳ nằm trong file JSON riêng thuộc thư mục data/. Đọc cấu trúc dữ liệu hiện có và data/README.md trước khi cập nhật.
- Website chỉ hiển thị học kỳ hiện tại, không có bộ chọn học kỳ.
- Khi người dùng cung cấp file Excel lịch học của học kỳ mới, chuyển đổi và kiểm tra dữ liệu theo cấu trúc hiện có; cập nhật học kỳ hiện tại trên dev để kiểm thử trước khi deploy main.
- Kiểm tra tính chính xác của dữ liệu tuần, lớp, mã học phần, tên học phần, ngày, tiết và phòng học so với nguồn trước khi thay thế dữ liệu.
- Khi chuyển sang học kỳ mới, mặc định thay thế toàn bộ dữ liệu thời khóa biểu cũ bằng dữ liệu mới: cập nhật data/semesters.json (currentSemester và danh sách semesters chỉ còn học kỳ mới), xóa các file JSON dữ liệu thời khóa biểu của học kỳ cũ khỏi phiên bản hiện hành sau khi đã kiểm tra dữ liệu mới. Không xóa các file cấu hình, tài liệu hoặc dữ liệu không thuộc học kỳ cũ.
- Thực hiện việc thay thế và xóa dữ liệu học kỳ cũ trên dev trước; kiểm tra học kỳ, năm học, các khóa, tuần học và chức năng xếp lịch. Chỉ hợp nhất sang main khi người dùng yêu cầu deploy chính thức.
- Không lưu đồng thời nhiều học kỳ trong phiên bản đang sử dụng, trừ khi người dùng yêu cầu khác. Giữ nguyên lịch sử commit Git để có thể tra cứu hoặc khôi phục dữ liệu cũ; không viết lại lịch sử Git để xóa vĩnh viễn dữ liệu.
- Repository là Public; không đưa thông tin cá nhân nhạy cảm, mật khẩu, token hoặc bí mật vào mã nguồn hay lịch sử commit.

## 5. Yêu cầu làm việc

- Không khôi phục phiên bản cũ hoặc ghi đè các thay đổi mới nhất.
- Kiểm tra lỗi và các chức năng liên quan sau mỗi lần chỉnh sửa, bao gồm giao diện trên kích thước màn hình phù hợp.
- Báo cáo ngắn gọn nội dung đã sửa, nhánh đã cập nhật, trạng thái deploy và đường dẫn kiểm thử.
- Nếu không truy cập được GitHub, không đủ quyền hoặc không xác minh được trạng thái triển khai, thông báo rõ; không tự giả định đã cập nhật thành công.
- Khi chuyển sang cuộc trò chuyện mới, người dùng chỉ cần yêu cầu tiếp tục dự án, đọc AGENTS.md trên nhánh dev, và mô tả thay đổi mong muốn.

