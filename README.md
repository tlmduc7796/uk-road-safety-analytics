# UK Road Safety: Traffic Accidents and Vehicles Analytics
## CSC17104 – Lập trình cho Khoa học Dữ liệu (Programming for Data Science)
---

## 1. Thông tin Nhóm và Phân công Nhiệm vụ 

### 1.1 Danh sách thành viên
* **Nhóm**: 6
* **Lớp**: 24_24

| STT | Họ và Tên | MSSV | GitHub Username | Vai trò chính |
|:---:|:---|:---:|:---:|:---|
| 1 | Đinh Như Phát | 24122002 | `dnhuphatpy06` | Trưởng nhóm / Phụ trách Mục 1, 2 (khám phá) & Câu hỏi 1, 2 |
| 2 | Từ Văn Khôi | 24122019 | `Khoi-Tu-2303` | Thành viên / Phụ trách Mục 2 (khám phá) & Câu hỏi 5, 6 (ML) |
| 3 | Trần Lê Minh Đức | 24122031 | `tlmduc7796` | Thành viên / Phụ trách Mục 2 (khám phá) & Câu hỏi 3, 4 |

### 1.2 Phân công câu hỏi nghiên cứu 
* Mỗi thành viên chịu trách nhiệm 2 câu hỏi nghiên cứu từ khâu chuẩn bị dữ liệu, phân tích, trực quan hóa đến báo cáo kết quả:
  * **Đinh Như Phát**: Phụ trách **Câu hỏi 1** và **Câu hỏi 2** (Non-ML).
  * **Từ Văn Khôi**: Phụ trách **Câu hỏi 5** và **Câu hỏi 6** (ML).
  * **Trần Lê Minh Đức**: Phụ trách **Câu hỏi 3** và **Câu hỏi 4** (Non-ML).

### 1.3 Phân chia công việc chi tiết  


---

## 2. Mô tả Bộ dữ liệu  

