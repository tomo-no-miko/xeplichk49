# Cập nhật thời khóa biểu theo học kỳ

Website đọc các file JSON trong thư mục này. Mã nguồn giao diện và thuật toán ở `index.html`; không cần sửa file HTML để cập nhật học kỳ thông thường.

## Cách cập nhật

1. Chuyển file Excel của trường thành JSON theo cấu trúc dưới đây (có thể nhờ ChatGPT xử lý, đối chiếu lịch với Excel gốc).
2. Tạo file dữ liệu mới trên nhánh **dev**, ví dụ `data/2027-2028-HK1.json`. Giữ nguyên dữ liệu các học kỳ cũ.
3. Thêm mục tương ứng vào mảng `semesters` trong `data/semesters.json`, ví dụ:
   ```json
   {"id":"2027-2028-HK1","academicYear":"2027–2028","semester":1,"file":"2027-2028-HK1.json"}
   ```
   ID phải duy nhất; file là tên file JSON cùng thư mục. Đặt trường `currentSemester` ở đầu `semesters.json` thành ID học kỳ muốn hiển thị. Website chỉ tải học kỳ đó, không có bộ chọn học kỳ. Giữ học kỳ cũ trong kho mã nguồn để lưu trữ. Ví dụ này chưa phải dữ liệu thật.
4. Kiểm thử trên bản dev (khóa, Xếp lịch, Toàn bộ lịch, bộ lọc ngày/buổi, ngày bắt đầu áp dụng, điện thoại).
5. Khi được xác nhận, merge dev vào main để triển khai chính thức. Netlify hiện vẫn hoạt động; có thể thay thế bằng GitHub Pages (Settings → Pages → Deploy from a branch → main / root), nếu gói GitHub hỗ trợ Pages cho repository. Không đổi repository sang public nếu chưa được chủ sở hữu đồng ý. Lưu ý các file lịch cũ được lưu trên repository; nếu xuất bản toàn bộ thư mục qua Pages thì chúng cũng có thể truy cập trực tiếp qua URL dù không hiện trên giao diện.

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

Hiện chưa có công cụ import Excel trực tiếp trên website; file Excel cần được chuyển đổi thành JSON trước. Không mở index.html trực tiếp bằng file:// sau khi tách dữ liệu: dùng GitHub Pages, Netlify hoặc máy chủ HTTP cục bộ.
