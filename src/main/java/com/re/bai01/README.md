# Bài tập 1 - Khởi tạo Hệ thống Quản lý Bệnh viện với Spring Boot

## 1. Tại sao `spring-boot-starter-web` được gọi là "Starter"?

`spring-boot-starter-web` được gọi là một **Starter Dependency** vì nó là một gói tổng hợp chứa sẵn nhiều thư viện cần thiết để phát triển ứng dụng Web bằng Spring Boot.

Thay vì phải tự thêm từng thư viện nhỏ lẻ, Spring Boot gom chúng lại thành một starter để giúp:

- Cấu hình nhanh hơn
- Giảm lỗi xung đột phiên bản
- Tiết kiệm thời gian setup
- Chạy được ngay

---

## 2. `spring-boot-starter-web` chứa những gì?

Khi thêm:

```gradle
implementation 'org.springframework.boot:spring-boot-starter-web'