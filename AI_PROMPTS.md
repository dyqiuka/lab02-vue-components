# AI_PROMPTS.md — Lab 02 (Bùi Khương Duy)

## Prompt 1: Setup project & App.vue
* **Mục tiêu:** Tạo khung dự án và đổ dữ liệu mẫu.
* **Prompt:** "Tạo scaffold App.vue có mảng products dùng ref (id, name, price, inStock). Xóa CSS mặc định của Vite."
* [cite_start]**AI hỗ trợ:** Code khởi tạo `ref([])`, cấu trúc `<script setup>` và `<template>` cơ bản. [cite: 63]
* **Ghi chú tự làm:** Lúc đầu chạy bị lỗi giao diện cũ do mở nhầm Folder project bài trước trong VS Code. [cite_start]Đã mở lại đúng folder `lab02-vue-components` và server nhận code mới ngay. [cite: 32]
* [cite_start]**Bài học:** Dùng `ref` để Vue tự theo dõi biến và cập nhật UI khi data thay đổi. [cite: 16, 24]

## Prompt 2: Tách Component & Luồng dữ liệu
* **Mục tiêu:** Chia nhỏ giao diện sang ProductCard.vue và xử lý logic thêm vào giỏ.
* **Prompt:** "Viết component ProductCard.vue nhận props product, hiển thị giá VNĐ, có nút Add to Cart (disable nếu hết hàng) và emit sự kiện."
* [cite_start]**AI hỗ trợ:** Code `defineProps`, `defineEmits` và hàm format tiền tệ. [cite: 64, 77]
* **Ghi chú tự làm:** Tự viết hàm `handleAddToCart` ở `App.vue` để check sản phẩm trùng thì tăng `quantity`, chưa có thì mới push mới. [cite_start]Tự làm thêm bài mở rộng: Tìm kiếm sản phẩm bằng `computed`. [cite: 66, 67]
* [cite_start]**Bài học:** Props là để nhận data (chỉ đọc), Emit là để gửi yêu cầu lên cho Cha xử lý. 

## Debug log: Lỗi không nhận Event
* [cite_start]**Vấn đề:** Bấm "Thêm vào giỏ" nhưng giỏ hàng không nhảy số. [cite: 63]
* [cite_start]**Triệu chứng:** App không báo lỗi đỏ nhưng Console (F12) hiện cảnh báo: `[Vue warn]: Component emitted event "add-to-car"...`. [cite: 21, 48]
* **Nguyên nhân:** Do gõ nhầm tên event lúc emit (`add-to-car`) khác với tên event Cha đang nghe (`add-to-cart`).
* **Cách sửa:** Sửa lại đúng `add-to-cart` ở cả 2 bên.
* [cite_start]**Bài học:** Vue 3 có thể tự hiểu camelCase sang kebab-case nhưng tốt nhất luôn dùng `kebab-case` (chữ thường có dấu gạch) cho ổn định. 



## Trả lời câu hỏi hiểu code
1. **Bỏ `:key="product.id"`:** Vue sẽ báo warning. [cite_start]Nếu danh sách thay đổi, Vue không biết chính xác thẻ nào cần vẽ lại, dễ gây lỗi render sai data. [cite: 30]
2. [cite_start]**Bỏ `:product="product"`:** Component con sẽ không có dữ liệu để hiển thị, biến `product` bị `undefined` làm app bị lỗi crash. 
3. [cite_start]**Bỏ `@add-to-cart="..."`:** Con bắn sự kiện lên nhưng Cha không nghe, hàm xử lý giỏ hàng sẽ không bao giờ chạy. 

**Ảnh minh chứng lỗi Console:**
![Lỗi Event Binding](picture/anh07.png)