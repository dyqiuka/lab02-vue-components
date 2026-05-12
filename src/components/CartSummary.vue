<script setup>
import { computed } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    required: true,
    default: () => []
  }
})

const emit = defineEmits(['update-quantity'])

const totalQuantity = computed(() => props.items.reduce((sum, item) => sum + item.quantity, 0))
const totalPrice = computed(() => props.items.reduce((sum, item) => sum + (item.price * item.quantity), 0))

const formatPrice = (price) => new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(price)
</script>

<template>
  <div class="cart-summary">
    <h2>🛒 Tóm tắt giỏ hàng</h2>
    
    <div v-if="items.length === 0" class="empty-cart">
      Giỏ hàng của bạn đang trống.
    </div>
    
    <div v-else>
      <ul class="cart-list">
        <li v-for="item in items" :key="item.id" class="cart-item">
          <span>{{ item.name }} ({{ formatPrice(item.price) }})</span>
          <div class="quantity-controls">
            <button @click="emit('update-quantity', { id: item.id, action: 'decrease' })">-</button>
            <span class="qty">{{ item.quantity }}</span>
            <button @click="emit('update-quantity', { id: item.id, action: 'increase' })">+</button>
          </div>
        </li>
      </ul>
      <hr>
      <p>Tổng số sản phẩm: <strong>{{ totalQuantity }}</strong></p>
      <p>Tổng thành tiền: <strong class="total-price">{{ formatPrice(totalPrice) }}</strong></p>
    </div>
  </div>
</template>

<style scoped>
.cart-summary {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  border: 1px solid #e9ecef;
  margin-top: 20px;
}
.empty-cart {
  color: #6c757d;
  font-style: italic;
}
.cart-list {
  list-style: none;
  padding: 0;
  margin-bottom: 15px;
}
.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px dashed #ccc;
}
.quantity-controls button {
  width: 25px;
  height: 25px;
  cursor: pointer;
}
.qty {
  margin: 0 10px;
  font-weight: bold;
}
.total-price {
  color: #e74c3c;
  font-size: 1.25em;
}
</style>