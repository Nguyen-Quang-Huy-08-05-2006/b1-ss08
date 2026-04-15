# BÀI 1 – PHÂN TÍCH & SỬA LỖI VALIDATION

## 1. Nguyên nhân lỗi

### Lỗi 1: Lọt khoảng trắng vào DB

* Sử dụng @NotNull chỉ kiểm tra null
* Không kiểm tra chuỗi rỗng hoặc chỉ chứa khoảng trắng
* Ví dụ: "   " vẫn hợp lệ

---

### Lỗi 2: Không chặn request từ Postman

* Controller không dùng @Valid
* Validation không được kích hoạt
* Request sai vẫn đi vào hệ thống → có thể gây lỗi 500

---

## 2. Giải pháp

* Thay @NotNull → @NotBlank
* Thêm @Valid vào Controller
* Dùng @RestControllerAdvice để bắt lỗi

---

## 3. Kết quả

* Không cho phép nhập khoảng trắng
* Chặn request sai từ Postman
* Không còn lỗi 500
