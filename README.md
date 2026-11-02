# UK Road Safety: Traffic Accidents and Vehicles Analytics
## CSC17104 – Lập trình cho Khoa học Dữ liệu (Programming for Data Science)
---

## 1. Thông tin Nhóm và Phân công Nhiệm vụ 

### 1.1 Danh sách thành viên
* **Nhóm**: 6
* **Lớp**: 24_24

| STT | Họ và Tên | MSSV | GitHub Username | Vai trò chính |
|:---:|:---|:---:|:---:|:---|
| 1 | Đinh Như Phát | 24122002 | `dnhuphatpy06` | Trưởng nhóm / Phụ trách Mục 3.2 & Câu hỏi 1, 2 |
| 2 | Từ Văn Khôi | 24122019 | `Khoi-Tu-2303` | Thành viên / Phụ trách Mục 3.2 & Câu hỏi 5, 6 (ML) |
| 3 | Trần Lê Minh Đức | 24122031 | `tlmduc7796` | Thành viên / Phụ trách Mục 3.1, 3.2 & Câu hỏi 3, 4 |

### 1.2 Phân công câu hỏi nghiên cứu 
* Mỗi thành viên chịu trách nhiệm 2 câu hỏi nghiên cứu từ khâu chuẩn bị dữ liệu, phân tích, trực quan hóa đến báo cáo kết quả:
  * **Đinh Như Phát**: Phụ trách **Câu hỏi 1** và **Câu hỏi 2** (Non-ML).
  * **Từ Văn Khôi**: Phụ trách **Câu hỏi 5** và **Câu hỏi 6** (ML).
  * **Trần Lê Minh Đức**: Phụ trách **Câu hỏi 3** và **Câu hỏi 4** (Non-ML).

### 1.3 Phân chia công việc chi tiết  

Bảng phân chia công việc chi tiết:

