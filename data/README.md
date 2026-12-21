# Cập nhật thời khóa biểu theo học kỳ

Website đọc các file JSON trong thư mục này. Mã nguồn giao diện và thuật toán ở `index.html`; không cần sửa file HTML để cập nhật học kỳ thông thường.

## Cách cập nhật

1. Chuyển file Excel của trường thành JSON theo cấu trúc dưới đây (có thể nhờ ChatGPT xử lý, đối chiếu lịch với Excel gốc).
2. Tạo file dữ liệu mới trên nhánh **dev**, ví dụ `data/2027-2028-HK1.json`. Giữ nguyên dữ liệu các học kỳ cũ.
3. Thêm mục tương ứng vào mảng `semesters` trong `data/semesters.json`, ví dụ:
   ```json
   {"id":"2027-2028-HK1","academicYear":"2027–2028","semester":1,"file":"2027-2028-HK1.json"}
   ```
   ID phải duy nhất; file là tên file JSON cùng thư mục. Website tự chọn học kỳ mới nhất theo năm học và số học kỳ (1, 2, hoặc 3). Ví dụ này chưa phải dữ liệu thật.
4. Kiểm thử trên https://dev--xeplichk49.netlify.app/ (chọn học kỳ, khóa, Xếp lịch, Toàn bộ lịch, bộ lọc ngày/buổi, ngày bắt đầu áp dụng, điện thoại).
5. Khi được xác nhận, merge dev vào main để Netlify triển khai chính thức.

Để sửa lịch của một học kỳ đã có, chỉ cần cập nhật file JSON tương ứng. Không thêm mục trùng vào danh mục.

## Định dạng dữ liệu

```json
{
  "week1Start": "2027-08-16",
  "mergeWeekPatternsFor": [],
  "cohorts": {
    "53": {
      "1": [
        ["HP001", "Tên học phần", "01", 2, [1, 2, 3], "A1.1"]
      ]
    }
  }
}
```

Ví dụ minh họa, không phải lịch thật. Các trường:
- `week1Start`: ngày thứ Hai của tuần số 1 theo lịch nhà trường, YYYY-MM-DD. Week 4 là 21 ngày sau tuần 1. Giữ số tuần thật, không đánh số lại khi có tuần nghỉ; chỉ khai báo các tuần có lịch.
- `cohorts`: khóa (không có tiền tố K) → tuần (1–60) → danh sách lượt học.
- Mỗi lượt học có đúng 6 phần: mã học phần, tên học phần, nhóm (chuỗi để giữ số 0 đầu), thứ (2–7), mảng tiết (1–11, tăng dần và liên tiếp trong một buổi), phòng học (chuỗi).
- `mergeWeekPatternsFor`: danh sách khóa cần gộp các mẫu lịch tuần thành một bảng như K51 của HK2 2026–2027. Chỉ dùng khi có yêu cầu cụ thể; mặc định để `[]`.
- Không đưa môn chung không thuộc phạm vi trang vào dữ liệu; đối chiếu các ngoại lệ của từng học kỳ trước khi đưa lên dev.

Hiện chưa có công cụ import Excel trực tiếp trên website; file Excel cần được chuyển đổi thành JSON trước. Không mở index.html trực tiếp bằng file:// sau khi tách dữ liệu: dùng Netlify hoặc máy chủ HTTP cục bộ.