* **Chủ đề**: Dữ liệu tai nạn giao thông và các phương tiện liên quan tại Vương quốc Anh (*UK Road Safety: Traffic Accidents and Vehicles*).
* **Nguồn dữ liệu (Source)**:
  * Được biên soạn và chia sẻ công khai trên [Kaggle: UK Road Safety Accidents and Vehicles](https://www.kaggle.com/datasets/tsiaras/uk-road-safety-accidents-and-vehicles) bởi tác giả **Marios Tsiaras**.
  * Nguồn dữ liệu gốc từ Cổng dữ liệu mở Chính phủ Anh ([data.gov.uk](https://data.gov.uk)), do **Bộ Giao thông Vận tải Vương quốc Anh (Department for Transport - DfT)** thu thập và công bố định kỳ.
* **Giấy phép (License)**: **Open Government Licence (OGL v3.0)** & **Open Database License (ODbL)**. Dữ liệu mở, cho phép khai thác, phân tích, chia sẻ và phát triển cho cả mục đích giáo dục và thương mại kèm điều kiện ghi nhận nguồn gốc (*Attribution*).
* **Phương pháp thu thập (Collection Method)**: Được cảnh sát địa phương ghi nhận tại hiện trường trên toàn UK theo mẫu chuẩn quốc gia **STATS19** khi có va chạm giao thông gây thương vong.
* **Cấu trúc dữ liệu**:
  1. `Accident_Information.csv`: Gần 1.6 triệu dòng, 34 cột đặc trưng (thời gian, thời tiết, ánh sáng, tốc độ giới hạn, vị trí địa lý, độ nghiêm trọng...).
  2. `Vehicle_Information.csv`: Hơn 2.1 triệu dòng, 24 cột đặc trưng (loại xe, độ tuổi/giới tính tài xế, tình huống va chạm, điểm tác động đầu tiên...).

### 2.1 Khai báo các công trình có sẵn (Declare Existing Work)
Để đảm bảo tính liêm chính học thuật (Academic Integrity), nhóm đã khảo sát các phân tích công khai hiện có về tập dữ liệu này trên Kaggle:
* *Kaggle Notebooks tham khảo*:
  1. Một số notebook cơ bản (như *"UK Accidents EDA & Insights"*) thường chỉ dừng lại ở thống kê mô tả 1 biến (đếm số vụ theo năm/tháng, vẽ biểu đồ tròn giới tính) hoặc một câu lệnh `groupby` đơn giản.
  2. Một số bài toán Machine Learning mẫu trên Kaggle thường dùng `train_test_split` ngẫu nhiên (dẫn đến rò rỉ dữ liệu theo thời gian) và đưa các cột xảy ra sau tai nạn (như số người bị thương) vào làm biến dự đoán.
* *Điểm khác biệt và đóng góp độc lập của nhóm*:
  

---

## 3. Danh sách 6 Câu hỏi Nghiên cứu  
Theo quy định đồ án dành cho nhóm 3 thành viên ($2 \times 3 = 6$ câu hỏi):

| STT | Loại | Người sở hữu | Tên câu hỏi nghiên cứu | Tiêu chí chiều sâu thỏa mãn |
|:---:|:---:|:---:|:---|:---:|


---

## 4. Các Phát hiện Cốt lõi  
* **Phát hiện 1**: [Tóm tắt insight từ Q1/Q2...]
* **Phát hiện 2**: [Tóm tắt insight từ Q3/Q4...]
* **Phát hiện 3**: [Tóm tắt insight từ Q5/Q6...]
* **Phát hiện bất ngờ nhất**: [Điểm kỳ vọng ban đầu khác với thực tế dữ liệu chứng minh...]

---

## 5. Hướng dẫn Chạy Dự án  

### 5.1 Cài đặt môi trường
Dự án sử dụng Python 3.10+ và các thư viện khoa học dữ liệu chuẩn mực.

**Cách 1: Sử dụng Conda (Khuyến nghị)**
```bash
# Tạo môi trường từ file environment.yml
conda env create -f environment.yml

# Kích hoạt môi trường
conda activate uk-road-safety

# Đăng ký kernel cho Jupyter Notebook
python -m ipykernel install --user --name=uk-road-safety --display-name "Python (uk-road-safety)"
```

**Cách 2: Sử dụng Pip & Virtualenv**
```bash
# Tạo và kích hoạt môi trường ảo
python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

# Cài đặt thư viện
pip install -r requirements.txt
```

### 5.2 Chuẩn bị Dữ liệu
1. Tải 2 tập tin CSV từ [Kaggle Dataset](https://www.kaggle.com/datasets/tsiaras/uk-road-safety-accidents-and-vehicles):
   - `Accident_Information.csv`
   - `Vehicle_Information.csv`
2. Đặt cả 2 tập tin vào thư mục: `data/raw/`  
   *(Lưu ý: Các tập tin CSV dung lượng lớn này đã được cấu hình trong `.gitignore` để không bị đẩy lên GitHub).*

### 5.3 Thứ tự thực thi Notebooks
Để tái lập toàn bộ kết quả của đồ án, vui lòng chạy các notebook theo đúng thứ tự:
1. **`notebooks/01_collection_exploration.ipynb`**:
   - Thu thập thông tin, kiểm tra tính toàn vẹn dữ liệu.
   - Khám phá các cột số, cột phân loại, missing data và làm sạch sơ bộ.
2. **`notebooks/02_analysis.ipynb`**:
   - Tiền xử lý chuyên biệt và thực thi phân tích cho các câu hỏi non-ML (Q1 đến Q5).
   - Xuất các biểu đồ trực quan hóa và kiểm định thống kê.
3. **`notebooks/03_ml_question.ipynb`**:
   - Tiền xử lý tránh rò rỉ dữ liệu, chia tập Train/Test theo chuỗi thời gian.
   - Huấn luyện Baseline, mô hình phân loại, đánh giá độ đo và phân tích độ quan trọng của đặc trưng (Q6).

---

## 6. Cấu trúc Kho lưu trữ (Repository Structure)
```text
uk-road-safety-analytics/
├── .gitignore                      # Cấu hình bỏ qua dữ liệu lớn (>100MB) và checkpoints
├── environment.yml                 # File đặc tả môi trường Conda
├── requirements.txt                # Danh sách thư viện Python (dành cho pip)
├── LLM_USAGE.md                    # Nhật ký ghi nhận minh bạch việc sử dụng công cụ AI
├── README.md                       # Báo cáo tổng quan dự án
├── slides.pdf                      # Slide thuyết trình cho buổi báo cáo cuối kỳ
├── data/
│   ├── raw/                        # Chứa dữ liệu gốc (Accident & Vehicle CSVs)
│   └── processed/                  # Chứa dữ liệu sau làm sạch/trích xuất
├── notebooks/
│   ├── 01_collection_exploration.ipynb   # Khám phá và tiền xử lý tổng quan
│   ├── 02_analysis.ipynb                 # Trả lời các câu hỏi non-ML (Q1 - Q5)
│   └── 03_ml_question.ipynb              # Trả lời câu hỏi Machine Learning (Q6)
└── src/                            # Các hàm và module Python dùng chung
    ├── __init__.py
    ├── data_loader.py
    ├── preprocessing.py
    └── visualization.py
```

---

## 7. Liêm chính Học thuật  
* Toàn bộ mã nguồn, các phân tích và suy luận trong đồ án đều do các thành viên nhóm tự thực hiện hoặc trích dẫn nguồn đầy đủ.
* Việc sử dụng các mô hình ngôn ngữ lớn (LLMs) chỉ đóng vai trò trợ giảng giải thích khái niệm / gỡ lỗi cú pháp và được ghi nhận chi tiết tại [`LLM_USAGE.md`](LLM_USAGE.md).

