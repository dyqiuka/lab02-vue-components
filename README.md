# Lab 02 — Vue Component, Props, Emit và Event Handling

## 👤 Thông tin sinh viên
| Hạng mục | Chi tiết |
|---|---|
| **Họ tên** | Bùi Khương Duy |
| **MSSV** | 1771020212 |
| **Khoa** | Công nghệ thông tin - Đại học Đại Nam |
| **Ngày nộp** | 12/05/2026 |

## 🚀 Cách chạy dự án
Để khởi động dự án trên máy cục bộ, bạn hãy thực hiện các lệnh sau trong terminal:

```bash
# Cài đặt các thư viện cần thiết
npm install

# Chạy dự án ở chế độ phát triển
npm run dev

Sau đó, truy cập vào địa chỉ: http://localhost:5173

🛠 Chức năng & Kỹ thuật đã triển khai
1. Chức năng cốt lõi (Hoàn thành 100%)
Danh sách sản phẩm: Hiển thị danh sách từ mảng dữ liệu reactive bằng v-for.

Component hóa: Tách biệt giao diện thành ProductCard (hiển thị SP) và CartSummary (tổng hợp giỏ hàng).

Giao tiếp Component: Sử dụng props để truyền dữ liệu xuống và emit để gửi sự kiện thêm hàng/cập nhật số lượng ngược lên component cha.

Xử lý trạng thái hàng hóa: Tự động vô hiệu hóa (disable) nút "Thêm vào giỏ" và làm mờ các sản phẩm đã hết hàng.

2. Chức năng nâng cao (Mức Giỏi)
Giỏ hàng chi tiết: Cho phép xem danh sách các món đã chọn, tăng/giảm số lượng trực tiếp hoặc xóa khỏi giỏ khi số lượng về 0.

Tìm kiếm thời gian thực: Lọc danh sách sản phẩm theo tên ngay khi người dùng gõ phím.

Bộ lọc thông minh: Lọc sản phẩm theo trạng thái (Còn hàng / Hết hàng).

Sắp xếp giá: Tùy chọn sắp xếp sản phẩm theo giá tăng dần hoặc giảm dần.

Tối ưu hiệu năng: Sử dụng computed để xử lý logic tìm kiếm, lọc và tính tổng tiền giỏ hàng, giúp ứng dụng chạy mượt mà.

📝 Phân bổ công việc

AI hỗ trợ: Tạo cấu trúc project Vite ban đầu, gợi ý khung (scaffold) cơ bản cho các component.
Sinh viên thực hiện: Viết toàn bộ logic tìm kiếm/lọc/sắp xếp; xử lý hàm cập nhật số lượng giỏ hàng nâng cao; thực hiện debug lỗi event binding; hoàn thiện giao diện CSS.

🐞 Nhật ký Debug
Trong quá trình làm, em đã thử nghiệm lỗi cố tình bằng cách đổi tên sự kiện phát ra từ con thành add-to-car trong khi cha lắng nghe add-to-cart. Kết quả là ứng dụng bị "đóng băng" logic thêm hàng và xuất hiện cảnh báo lỗi trong Console của trình duyệt. Qua đó, em đã hiểu rõ tầm quan trọng của việc đồng nhất tên sự kiện và quy tắc đặt tên kebab-case trong Vue.

🖼 Minh chứng kết quả
### 1. Giao diện tổng quan và Giỏ hàng
![Tổng quan dự án](picture/anh01.png)

### 2. Chức năng Tìm kiếm & Lọc sản phẩm
![Chức năng Tìm kiếm](picture/anh02.png)
![Chức năng Lọc hàng hết](picture/anh03.png)
![Chức năng lọc giá tăng dần](picture/anh05.png)
![Chức năng lọc giá giảm dần](picture/anh06.png)

### 3. Debug lỗi cố tình



Dự án được phát triển bởi Bùi Khương Duy - Sinh viên năm cuối IT, Đại học Đại Nam.