| Giai đoạn | Công việc cụ thể | Người phụ trách chính | Sản phẩm đầu ra |
| :--- | :--- | :---: | :--- |
| **Giai đoạn 1: Khởi tạo & Thu thập dữ liệu** | • Khởi tạo cấu trúc dự án, `.gitignore`, môi trường `environment.yml`.<br>• Tải và xác thực dữ liệu thô (`Accident_Information.csv`, `Vehicle_Information.csv`).<br>• Thực hiện **Mục 3.1 (Data Collection)**: Trả lời 5 câu hỏi về chủ đề, nguồn gốc, giấy phép (OGL v3.0), phương pháp thu thập (STATS19) và lý do chọn đề tài. | **Trần Lê Minh Đức**<br>*(Hỗ trợ: Cả nhóm)* | • File `environment.yml`, `requirements.txt`<br>• Mục 3.1 hoàn chỉnh trong `01_collection_exploration.ipynb` |
| **Giai đoạn 2: Khám phá dữ liệu (EDA)** | • **Overview & Tiền xử lý sơ bộ**: Kích thước (rows/cols), ý nghĩa từng dòng/cột, xử lý trùng lặp (`drop_duplicates`), ép kiểu dữ liệu (`Date` $\rightarrow$ datetime, `Time`, categorical). | **Đinh Như Phát** | • Mục 3.2 (Overview, Data Types) trong `01_collection_exploration.ipynb` |
| | • **Phân tích Cột dạng số (Numerical)**: Kiểm tra hình dạng phân bố (skewness), tính hợp lý của min/max, phát hiện ngoại lai (IQR/z-score) và giá trị mã lỗi (`-1`, `999`).<br>• **Phân tích Mối quan hệ (Relationships)**: Tương quan giữa các biến số, ma trận tương quan. | **Từ Văn Khôi** | • Mục 3.2 (Numerical, Relationships) trong `01_collection_exploration.ipynb` |
| | • **Phân tích Cột phân loại (Categorical)**: Số giá trị phân biệt (`nunique`), độ cân bằng nhãn, xử lý nhãn không nhất quán/viết hoa thường, gộp nhóm nhãn hiếm.<br>• **Dữ liệu bị thiếu (Missing Data)**: Thống kê tỷ lệ missing %, xác định cơ chế thiếu và chiến lược xử lý (drop, impute, category riêng). | **Trần Lê Minh Đức** | • Mục 3.2 (Categorical, Missing Data) trong `01_collection_exploration.ipynb` |
| | • **Tổng kết EDA**: Viết 3–5 quan sát cốt lõi, vấn đề chất lượng dữ liệu và kế hoạch tiền xử lý chuẩn bị cho các câu hỏi nghiên cứu. | **Cả nhóm** | • Bảng tóm tắt kết thúc Mục 3.2 trong `01_collection_exploration.ipynb` |
| **Giai đoạn 3: Phân tích Non-ML** | • **Câu hỏi 1 (Q1)**: Phân tích tương tác giữa thời tiết xấu x khung giờ cao điểm đến tỷ lệ tai nạn nghiêm trọng (D2: Reshaping & time, D4: Confounder, D5: Quantifying uncertainty).<br>• **Câu hỏi 2 (Q2)**: Đánh giá hiệu quả giảm thiểu tai nạn của hệ thống đèn đường ban đêm tại Urban vs Rural (D3: Derived variables, D4: Confounder, D6: Robustness check). | **Đinh Như Phát** | • Phân tích chi tiết Q1, Q2 trong `02_analysis.ipynb`<br>• Tối thiểu 2 biểu đồ trực quan chuẩn hóa cho mỗi câu hỏi |
| | • **Câu hỏi 3 (Q3)**: Phân tích nhân khẩu học tài xế (lứa tuổi, giới tính) kết hợp loại phương tiện đến mức độ thương vong (D1: Combining data, D3: Derived variables, D5: Quantifying uncertainty).<br>• **Câu hỏi 4 (Q4)**: Mối liên hệ giữa thao tác lái xe nguy hiểm và điểm va chạm ban đầu kiểm soát theo loại đường (D1: Combining data, D4: Confounder, D6: Robustness check). | **Trần Lê Minh Đức** | • Phân tích chi tiết Q3, Q4 trong `02_analysis.ipynb`<br>• Tối thiểu 2 biểu đồ trực quan chuẩn hóa cho mỗi câu hỏi |
| | • **Câu hỏi 5 (Q5)**: Khảo sát mối tương quan giữa giới hạn tốc độ và rủi ro tử vong tại các nút giao thông (D2: Reshaping, D3: Derived variables, D5: Quantifying uncertainty). | **Từ Văn Khôi** | • Phân tích chi tiết Q5 trong `02_analysis.ipynb`<br>• Tối thiểu 2 biểu đồ trực quan chuẩn hóa |
| **Giai đoạn 4: Xây dựng Mô hình Machine Learning** | • **Câu hỏi 6 (Q6 - ML)**:<br>&nbsp;&nbsp;1. Xác định bài toán dự đoán hỗ trợ điều phối cấp cứu 999, loại bỏ feature gây Data Leakage.<br>&nbsp;&nbsp;2. Phân chia tập dữ liệu theo thời gian (Time-based split).<br>&nbsp;&nbsp;3. So sánh Trivial Baseline vs Logistic Regression vs Random Forest/GBDT trong scikit-learn Pipeline.<br>&nbsp;&nbsp;4. Tinh chỉnh siêu tham số trên Train set, đánh giá trên Test set bằng metric phù hợp (PR-AUC, F1-Score cho lớp thiểu số).<br>&nbsp;&nbsp;5. Phân tích lỗi sai (Error Analysis: False Negatives/Positives).<br>&nbsp;&nbsp;6. Giải thích mô hình (Permutation Feature Importance). | **Từ Văn Khôi**<br>*(Hỗ trợ: Cả nhóm)* | • Hoàn thành toàn diện notebook `03_ml_question.ipynb`<br>• Module tái sử dụng trong `src/` |
| **Giai đoạn 5: Tổng kết, Đánh giá & Bàn giao** | • Tổng hợp **3–5 Key findings** (nêu bật phát hiện bất ngờ nhất), **Limitations** và **Future work** (Mục 3.5).<br>• Viết **Individual Reflection** của từng thành viên (khó khăn, bài học, cách dùng LLM) và hoàn thiện `LLM_USAGE.md`.<br>• Thiết kế và hoàn thiện Slide báo cáo (`slides.pdf`).<br>• Kiểm tra tính tái lập toàn diện (Run All Cells trên môi trường sạch). | **Cả nhóm** | • Mục 3.5 hoàn chỉnh<br>• File `slides.pdf`<br>• File `LLM_USAGE.md`<br>• File `README.md` hoàn thiện |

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
  1. Các câu hỏi non-ML của nhóm được thiết kế chuyên sâu, kết hợp đa chiều: kiểm soát biến gây nhiễu (Confounder D4), trích xuất biến mới (D3), phân tích chuỗi thời gian/resampling (D2), kiểm định thống kê và khoảng tin cậy (D5), cùng kiểm tra độ vững (Robustness check D6).
  2. Câu hỏi ML sử dụng kỹ thuật **Time-based Split** (phân chia theo thời gian thực tế), loại bỏ hoàn toàn hiện tượng rò rỉ thông tin (**Data Leakage**), xây dựng trọn vẹn trong **scikit-learn Pipeline** và phân tích lỗi sai chi tiết (Error Analysis).

