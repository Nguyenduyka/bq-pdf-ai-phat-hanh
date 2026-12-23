# BQ PDF-AI – bộ cài phát hành

Kho này chỉ chứa bộ cài của phần mềm **BQ PDF-AI** (đọc, sửa, chuyển đổi PDF, OCR tiếng Việt). Tác giả: Nguyễn Duy Ka.

## Tải về

Vào [bản phát hành mới nhất](https://github.com/Nguyenduyka/bq-pdf-ai-phat-hanh/releases/latest), tải tệp `BQ.PDF-AI.<phiên bản>.-.Cai.dat.exe`. Một bộ cài dùng chung cho Windows 7, 8, 10, 11 (32 và 64-bit).

## Kiểm tra tệp trước khi chạy

Bộ cài **chưa có chữ ký số**, nên Windows có thể hiện cảnh báo "Windows protected your PC" hoặc "Unknown publisher". Hãy đối chiếu mã SHA-256 với mã ghi ở trang phát hành:

```
certutil -hashfile "BQ.PDF-AI.<phiên bản>.-.Cai.dat.exe" SHA256
```

Mã khác thì không chạy tệp và tải lại.

## Cập nhật trong ứng dụng

Từ bản 0.9.58, ứng dụng tìm bản mới tại đây khi bạn bấm **Kiểm tra cập nhật**. Ứng dụng tải bộ cài khi bạn đồng ý, đối chiếu mã SHA-256 và không tự chạy bộ cài.

Giấy phép của các thành phần bên thứ ba nằm trong tệp `GIAY PHEP BEN THU BA.txt` ở thư mục cài đặt.
