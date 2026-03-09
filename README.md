# Báo Cáo Kiểm Thử Hiệu Năng – VNExpress

# Đặng Trọng Lương - BIT230250

# Môn: Kiểm thử phần mềm

## 1. Thông Tin Chung

| Mục                 | Chi tiết              |
| ------------------- | --------------------- |
| Website kiểm thử    | https://vnexpress.net |
| Tool sử dụng        | Apache JMeter 5.6.3   |
| Thời gian thực hiện | 03 / 03 / 2025        |
| Người thực hiện     | Đặng Trọng Lương      |

---

## 2. Mục Tiêu

- Kiểm thử hiệu năng website VNExpress dưới các mức tải khác nhau
- Đo lường Response Time, Throughput và Error Rate
- Phân tích khả năng chịu tải của hệ thống

---

## 3. Kịch Bản Kiểm Thử

### Thread Group 1 – Cơ Bản

**Mục tiêu:** Kiểm thử phản hồi cơ bản với lượng người dùng nhỏ

| Tham số       | Giá trị                    |
| ------------- | -------------------------- |
| Số người dùng | 10                         |
| Ramp-up       | 1 giây                     |
| Loop Count    | 5                          |
| URL           | GET https://vnexpress.net/ |

**Kết quả:**

| Chỉ số            | Giá trị       |
| ----------------- | ------------- |
| Avg Response Time | 101 ms        |
| Min Response Time | 84 ms         |
| Max Response Time | 140 ms        |
| Throughput        | 0.55261 req/s |
| Error Rate        | 0 %           |

![TG1 Summary](./jmeter/results/screenshots/SummaryReport-TG1.png)

---

### Thread Group 2 – Tải Nặng

**Mục tiêu:** Kiểm thử hệ thống dưới tải cao với nhiều người dùng đồng thời

| Tham số       | Giá trị                            |
| ------------- | ---------------------------------- |
| Số người dùng | 50                                 |
| Ramp-up       | 30 giây                            |
| Loop Count    | 1                                  |
| URL 1         | GET https://vnexpress.net/         |
| URL 2         | GET https://vnexpress.net/the-thao |

**Kết quả:**

| Chỉ số            | Trang chủ | Thể thao  |
| ----------------- | --------- | --------- |
| Avg Response Time | 107 ms    | 62 ms     |
| Min Response Time | 77 ms     | 44 ms     |
| Max Response Time | 169 ms    | 113 ms    |
| Throughput        | 1.7 req/s | 1.7 req/s |
| Error Rate        | 0 %       | 0 %       |

![TG2 Summary](./jmeter/results/screenshots/SummaryReport-TG2.png)

---

### Thread Group 3 – Tùy Chỉnh

**Mục tiêu:** Kiểm thử hành vi tìm kiếm trong thời gian dài

| Tham số       | Giá trị                              |
| ------------- | ------------------------------------ |
| Số người dùng | 20                                   |
| Ramp-up       | 10 giây                              |
| Duration      | 60 giây                              |
| URL 1         | GET https://vnexpress.net/kinh-doanh |
| URL 2         | GET https://vnexpress.net/khoa-hoc   |

**Kết quả:**

| Chỉ số            | Kinh doanh | Khoa học  |
| ----------------- | ---------- | --------- |
| Avg Response Time | 89 ms      | 144 ms    |
| Min Response Time | 73 ms      | 76 ms     |
| Max Response Time | 121 ms     | 314 ms    |
| Throughput        | 2.1 req/s  | 2.1 req/s |
| Error Rate        | 0 %        | 0 %       |

![TG3 Summary](./jmeter/results/screenshots/SummaryReport-TG3.png)

---

## Video Chạy Test JMeter vơi trang web vnexpress.vn

![Video Test](./jmeter/results/video/Video_Test.mp4)

---

## 4. So Sánh 3 Kịch Bản ̣(Giá trị trung bình tổng hợp từ tất cả sampler trong TG)

| Kịch bản        | Threads | Avg Response Time | Throughput    | Error Rate |
| --------------- | ------- | ----------------- | ------------- | ---------- |
| TG1 – Cơ bản    | 10      | 101 ms            | 0.55261 req/s | 0 %        |
| TG2 – Tải nặng  | 50      | 84 ms             | 3.4 req/s     | 0 %        |
| TG3 – Tùy chỉnh | 20      | 117 ms            | 4.1 req/s     | 0 %        |

---

## 5. Nhận Xét & Phân Tích

### TG1 – Cơ Bản (10 Users)

- Response time trung bình 101ms, rất thấp
- Hệ thống phản hồi nhanh và ổn định
- Throughput thấp do số user ít

### TG2 – Tăng Tải (50 Users)

- Response time trung bình 84ms, không tăng đáng kể so với TG1
- Throughput tăng lên 3.4 req/s
- Hệ thống vẫn giữ ổn định khi tăng tải
- Không xuất hiện lỗi (0%)
- Điều này cho thấy hệ thống scale tốt trong phạm vi thử nghiệm.

### TG3 – Tùy Chỉnh (20 Users + Time-based)

- Response time 117ms, tăng nhẹ
- Throughput cao nhất (4.1 req/s)
- Một số trang có response time cao hơn do kích thước nội dung lớn hơn

---

## 6. Kết Luận

- Hệ thống phản hồi nhanh (< 200ms) trong cả 3 kịch bản
- Không phát sinh lỗi ở bất kỳ mức tải nào
- Throughput tăng khi số user tăng → hệ thống xử lý tốt song song
- Chưa xuất hiện dấu hiệu quá tải trong phạm vi 50 users
- Các trang có nội dung lớn như khoa học, kinh doanh,.. có xu hướng có response time cao hơn

---

## 7. Cấu Trúc Thư Mục

```
jmeter/
├── Performance Test - VNExpress.jmx
├── README.md
└── results/
    ├── tg1-summary.csv
    ├── tg2-summary.csv
    ├── tg3-summary.csv
    └── screenshots/
        ├── SummaryReport-TG1.png
        ├── SummaryReport-TG2.png
        └── SummaryReport-TG3.png
```

---

## 8. Tài Liệu Tham Khảo

- [Apache JMeter Documentation](https://jmeter.apache.org/usermanual/index.html)
- [VNExpress](https://vnexpress.net)
