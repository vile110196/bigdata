# Xây dựng hệ thống gợi ý phim dựa trên nội dung với TF-IDF Cosine và PySpark

Đồ án cuối kỳ môn Big Data sử dụng mô tả phim và lịch sử đánh giá để xây dựng hệ thống gợi ý. Repo này chứa mã nguồn notebook và hướng dẫn chạy. Dữ liệu được đọc từ thư mục `Dataset/` đặt cùng cấp với các notebook.


Lưu ý: thư mục `Dataset/` và các CSV cần có trên máy chạy notebook; dữ liệu chưa được đưa vào repository. Notebook 04 được commit ở dạng source-only, không kèm output/cache có thể chứa đường dẫn máy cục bộ. Chạy **Run All** để tạo lại bảng kết quả và biểu đồ.

## Thứ tự mở notebook

Mở theo thứ tự **01 → 02 → 03 → 04** để theo dõi từ gợi ý theo nội dung đến gợi ý cá nhân hóa. Mỗi notebook chạy độc lập và đọc trực tiếp dữ liệu trong thư mục `Dataset/`.

| STT | Notebook | Nội dung |
|---|---|---|
| 01 | [Content-Based với scikit-learn](01_Content_Based_Scikit_Learn.ipynb) | Dùng TF-IDF và cosine để tìm phim tương tự từ overview và tagline. Có bảng xếp hạng theo điểm bình chọn có trọng số. |
| 02 | [Content-Based với PySpark](02_Content_Based_PySpark.ipynb) | Xây dựng đặc trưng TF-IDF bằng Spark ML và truy vấn phim tương tự theo cosine. |
| 03 | [Collaborative Filtering với Item-KNN](03_Collaborative_Filtering_Item_KNN.ipynb) | Gợi ý từ lịch sử chấm điểm, có đối chứng theo độ phổ biến. |
| 04 | [ALS, Hybrid ALS + TF-IDF và LightGCN](04_Movie_Recommendation_ALS_Hybrid_LightGCN.ipynb) | Chọn tham số trên validation và so sánh ba phương pháp trên test bằng bảng và biểu đồ. |

## Cài đặt và chạy

Dùng Python 3.13 hoặc 3.14. Notebook 02 và 04 cần JDK 17 trở lên và lệnh `java -version` phải chạy được. Sau khi giải nén, mở Terminal tại thư mục `Big_data/`, nơi chứa `Dataset/`, rồi chạy trên macOS hoặc Linux.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib "pyspark>=4,<5" torch
python -m jupyter lab
```

Trên Windows PowerShell, tạo môi trường bằng `py -3.13 -m venv .venv` và kích hoạt bằng `.\.venv\Scripts\Activate.ps1`. Sau đó chạy hai lệnh `python` ở trên.

Trong JupyterLab, mở notebook, chọn kernel của môi trường vừa cài và bấm **Run All**. Nếu mở Jupyter từ thư mục khác hoặc chạy trên Colab, đặt biến môi trường `MOVIE_PROJECT_DIR` thành đường dẫn tuyệt đối đến thư mục chứa `Dataset/` trước khi chạy. Nếu thiếu thư viện, cài vào đúng môi trường của kernel rồi khởi động lại kernel.

Ở notebook 01–03, sửa `MOVIE_QUERY` để đổi phim truy vấn. Có thể dùng `QUERY_TMDB_ID` ở notebook 01–02 hoặc `QUERY_MOVIE_ID` ở notebook 03 để chọn theo mã. Chạy ô giải phóng Spark của notebook 02 sau khi truy vấn xong. Notebook 04 tự dừng Spark sau phần ALS.

## Dữ liệu

- `Dataset/Collaborative_Filtering/` chứa `ratings.csv` với 100.836 lượt chấm và `movies.csv` với tên phim theo mã MovieLens.
- `Dataset/Content_Based_Filtering & Demographic_Filtering/` chứa `movies_metadata.csv`, `links_small.csv` và `ratings_small.csv`. Notebook 01–02 dùng metadata và danh sách liên kết. Notebook 04 dùng `links_small.csv` để nối mã MovieLens với mã TMDB và lấy văn bản cho Hybrid.

## Đọc kết quả

- **01–02.** Precision@10 và Recall@10 dùng các phim cùng bộ với phim truy vấn làm nhãn liên quan.
- **03.** Precision@10, Recall@10 và NDCG@10 dùng lượt chấm từ 4 sao sau mốc thời gian, trên các phim đã xuất hiện trong tập huấn luyện và người dùng chưa chấm trước mốc.
- **04.** Ba mô hình dùng cùng tập ứng viên, cùng nhóm người dùng, cùng ngưỡng 4 sao và cùng cách loại phim đã chấm. Mô hình được chọn trên validation rồi đánh giá bằng Precision@10, Recall@10 và NDCG@10 trên test. ALS còn báo cáo RMSE, MAE và Coverage, tức tỷ lệ lượt chấm test có dự đoán hợp lệ. Chạy các ô cuối để tạo bảng và biểu đồ.

So sánh trực tiếp các chỉ số trong cùng phép đánh giá vì nhãn liên quan và nhóm đánh giá khác nhau giữa các notebook.