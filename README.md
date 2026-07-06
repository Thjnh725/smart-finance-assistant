# Smart Finance Assistant - Trợ Lý Quản Lý Tài Chính Thông Minh Tích Hợp AI

Smart Finance Assistant là một ứng dụng di động cá nhân giúp tự động hóa việc theo dõi và quản lý chi tiêu hàng ngày. Thay vì phải nhập tay các giao dịch một cách thủ công, người dùng chỉ cần chụp ảnh hóa đơn bán lẻ, hệ thống backend sử dụng AI sẽ tự động trích xuất thông tin chi tiết và cập nhật trực tiếp vào biểu đồ tài chính theo thời gian thực.

Sản phẩm được thiết kế hướng tới khả năng xử lý bất đồng bộ, tối ưu hiệu năng hệ thống và sẵn sàng deploy thực tế.

---

## 🚀 Tính Năng Cốt Lõi

- **Quản lý giao dịch (CRUD):** Thêm, sửa, xóa các khoản thu chi, phân loại danh mục thông minh (Ăn uống, Di chuyển, Mua sắm...).
- **Trích xuất hóa đơn bằng AI (Smart OCR):** Chụp ảnh hóa đơn, hệ thống tự động nhận diện Tên cửa hàng, Ngày giờ, Tổng tiền và các mặt hàng để tạo giao dịch tự động.
- **Xử lý tác vụ ngầm (Asynchronous Background Jobs):** Áp dụng kiến trúc bất đồng bộ, giải phóng giao diện người dùng (Client) ngay sau khi upload ảnh và xử lý gọi AI API ở ngầm (Server).
- **Thống kê trực quan:** Biểu đồ phân tích hành vi tiêu dùng trực quan giúp người dùng theo dõi dòng tiền dễ dàng.
- **Offline Mode & Sync:** Hỗ trợ lưu trữ dữ liệu cục bộ dưới thiết bị khi mất mạng và tự động đồng bộ khi có kết nối trở lại.

---

## 🛠️ Tech Stack (Công Nghệ Sử Dụng)

### Mobile App (Client)
- **Framework:** Flutter
- **State Management:** BLoC / Provider
- **Local Database:** SQLite (Isar / sqflite)

### Backend Server
- **Framework:** ASP.NET Core Web API (.NET 8/9)
- **Architecture:** Clean Architecture / Dependency Injection
- **Database:** PostgreSQL (Hosted trên Supabase / Neon)
- **Caching & Background Jobs:** Redis & Hangfire / HostedService
- **AI Integration:** Google Gemini API (hoặc OpenAI API)
- **DevOps:** Docker, Docker Compose

---

## 🏗️ Kiến Trúc Hệ Thống (System Architecture)
