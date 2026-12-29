# Nhận dạng và soát lỗi chữ công văn tiếng Việt

Đề tài học phần **Học máy nâng cao**: nhận dạng và hiệu chỉnh văn bản hành chính tiếng Việt bằng học chuyển giao và mô hình ngôn ngữ thống kê. Hai mô hình được đưa vào một hệ thống quản lý công văn chạy được.

- **Nhận dạng chữ:** PaddleOCR (DB) tìm dòng chữ, VietOCR đã tinh chỉnh đọc từng dòng.
- **Soát chính tả:** mô hình kênh nhiễu kết hợp bigram âm tiết, chạy ngay trong trình duyệt.
- **Người dùng quyết định:** hệ thống chỉ đánh dấu và gợi ý, không tự sửa.

![Luồng suy diễn](so_do/Hinh_3_21.png)

## Kết quả

Tập kiểm tra độc lập A: 12 văn bản ban hành sau khi dựng xong kho chữ huấn luyện, 1.816 dòng, 112.362 ký tự.

| Mô hình | Lỗi ký tự | CER | Khoảng tin cậy 95% | Dòng đúng hoàn toàn |
|---|---|---|---|---|
| VietOCR nền | 541 | 0,481% | [0,361; 0,604] | 82,9% |
| Tinh chỉnh lần 1 | 121 | 0,108% | [0,080; 0,147] | 95,9% |
| **Tinh chỉnh lần 2** | **83** | **0,074%** | [0,043; 0,114] | **97,0%** |

So với công cụ khác trên cùng 1.814 ảnh dòng:

| Bộ nhận dạng | CER | Dòng đúng hoàn toàn |
|---|---|---|
| Tesseract 5 | 0,838% | 69,2% |
| EasyOCR 1.7.2 | 1,085% | 60,9% |
| VietOCR nền | 0,449% | 83,2% |
| VietOCR lần 2 | 0,077% | 97,0% |

F1 phát hiện lỗi của bộ soát chính tả (đo bằng mô hình học từ kho chữ đã loại các văn bản đánh giá):

| Dữ liệu | Từ sai | Chỉ luật và từ điển | Thêm bigram |
|---|---|---|---|
| Lỗi mô phỏng | 4.062 | 0,866 | 0,942 |
| Tập A, đầu ra VietOCR nền | 167 | 0,293 | 0,732 |
| Tập A, đầu ra VietOCR lần 2 | 28 | 0,399 | 0,415 |

**Vì sao không để máy tự sửa:** trên đầu ra của mô hình lần 2, áp dụng mọi gợi ý sửa đúng 25 từ nhưng làm hỏng 70 từ vốn đúng, khiến CER tăng từ 0,074% lên 0,141%.

## Phương pháp

| Bước | Sơ đồ |
|---|---|
| Chuẩn bị dữ liệu | [Luồng dữ liệu](so_do/Hinh_3_1.png) |
| Kiến trúc VietOCR | [Mạng tích chập, bộ mã hoá, bộ giải mã](so_do/Hinh_2_2.png) |
| Huấn luyện | [Quy trình huấn luyện và chọn trọng số](so_do/Hinh_3_4.png) |
| Soát chính tả | [Ba lớp kiểm tra](so_do/Hinh_3_6.png) |

Sơ đồ có kèm tệp `.drawio` trong [so_do/](so_do/), mở được bằng [draw.io](https://app.diagrams.net).

## Cấu trúc kho

| Thư mục | Nội dung |
|---|---|
| [training/](training/README.md) | Sinh dữ liệu, tinh chỉnh VietOCR, đánh giá CER/WER |
| [training/chinh_ta/](training/chinh_ta/README.md) | Huấn luyện mô hình soát chính tả |
| [training/tap_doc_lap/](training/tap_doc_lap/README.md) | Danh mục và kết quả của tập kiểm tra độc lập |
| [bao_cao_hoc_may_nang_cao/](bao_cao_hoc_may_nang_cao/DU_LIEU.md) | Hồ sơ thực nghiệm: giao thức, bảng số, biểu đồ, dự đoán từng dòng |
| [services/ocr-service/](services/ocr-service) | Dịch vụ OCR (FastAPI) |
| [services/api/](services/api) | API và chữ ký số (Node.js) |
| [src/](src) | Giao diện web (React, TypeScript); mã soát chính tả ở [kiemTraChinhTa.ts](src/app/services/kiemTraChinhTa.ts) |
| [database/](database/README.md) | Lược đồ PostgreSQL |

## Chạy thử

Cần Docker và Node.js.

| Hệ điều hành | Lệnh |
|---|---|
| Windows | bấm đúp `run.bat` |
| Linux, macOS | `./run.sh` |

Kịch bản tự tạo `.env`, dựng cơ sở dữ liệu và API, rồi mở giao diện. Trang đăng nhập có sẵn tài khoản trình diễn. Hướng dẫn đầy đủ ở [HE_THONG_QUAN_LY_CONG_VAN.md](HE_THONG_QUAN_LY_CONG_VAN.md).

Mật khẩu trong kho (như `admin123`) chỉ dùng để chạy thử trên máy cá nhân. Hãy đổi chúng và `JWT_SECRET` trước khi triển khai thật.

## Hạn chế

- **Trọng số đã tinh chỉnh không có trong kho** vì nặng khoảng 150 MB. Không có tệp này, dịch vụ OCR dùng VietOCR nền, nên kết quả sẽ kém hơn các số của lần 2 ở trên.
- CER 0,074% tính trên các dòng đã ghép được nhãn, không phải tỉ lệ lỗi của cả trang.
- Dịch vụ OCR mặc định bật beam search và cắt đoạn dòng dài, khác với cấu hình đã đo. Thực nghiệm cho thấy cắt đoạn làm mô hình lần 2 kém đi.
- Tập A chỉ gồm văn bản quy phạm in máy của 6 cơ quan trung ương, chưa đại diện cho công văn địa phương hay chữ viết tay.
- 562 ảnh huấn luyện bị hỏng do lỗi xoay trang, và kho chữ có chứa nội dung của tập phát triển. Vì vậy chỉ tập A được dùng để kết luận.
- Mô hình chính tả kèm trong kho được học từ toàn bộ kho chữ, nên đo trên các tập ở đây sẽ cho kết quả lạc quan hơn bảng trên.
- Kiểm thử đơn vị chạy tự động. Bộ kiểm thử đầu-cuối đang có một số bài không đạt trên GitHub Actions, nên được để chạy thủ công.

## Nguồn sử dụng

Các thư viện và mô hình có sẵn được ghi ở [ATTRIBUTIONS.md](ATTRIBUTIONS.md). Văn bản dùng làm dữ liệu là văn bản quy phạm do cơ quan nhà nước công bố.
