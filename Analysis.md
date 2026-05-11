# PHẦN 1 - PHÂN TÍCH

## 1. Vì sao trong Spring Boot thường không cần ghi rõ version?

Trong Spring Boot, khi thêm các thư viện thuộc hệ sinh thái Spring như:

- Spring Web
- Spring Validation
- Spring Data JPA
- Spring Security

chúng ta thường không cần khai báo số phiên bản (`version`) vì Spring Boot đã tự quản lý dependency thông qua:

```gradle
spring-boot-dependencies