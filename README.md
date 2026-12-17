# TutorMatch

**Đồ án: Phần mềm kết nối Gia sư và Học viên**

## Thông tin đồ án

- **Tác giả:** Yến Trang, Bảo Vy
- **Giảng viên hướng dẫn:** TS. Võ Đức Hoàng

## Giới thiệu

TutorMatch là phần mềm hỗ trợ kết nối gia sư với học viên, giúp học viên tìm kiếm gia sư phù hợp và thực hiện các thao tác đặt lịch học. Hệ thống đồng thời hỗ trợ gia sư quản lý thông tin cá nhân, lịch dạy và các yêu cầu học tập.

## Công nghệ sử dụng

- C++17
- Qt 6
- Qt Quick (QML)
- CMake

## Chức năng chính

- Đăng ký, đăng nhập và quản lý tài khoản.
- Quản lý thông tin học viên và gia sư.
- Tìm kiếm và lựa chọn gia sư.
- Đặt lịch học và quản lý lịch dạy.
- Quản lý các khóa học và lịch học.
- Đánh giá gia sư.
- Quản trị hệ thống.

## Cấu trúc dự án

Mã nguồn được tổ chức thành các thành phần chính:

- `include/`: Các tệp header C++ của chương trình.
- `src/`: Mã nguồn C++ của chương trình.
- `ui/qml/`: Giao diện người dùng QML.
- `tests/`: Các chương trình kiểm thử.
- `data/`: Dữ liệu phục vụ ứng dụng (bao gồm dữ liệu mẫu trong `data/seed/`).
- `CMakeLists.txt`: Cấu hình biên dịch dự án.

## Biên dịch và chạy chương trình

Mở dự án bằng Qt Creator, cấu hình bộ Qt phù hợp và thực hiện Build để biên dịch chương trình.

Có thể sử dụng CMake để cấu hình và biên dịch dự án từ dòng lệnh nếu môi trường đã cài đặt Qt và các công cụ cần thiết.

---

Đồ án được thực hiện trong khuôn khổ học tập.
