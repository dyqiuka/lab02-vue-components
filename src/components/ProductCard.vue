<script setup>
// 1. Nhận dữ liệu từ component cha (App.vue) truyền xuống
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

// 2. Khai báo các sự kiện có thể gửi lên component cha
const emit = defineEmits(['add-to-cart'])

// 3. Hàm xử lý khi người dùng bấm nút
const handleAdd = () => {
  // Gửi sự kiện 'add-to-cart' kèm theo dữ liệu là toàn bộ object product
  emit('add-to-cart', props.product)
}

// Hàm format giá tiền sang VNĐ
const formatPrice = (price) => {
  return new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(price)
}
</script>

<template>
  <div class="product-card" :class="{ 'out-of-stock': !product.inStock }">
    <h3>{{ product.name }}</h3>
    <p class="price">Giá: {{ formatPrice(product.price) }}</p>
    <p class="status">Trạng thái: {{ product.inStock ? 'Còn hàng' : 'Hết hàng' }}</p>
    
    <button 
      :disabled="!product.inStock" 
      @click="handleAdd"
    >
      Thêm vào giỏ
    </button>
  </div>
</template>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 16px;
  margin-bottom: 12px;
  border-radius: 8px;
  transition: box-shadow 0.3s;
}
.product-card:hover {
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}
.out-of-stock {
  opacity: 0.5;
  background-color: #f5f5f5;
}
.price {
  color: #e74c3c;
  font-weight: bold;
}
</style>