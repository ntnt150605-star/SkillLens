# SkillLens

SkillLens giúp người tìm việc tại Việt Nam so sánh kỹ năng giữa các nghề và chọn kỹ năng cần học tiếp. Bạn có thể mở từng tin tuyển dụng đứng sau một con số trên biểu đồ.

> **Bản thử nghiệm.** Toàn bộ 2.640 tin đi kèm là dữ liệu giả lập thuộc 6 nhóm ngành và 25 vị trí. Các số liệu này chỉ dùng để thử tính năng. SkillLens chưa kết nối với LinkedIn.

![Tổng quan thị trường lao động trên dữ liệu giả lập](docs/overview.png)

## Chạy trên máy

Tải kho bằng **Code → Download ZIP**, giải nén rồi mở `index.html` trong trình duyệt. Ứng dụng chạy ngoại tuyến, không cần máy chủ hay tài khoản.

## Thử một tình huống

1. Trong **Tổng quan**, chọn **Data & AI → Data Analyst → Junior** và giữ nguyên toàn bộ thời gian.
2. Chuyển giữa **Đề cập** và **Bắt buộc**. Trong 59 tin mẫu, 35 tin nhắc đến Power BI và 13 tin ghi rõ kỹ năng này là bắt buộc. Nhấn vào thanh Power BI để đọc các tin tương ứng.
3. Trong **Kỹ năng của tôi**, chọn SQL và Excel. Xem những tin mà bạn chỉ còn thiếu Power BI trong danh sách kỹ năng bắt buộc.
4. Mở **So sánh nghề** để đối chiếu Data Analyst với một nghề khác theo cùng cấp bậc, khu vực và hình thức làm việc.

## Dùng dữ liệu riêng

Chọn **Nhập CSV → Tải mẫu CSV** để xem cấu trúc tệp. Dùng CSV UTF-8 với ngày theo dạng `YYYY-MM-DD` và tách các kỹ năng bằng dấu `|`.

| Nhóm cột | Tên cột |
| --- | --- |
| Bắt buộc | `id`, `title`, `sector`, `role`, `company`, `city`, `level`, `date` |
| Có ít nhất một | `skills`, `description` |
| Tùy chọn | `mode`, `required_skills`, `url` |

Tệp được xử lý trong trình duyệt. Tải lại trang để quay về dữ liệu mẫu. Chỉ sử dụng dữ liệu bạn có quyền phân tích.

## Cách đọc kết quả

- Mỗi tin được tính tối đa một lần cho từng kỹ năng. Khi trùng mã, ứng dụng giữ bản ghi hợp lệ đầu tiên.
- Nếu ô `skills` trống, ứng dụng dò từ khóa trong `description`. Cách này có thể bỏ sót từ hoặc hiểu sai câu phủ định. Chỉ cột `required_skills` xác định kỹ năng bắt buộc.
- Tỷ lệ kỹ năng dùng tổng số tin trong nhóm đã lọc làm mẫu số. Khi đối chiếu kỹ năng cá nhân, ứng dụng chỉ xét tin có gắn nhãn kỹ năng bắt buộc. Kết quả chưa tính kinh nghiệm hoặc bằng cấp.

Phông chữ Inter và biểu tượng Lucide được nhúng kèm thông tin giấy phép trong `index.html`.
