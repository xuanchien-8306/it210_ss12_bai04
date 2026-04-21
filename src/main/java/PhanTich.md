Phần 1 – Phân tích
Spring Boot quản lý cấu hình mặc định thông qua cơ chế:
1. Auto-configuration + Default Properties
   Spring Boot cung cấp sẵn giá trị mặc định (default) cho hầu hết cấu hình
   Các giá trị này được định nghĩa bên trong các class auto-config (spring-boot-autoconfigure)
   Ví dụ:
   server.port = 8080
   server.servlet.context-path = /
2. Cơ chế ghi đè (override)
   Thứ tự ưu tiên cấu hình (cao → thấp):
   Command line (--server.port=8081)
   application.properties / application.yml
   Environment variables
   Default của Spring Boot
→ chỉ cần khai báo trong application.properties là đủ để override
3. Tìm danh sách cấu hình ở đâu
Tài liệu chính thức Spring Boot:
Spring Boot Common Application Properties
-trong project: File metadata: META-INF/spring-configuration-metadata.json
IDE hỗ trợ: IntelliJ auto suggest khi gõ: server.