---

## 3. Danh sách 6 Câu hỏi Nghiên cứu  
Theo quy định đồ án dành cho nhóm 3 thành viên ($2 \times 3 = 6$ câu hỏi):

| STT | Loại | Người sở hữu | Tên câu hỏi nghiên cứu | Tiêu chí chiều sâu thỏa mãn |
|:---:|:---:|:---:|:---|:---:|
| **Q1** | Non-ML | Đinh Như Phát | **Tương tác giữa thời tiết xấu và khung giờ trong ngày**: Sự kết hợp giữa điều kiện thời tiết khắc nghiệt (mưa, sương mù, tuyết) và khung giờ cao điểm ảnh hưởng thế nào đến tỷ lệ tai nạn nghiêm trọng (Fatal & Serious), và rủi ro này có khác biệt giữa ngày trong tuần và ngày cuối tuần? | **D2** (Reshaping & time) + **D4** (Controlling for confounder) + **D5** (Quantifying uncertainty) |
| **Q2** | Non-ML | Đinh Như Phát | **Hiệu quả của hạ tầng chiếu sáng ban đêm**: Sự hiện diện của đèn đường (Street lighting) vào ban đêm làm giảm nguy cơ tai nạn nghiêm trọng ở mức độ nào, và tác động này có duy trì nhất quán giữa khu vực đô thị (Urban) và nông thôn (Rural) hay không? | **D3** (Derived variables) + **D4** (Controlling for confounder) + **D6** (Robustness check) |
| **Q3** | Non-ML | Trần Lê Minh Đức | **Nhân khẩu học tài xế và loại phương tiện điều khiển**: Tỷ lệ và mức độ tổn thất thương vong (`Number_of_Casualties`) phân hóa như thế nào giữa các nhóm lứa tuổi và giới tính tài xế khi xét riêng trên từng phân khúc phương tiện (ô tô con, mô tô 2 bánh, xe tải nặng)? | **D1** (Combining data) + **D3** (Derived variables) + **D5** (Quantifying uncertainty) |
| **Q4** | Non-ML | Trần Lê Minh Đức | **Thao tác điều khiển nguy hiểm và điểm va chạm ban đầu**: Những hành vi lái xe nào (chuyển làn, vượt xe, rẽ gấp) có khả năng gây va chạm trực diện (head-on impact) cao nhất, và mối liên hệ này thay đổi thế nào sau khi kiểm soát theo yếu tố loại đường (đường 1 chiều vs đường đôi 2 chiều)? | **D1** (Combining data) + **D4** (Controlling for confounder) + **D6** (Robustness check) |
| **Q5** | Non-ML | Từ Văn Khôi | **Giới hạn tốc độ và rủi ro tại nút giao thông**: Mức độ nghiêm trọng của tai nạn tương quan thế nào với giới hạn tốc độ (`Speed_limit`), và việc tai nạn xảy ra tại nút giao (Junction) có làm tăng đột biến tỷ lệ tử vong so với đường thẳng thông thường không? | **D2** (Reshaping & cross-tab) + **D3** (Derived variables) + **D5** (Quantifying uncertainty) |
| **Q6** | **ML** | Từ Văn Khôi | **Mô hình dự đoán mức độ nghiêm trọng hỗ trợ điều phối cấp cứu (Emergency Dispatch)**: Xây dựng mô hình phân loại dự đoán nguy cơ tai nạn nghiêm trọng (Severe vs Slight) ngay khi nhận tin báo ban đầu tại hiện trường, chỉ sử dụng các đặc trưng sẵn có trước tai nạn nhằm hỗ trợ trung tâm cứu hộ 999 tối ưu hóa điều phối xe cấp cứu. | **Đầy đủ 6 yêu cầu ML**: Time-based split, Pipeline, Baseline comparison, Imbalance handling, Metric justification, Error analysis & Model interpretation. |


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

