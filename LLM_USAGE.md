# NHẬT KÝ SỬ DỤNG AI

## Bảng Nhật ký Sử dụng AI

| Ngày | Thành viên | Công cụ sử dụng | Nội dung câu lệnh / Prompt đã hỏi | Kết quả nhận được & Cách kiểm chứng, điều chỉnh |
|:---:|:---:|:---:|:---|:---|
| 02/11/2026 | Trần Lê Minh Đức | Antigravity (Claude/Gemini) | Hỗ trợ viết khung file `README.md`| Nhận định dạng Markdown, đọc lại và đối chiếu với file PDF đồ án để chỉnh sửa thông tin nhóm |
| 5/11/2026 | Trần Lê Minh Đức | Antigravity (Claude/Gemini) | Hỗ trợ sửa lỗi UnicodeDecodeError khi đọc file Vehicle_Information.csv | Do file chứa tên các hãng và dòng xe từ các nhà sản xuất châu Âu có các ký tự đặc biệt hoặc các ký tự khoảng trắng đặc biệt 0xa0 nên được lưu bằng chuẩn mã hóa ký tự Tây Âu latin1 trong khi hàm pd.read_csv() mặc định sử dụng chuẩn utf-8 |

