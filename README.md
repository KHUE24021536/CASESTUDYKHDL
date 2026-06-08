# Sports Betting Behavior Analysis

Case study phân tích hành vi cá cược thể thao bằng Python trên bộ dữ liệu mô phỏng gồm 100,000 lượt cược và 5,000 người dùng. Dự án tập trung vào EDA, phân tích hành vi người dùng, phân khúc khách hàng, phát hiện rủi ro và xây dựng mô hình dự đoán phục vụ quyết định kinh doanh.


| Thành viên | Vai trò chính | Tỷ lệ đóng góp |
|---|---|---|
| `[Nguyễn Minh Khuê]` | `[EDA, modeling, viết báo cáo]` | `[70%]` |
| `[Lê Thành Long]` | `[tiền xử lý, slide]` | `[30%]` |


## 1. Tổng quan dự án

### Bối cảnh
Ngành cá cược thể thao trực tuyến có lượng dữ liệu giao dịch lớn và biến động mạnh theo hành vi người dùng. Dự án này được xây dựng nhằm:

- Hiểu hành vi đặt cược theo môn thể thao, loại cược, odds và stake.
- Xác định nhóm người dùng đóng góp doanh thu lớn.
- Phân khúc người dùng theo đặc điểm hoạt động.
- Phát hiện người dùng có mức độ rủi ro cao.
- Thử nghiệm mô hình dự đoán kết quả cược và phân loại rủi ro.

### Mục tiêu phân tích

- Thực hiện kiểm tra và làm sạch dữ liệu.
- Phân tích khám phá dữ liệu `EDA`.
- Tổng hợp hành vi người dùng ở cấp `user`.
- Phân khúc người dùng bằng `RFM-style` và `K-Means`.
- Xây dựng `risk score` cho problem gambling detection.
- Xây dựng mô hình dự đoán:
  - Dự đoán thắng/thua ở cấp lượt cược.
  - Phân loại người dùng rủi ro cao ở cấp người dùng.
- Đưa ra kết luận và khuyến nghị kinh doanh.

## 2. Thông tin dữ liệu

### Dataset chính

- Tên file: `bets.csv`
- Số dòng: `100,000`
- Số người dùng: `5,000`
- Số môn thể thao: `13`
- Loại dữ liệu: mô phỏng `synthetic but realistic`

### Một số cột quan trọng

- `bet_id`: mã lượt cược
- `user_id`: mã người dùng
- `bet_type`: loại cược `single` hoặc `multiple`
- `sport`: môn thể thao
- `odds`: tỷ lệ cược
- `is_win`: kết quả thắng/thua
- `stake`: số tiền đặt cược
- `gain`: số tiền nhận được
- `GGR`: lợi nhuận nhà cái, tính bằng `stake - gain`

## 3. Nội dung phân tích chính

Notebook [sports_betting_analysis.ipynb](/D:/CaseStudy/archive/sports_betting_analysis.ipynb) gồm các phần:

1. `Setup & Import`
2. `Load & Kiểm Tra Dữ Liệu`
3. `Exploratory Data Analysis (EDA)`
4. `Phân Tích Hành Vi Người Dùng`
5. `Phân Khúc Người Dùng`
6. `Phân Tích Rủi Ro`
7. `Mô Hình Dự Đoán`
8. `Kết Luận & Khuyến Nghị Kinh Doanh`

## 4. Kết quả nổi bật

- `Football` chiếm khoảng `49.2%` volume cược, cho thấy mức độ tập trung cao vào một môn.
- `GGR Margin` duy trì quanh `10%`, phản ánh mô hình doanh thu tương đối ổn định.
- Hiệu ứng `Pareto` xuất hiện rõ: một nhóm nhỏ người dùng đóng góp phần lớn `GGR`.
- `Multiple bet` có win rate thấp hơn đáng kể so với `single bet`.
- Nhóm `Very High Risk` có mức chi tiêu cao, thua lỗ lớn, cần ưu tiên theo dõi.
- Mô hình dự đoán thắng/thua có `AUC` xấp xỉ `0.5`, cho thấy odds đã được calibrate khá tốt.
- Mô hình phân loại người dùng rủi ro cao đạt kết quả tốt hơn và có tiềm năng triển khai thực tế.

## 5. Công nghệ sử dụng

- `Python`
- `Jupyter Notebook`
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

## 6. Cấu trúc thư mục

```text
archive/
├─ bets.csv
├─ sports_betting_analysis.ipynb
├─ fig_01_sport_distribution.png
├─ fig_02_bet_type_winrate.png
├─ fig_03_distributions.png
├─ fig_04_sport_stats.png
├─ fig_05_user_behavior.png
├─ fig_06_pareto.png
├─ fig_07_segmentation.png
├─ fig_08_elbow.png
├─ fig_09_radar.png
├─ fig_10_risk.png
├─ fig_11_model_bet.png
├─ fig_12_risk_model.png
├─ fig_13_dashboard.png
├─ sports_betting_presentation.pptx
├─ bao_cao_phan_tich_ca_cuoc.docx
└─ README.md
```

## 7. Cách chạy dự án

### Yêu cầu môi trường

- `Python 3.10+` hoặc tương đương
- `Jupyter Notebook` / `JupyterLab`

### Cài thư viện

Nếu máy chưa có thư viện:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

### Chạy notebook

```bash
jupyter notebook
```

Sau đó mở file `sports_betting_analysis.ipynb` và chạy lần lượt các cell.

## 8. Sản phẩm đầu ra

- Notebook phân tích: [sports_betting_analysis.ipynb](/D:/CaseStudy/archive/sports_betting_analysis.ipynb)
- Dataset: [bets.csv](/D:/CaseStudy/archive/bets.csv)
- Slide thuyết trình: [sports_betting_presentation.pptx](/D:/CaseStudy/archive/sports_betting_presentation.pptx)
- Báo cáo: [bao_cao_phan_tich_ca_cuoc.docx](/D:/CaseStudy/archive/bao_cao_phan_tich_ca_cuoc.docx)
- Dashboard tổng hợp: [fig_13_dashboard.png](/D:/CaseStudy/archive/fig_13_dashboard.png)


## 9. Hạn chế và hướng phát triển

### Hạn chế

- Dữ liệu không có `timestamp`, nên chưa phân tích được hành vi theo thời gian.
- Không có dữ liệu nhân khẩu học như tuổi, giới tính, quốc gia.
- Nhãn rủi ro đang dựa trên heuristic, chưa phải ground truth thực tế.

### Hướng phát triển

- Bổ sung phân tích `session behavior` và `recency`.
- Xây dựng mô hình `churn prediction`.
- Xây dựng `CLV` cho từng nhóm người dùng.
- Phát triển dashboard theo dõi `responsible gambling`.

## 10. Kết luận

Dự án cho thấy dữ liệu cá cược thể thao có thể được khai thác để tối ưu doanh thu, phân khúc người dùng và phát hiện rủi ro hành vi. Dù dữ liệu là mô phỏng, bài toán vẫn phản ánh tốt các bước xử lý và tư duy triển khai của một case study data science thực tế.
