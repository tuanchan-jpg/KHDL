# Phân tích dữ liệu bài hát Spotify (Dataset 05) — Lập trình Khoa học Dữ liệu

## 1. Giới thiệu đề tài
- **Học phần:** Lập trình Khoa học Dữ liệu
- **Chủ đề:** Đọc, xử lý, truy vấn và phân tích khám phá (EDA) dữ liệu thực tế bằng Python (không bắt buộc mô hình học máy).
- **Nguồn dữ liệu:** Spotify Tracks Dataset (Kaggle — Dataset 05).
- **Dữ liệu đã làm sạch chung:** `du_lieu/spotify_clean.csv` (**113.549 dòng × 22 cột**, 0 giá trị thiếu, 0 dòng trùng lặp hoàn toàn, **89.740 `track_id` duy nhất**).
  - Thuộc tính bổ sung: `duration_min` (`duration_ms / 60000`), `popularity_group` (`Thấp` 0–30, `Trung bình` 31–60, `Cao` 61–100). Cột `tempo_group` được tạo trực tiếp trong notebook truy vấn.
  - Link tham chiếu: `https://raw.githubusercontent.com/tuanchan-jpg/KHDL/main/du_lieu/spotify_clean.csv`

## 2. Thành viên & phân công
| Thành viên | Phụ trách | Sản phẩm chính |
| :--- | :--- | :--- |
| Nguyễn Mạnh Tùng (A55120) | Dữ liệu, tiền xử lý & quản lý repo | `01_cleaning.ipynb`, `du_lieu/spotify_clean.csv`, `README.md` |
| Doãn Minh Tuấn (A52459) | Truy vấn & tổng hợp (≥ 10 câu hỏi), biểu đồ tổng quan, slide | `02_queries.ipynb`,  slide trình bày |
| Lưu Minh Quang (A53638) | EDA (≥ 5 biểu đồ toàn nhóm), nhận xét, kết luận & hạn chế, báo cáo | `03_eda_conclusion.ipynb`, báo cáo (5–8 trang) |

## 3. Cấu trúc repository
```text
KHDL/
├── README.md
├── Raw/
│   └──dataset.
├── du_lieu/
│   └── spotify_clean.csv
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_queries.ipynb
│   └── 03_eda_conclusion.ipynb
└── bao_cao/
    ├── bao_cao_spotify.pdf
    └── slide_spotify.pptx
