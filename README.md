Đề tài : Phân tích dữ liệu chất lượng không khí (PTDL-AQI)

0. Giải thích từng file

-   PTDL_AQI.ipynb: Jupyter notebook để viết ra các bước tiền xử lý và trực quan hoá dữ liệu.
-   city_links.csv: File chứa nội dung các link của thành phố trên thế giới.
-   city_data_raw.csv: File chứa nội dung dữ liệu thô các thông tin chất lượng không khí trên thế giới chưa được làm sạch.
-   city_data_clean.csv: File chứa nội dung dữ liệu thô các thông tin chất lượng không khí trên thế giới đã được làm sạch.
-   Crawl_Data.ipynb: Jupyter notebook dùng để lấy các link của thành phố trên thế giới.
-   Scrap_Data.ipynb: Jupyter notebook dùng để lấy thông tin dữ liệu của thành phố dựa vào link trên thế giới.

1. Thu thập dữ liệu

B1: Chạy file Crawl_Data.ipynb để thu thập các link của thành phố trên thế giới, sau đó tự động lưu vào file city_links.csv.
B2: Chạy file Scrap_Data.ipynb để thu thập thông tin dữ liệu từ các link thành phố trong file city_links.csv, sau đó tự động lưu các dữ liệu thô vào file city_data_raw.csv.

2. Các bước tiền xử lý và trực quan hoá dữ liệu

B1: Mở file PTDL_AQI.ipynb.
B2: Chạy từng cell từ trên xuống dưới.

**Lưu ý: 
    -   Đổi đường dẫn google drive tới thư mục chứa file city_data_raw.csv trong file PTDL_AQI.ipynb.
    -   Nếu muốn tạo ra file city_data_clean.csv thì vào file PTDL_AQI.ipynb tìm đến đoạn code có tiêu đề: **Xuất data đã được làm sạch**