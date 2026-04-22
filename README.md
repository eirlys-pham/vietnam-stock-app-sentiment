# 📊 Vietnam Stock Trading App — User Sentiment Analysis

Phân tích 4,685 reviews từ Google Play Store của 4 ứng dụng chứng khoán Việt Nam
để xác định điểm đau của người dùng và so sánh trải nghiệm giữa các app.

**Apps được phân tích:** VPS SmartOne · TCBS (TCInvest) · MBS Mobile · DNSE (Entrade X)

---

## 🎯 Business Questions

1. App nào đang được người dùng đánh giá tốt nhất / tệ nhất?
2. Người dùng phàn nàn về vấn đề gì nhiều nhất?
3. Mỗi app có điểm yếu đặc thù nào riêng?
4. Có sự kiện / thời điểm nào khiến rating giảm đột ngột không?

---

## 📁 Cấu trúc Project

```
├── scrape_reviews.ipynb   # Notebook chính: scrape → clean → EDA → topic analysis
├── raw_reviews.csv        # Dữ liệu thô từ Google Play (chưa xử lý)
├── cleaned_reviews.csv    # Dữ liệu đã làm sạch (4,685 reviews)
├── dashboard_full.csv     # Dataset cho Power BI dashboard
├── charts/
│   ├── chart_rating_distribution.png
│   ├── chart_monthly_volume.png
│   ├── chart_rating_trend.png
│   ├── chart_comparison.png
│   └── chart_topic_heatmap.png
└── README.md
```

---

## 🔧 Tech Stack

| Tool | Mục đích |
|---|---|
| `google-play-scraper` | Thu thập reviews từ Google Play |
| `pandas` | Xử lý và làm sạch dữ liệu |
| `matplotlib` | Visualization |
| `re` + keyword matching | Topic classification (NLP nhẹ) |
| Power BI | Interactive dashboard |

---

## 📌 Các bước thực hiện

### Bước 1 — Thu thập dữ liệu
Dùng thư viện `google-play-scraper` để scrape tối đa 2,500 reviews mới nhất
của mỗi app, lọc theo ngôn ngữ tiếng Việt (`lang="vi"`, `country="vn"`).

Thu được **4,685 reviews** sau khi loại bỏ trùng lặp, trải dài từ
**tháng 1/2023 đến tháng 3/2026**.

```python
result, _ = reviews(app_id, lang="vi", country="vn",
                    sort=Sort.NEWEST, count=2500)
```

> **Lưu ý kỹ thuật:** App ID trên Google Play khác với tên app hiển thị.
> Ví dụ VPS SmartOne có ID là `vn.com.vpbs.smartone`, không phải `vn.com.vps.smartone`.
> Cần kiểm tra URL trực tiếp trên Play Store trước khi scrape.

---

### Bước 2 — Làm sạch dữ liệu
Giữ lại 7 cột cần thiết, chuẩn hóa kiểu dữ liệu, loại bỏ reviews trống,
thêm các cột phái sinh phục vụ phân tích.

| Cột gốc | Cột sau khi clean | Mô tả |
|---|---|---|
| `score` | `rating` | Rating 1–5 sao |
| `content` | `review_text` | Nội dung review |
| `at` | `review_date` | Ngày đăng (datetime) |
| `appVersion` | `app_version` | Phiên bản app |
| — | `year_month` | Tháng/năm (dùng cho trend) |
| — | `review_length` | Độ dài review (số ký tự) |
| — | `sentiment_label` | positive / neutral / negative |

**Quy tắc gán nhãn sentiment** dựa trên rating:
- Rating ≥ 4 → `positive`
- Rating = 3 → `neutral`
- Rating ≤ 2 → `negative`

---

### Bước 3 — Phân tích tổng quan (EDA)

So sánh 4 app qua các chiều:
- Phân phối rating (1–5 sao)
- Tỷ lệ % negative reviews
- Xu hướng avg rating theo tháng
- Volume reviews theo tháng (phát hiện đột biến)

