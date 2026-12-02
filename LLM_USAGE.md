# NHẬT KÝ SỬ DỤNG AI

## Bảng Nhật ký Sử dụng AI

| Ngày | Thành viên | Công cụ sử dụng | Nội dung câu lệnh / Prompt đã hỏi | Kết quả nhận được & Cách kiểm chứng, điều chỉnh |
|:---:|:---:|:---:|:---|:---|
| 02/11/2026 | Trần Lê Minh Đức | Antigravity (Claude/Gemini) | Hỗ trợ viết khung file `README.md`| Nhận định dạng Markdown, đọc lại và đối chiếu với file PDF đồ án để chỉnh sửa thông tin nhóm |
| 5/11/2026 | Trần Lê Minh Đức | Antigravity (Claude/Gemini) | Hỗ trợ sửa lỗi UnicodeDecodeError khi đọc file Vehicle_Information.csv | Do file chứa tên các hãng và dòng xe từ các nhà sản xuất châu Âu có các ký tự đặc biệt hoặc các ký tự khoảng trắng đặc biệt 0xa0 nên được lưu bằng chuẩn mã hóa ký tự Tây Âu latin1 trong khi hàm pd.read_csv() mặc định sử dụng chuẩn utf-8 |
| 30/11/2026 | Đinh Như Phát | Antigravity (Claude/Gemini) | Tìm kiếm, tham khảo các bài báo về kiểm soát biến gây nhiễu, cách chia tầng và gộp kết quả các tầng lại | Áp dụng cho Q2 theo phương pháp chuẩn hóa trực tiếp: chia tầng theo nhóm giới hạn tốc độ và loại đường, tính chênh lệch tỷ lệ nghiêm trọng trong từng tầng, rồi gộp các tầng theo trọng số số vụ. |
| 1/12/2026 | Từ Văn Khôi | Antigravity (Claude/Gemini)| Tìm kiếm, tham khảo các bài báo, nghiên cứu về dự đoán mức độ nghiêm trọng của tai nạn bằng các đặc trưng có được tại thời điểm người dân báo tin | Tham khảo cho Q6, trong đó cách chọn ngưỡng theo Operational Utility Score dựa trên [Le (2026), PLOS ONE 21(4): e0347873](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0347873). Đối chiếu với bài gốc: bài dùng mốc precision 0,33 và λ = 10, còn nhóm điều chỉnh mốc precision thành 0,21; bài có loại biến phát sinh sau tai nạn nhưng không khẳng định mọi đặc trưng còn lại đều có sẵn lúc báo tin, nên việc chọn đặc trưng của Q6 cần được lập luận riêng. Tài liệu khác: [điền nếu có] |
