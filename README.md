# ADM 2026 | Four progressive local Spark labs — ADM_B26CHHT039_Lab01

4 bài thực hành để học viên cao học PTIT chạy offline (sau khi cài phần mềm), trong đó **Lab 01** tập trung kiểm tra môi trường Spark local (`lab1_smoke.py`) và khảo sát dữ liệu Bike Sharing (`data/raw/hour.csv`).

## Thông tin cấu hình & định danh submission

* **Mã bài nộp:** `ADM_B26CHHT039_Lab01`
* **Ngày hoàn thành:** 26/12/2026
* **Hệ điều hành (OS):** Windows 10 Pro 64-bit (10.0, Build 19044)
* **Model máy:** Acer Aspire A715-42G
* **CPU:** AMD Ryzen 5 5500U with Radeon Graphics (12 CPUs, ~2.1GHz)
* **RAM:** 12288 MB (~12 GB)
* **GPU:** AMD Radeon(TM) Graphics (Driver 27.20.14032.19001, DirectX 12)
* **Python / PySpark:** Python 3.11.0 (64-bit, `.venv`) | PySpark 3.5.10
* **Java:** OpenJDK 17.0.21.1 (Eclipse Adoptium Temurin-17.0.21.1+2, `local[2]`)
* **JAVA_HOME:** `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot` (không phải `bin`)
* **Đường dẫn lưu trữ:** `C:\ADM_Labs`
* **Thời gian cài đặt & kiểm tra:** ~25 phút (17:47:55 – 18:11:58); ~55 phút tính cả khảo sát dữ liệu tới 18:41:58

## Môi trường chuẩn

* Windows 10/11 x64 (PowerShell) hoặc Ubuntu 22.04/24.04.
* Python 3.11 x64, OpenJDK/Temurin 17, RAM >= 8 GB (khuyến nghị 16 GB), trống >= 6 GB.
* PySpark 3.5.10, chế độ `local[2]`; không yêu cầu Docker, Kafka, Hadoop cluster, cloud, GPU.
* Lưu thư mục ở đường dẫn đơn giản, không dấu, ví dụ `C:\ADM_Labs`.

## Cấu trúc thư mục tham chiếu

```text
ADM_B26CHHT039_Lab01/
├── data/
│   └── raw/
│       └── hour.csv
├── reports/
│   └── lab1_environment.json
├── scripts/
│   ├── common.py
│   ├── lab1_smoke.py
│   ├── lab1_explore.py
│   ├── generate_data.py
│   ├── lab2_batch.py
│   ├── lab2_query.py
│   ├── lab2_stream.py
│   ├── lab3_clean.py
│   ├── lab3_validate.py
│   ├── lab4_models.py
│   ├── lab4_nn.py
│   └── lab4_temporal.py
├── requirements.txt
└── README.md
```

## Windows PowerShell (chạy tại thư mục có README)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
java -version
.\.venv\Scripts\python.exe scripts\lab1_smoke.py
.\.venv\Scripts\python.exe scripts\generate_data.py
.\.venv\Scripts\python.exe scripts\lab2_batch.py
.\.venv\Scripts\python.exe scripts\lab2_query.py
.\.venv\Scripts\python.exe scripts\lab2_stream.py
.\.venv\Scripts\python.exe scripts\lab3_clean.py
.\.venv\Scripts\python.exe scripts\lab3_validate.py
.\.venv\Scripts\python.exe scripts\lab4_models.py
.\.venv\Scripts\python.exe scripts\lab4_nn.py
.\.venv\Scripts\python.exe scripts\lab4_temporal.py
```

## Ubuntu

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/lab1_smoke.py
.venv/bin/python scripts/generate_data.py
.venv/bin/python scripts/lab2_batch.py
.venv/bin/python scripts/lab2_query.py
.venv/bin/python scripts/lab2_stream.py
.venv/bin/python scripts/lab3_clean.py
.venv/bin/python scripts/lab3_validate.py
.venv/bin/python scripts/lab4_models.py
.venv/bin/python scripts/lab4_nn.py
.venv/bin/python scripts/lab4_temporal.py
```

## Lưu ý cấu hình & xử lý lỗi

* Đối với Windows, cần cấu hình `JAVA_HOME` là thư mục JDK 17 (không phải `bin`). Khuyến nghị `java -version` và biến `JAVA_HOME` đều trỏ JDK 17; khởi động lại PowerShell sau khi thay đổi biến hệ thống.
* Nếu Windows phát sinh lỗi Hadoop native/`winutils`, thử chạy trong WSL2 Ubuntu; **KHÔNG** lấy `winutils.exe` từ nguồn không rõ xuất xứ.

## Ghi chú kết quả thực tế

* **Mã bài nộp:** `ADM_B26CHHT039_Lab01`
* **Ngày chạy / OS:** 26/12/2026 | Windows 10 Pro 64-bit (10.0, Build 19044) — Acer Aspire A715-42G
* **Phiên bản Python & Java:** Python 3.11.0 | OpenJDK 17.0.21.1 (Temurin-17.0.21.1+2) | PySpark 3.5.10
* **Kết quả `lab1_smoke.py`:** PASS — Spark 3.5.10, `local[2]`, 2 partitions, 10.000 rows, baseline 5 nhóm × 2.000 (`reports/lab1_environment.json`); đã kiểm chứng đối chiếu 10 nhóm × 1.000 và khôi phục về baseline.
* **Khảo sát `data/raw/hour.csv`:** PASS — 17.544 dòng, 17 cột, biến mục tiêu `cnt` (mean 143.0926, std 77.1616, min 1, max 388).