**Kết quả tổng quan:**

| App | Reviews | Avg Rating | % Negative |
|---|---|---|---|
| MBS | 1,767 | 3.80 ⭐ | 26.8% |
| DNSE | 553 | 3.45 | 36.9% |
| TCBS | 1,106 | 3.26 | 42.3% |
| VPS SmartOne | 1,259 | 2.60 | 57.7% 🔴 |

---

### Bước 4 — Phân loại vấn đề (Topic Classification)

Xây dựng hệ thống phân loại keyword-based cho **1,872 negative reviews**
thành 11 chủ đề, phản ánh các điểm đau phổ biến của người dùng app chứng khoán.

**11 Topics:**
`Đăng nhập / OTP` · `Lỗi / Crash` · `Tốc độ / Chậm` · `Lệnh / Giao dịch`
· `Nạp / Rút tiền` · `Phí / Chi phí` · `Giao diện / UX` · `Cập nhật / Update`
· `CSKH / Hỗ trợ` · `eKYC / Camera / QR` · `Bảo mật / Lộ thông tin`

**Coverage:** 72.6% (1,359/1,872 reviews được gán ít nhất 1 topic).
Một review có thể thuộc nhiều topic cùng lúc.

---

## 📊 Key Findings

### 1. Đăng nhập / OTP là điểm đau của toàn thị trường
Xuất hiện với tỷ lệ cao ở cả 4 app (13–33% negative reviews).
Đây là vấn đề chưa app nào giải quyết triệt để dù ảnh hưởng
trực tiếp đến trải nghiệm đầu tiên của người dùng.

### 2. Các đợt update là trigger chính gây wave complaints
Pattern lặp lại ở cả MBS (lỗi server 500 sau update), TCBS
(tự đổi tiểu khoản sang Ký quỹ sau update), VPS (UI mới khó
dùng hơn UI cũ). Cho thấy quy trình regression testing chưa
cover đủ các luồng quan trọng trước khi release.

### 3. VPS SmartOne — rủi ro bảo mật là vấn đề nghiêm trọng nhất
App duy nhất có tín hiệu `Bảo mật / Lộ thông tin` nổi trội
(20% negative reviews): lộ SĐT/CCCD sau đăng ký, bị spam gọi
điện từ CTV, phản ánh mất tiền không rõ lý do. Với app tài chính,
đây là lý do trực tiếp khiến user rời bỏ.

### 4. TCBS — nghịch lý thương hiệu tốt nhưng app yếu
Được coi là top-tier về phí và tính năng nhưng tỷ lệ negative
cao thứ 2 (42.3%). App bị mô tả "như trình duyệt web", lag trên
máy cấu hình thấp. CSKH xếp cuối bảng: tổng đài không bắt máy,
AI chatbot trả lời sai.

---

## 📈 Dashboard

> Power BI dashboard — *(link sau khi publish)*

Bao gồm: Rating overview · Sentiment breakdown · Monthly trend
· Topic heatmap · Per-app drill-down

---

## 🚀 Cách chạy lại

```bash
# 1. Cài thư viện
pip install google-play-scraper pandas matplotlib

# 2. Chạy notebook
jupyter notebook scrape_reviews.ipynb
```

Chạy lần lượt từng cell theo thứ tự. Bước scrape mất khoảng
2–3 phút do delay giữa các app để tránh rate limit.

---

## 💡 Hướng phát triển

- Dùng mô hình NLP (PhoBERT) thay keyword matching để tăng coverage
  và độ chính xác phân loại topic
- Theo dõi rating theo version cụ thể để xác định chính xác update
  nào gây ra sụt giảm
- Mở rộng sang App Store (iOS) để so sánh hành vi user giữa 2 nền tảng
- Tự động hóa pipeline scrape hàng tuần để theo dõi trend real-time
