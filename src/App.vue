<script setup>
import { ref, computed } from 'vue'
import ProductCard from './components/ProductCard.vue'
import CartSummary from './components/CartSummary.vue'


const products = ref([
  { id: 1, name: 'Bàn phím cơ', price: 850000, inStock: true },
  { id: 2, name: 'Chuột không dây', price: 320000, inStock: true },
  { id: 3, name: 'Tai nghe gaming', price: 650000, inStock: false },
  { id: 4, name: 'Màn hình 24 inch', price: 2500000, inStock: true }
])

const cartItems = ref([])
const searchQuery = ref('')
const filterStock = ref('all')
const sortPrice = ref('default')

const displayedProducts = computed(() => {
  let result = products.value.filter(p => 
    p.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )

  if (filterStock.value === 'inStock') {
    result = result.filter(p => p.inStock)
  } else if (filterStock.value === 'outOfStock') {
    result = result.filter(p => !p.inStock)
  }

  if (sortPrice.value === 'asc') {
    result.sort((a, b) => a.price - b.price)
  } else if (sortPrice.value === 'desc') {
    result.sort((a, b) => b.price - a.price)
  }

  return result
})

const handleAddToCart = (product) => {
  const existingItem = cartItems.value.find(item => item.id === product.id)
  if (existingItem) {
    existingItem.quantity++
  } else {
    cartItems.value.push({ ...product, quantity: 1 })
  }
}

const handleUpdateQuantity = ({ id, action }) => {
  const item = cartItems.value.find(item => item.id === id)
  if (item) {
    if (action === 'increase') {
      item.quantity++
    } else if (action === 'decrease') {
      item.quantity--
      if (item.quantity === 0) {
        cartItems.value = cartItems.value.filter(i => i.id !== id)
      }
    }
  }
}
</script>

<template>
  <div class="app-container">
    <h1>Cửa hàng phụ kiện IT  {{ devName }}</h1>
    <hr>
    
    <div class="controls-panel">
      <input 
        v-model="searchQuery" 
        type="text" 
        placeholder="Tìm kiếm sản phẩm..." 
        class="search-box"
      />
      
      <select v-model="filterStock">
        <option value="all">Tất cả trạng thái</option>
        <option value="inStock">Chỉ còn hàng</option>
        <option value="outOfStock">Chỉ hết hàng</option>
      </select>
      
      <select v-model="sortPrice">
        <option value="default">Sắp xếp mặc định</option>
        <option value="asc">Giá tăng dần</option>
        <option value="desc">Giá giảm dần</option>
      </select>
    </div>

    <div class="product-list">
      <ProductCard 
        v-for="product in displayedProducts" 
        :key="product.id" 
        :product="product" 
        @add-to-cart="handleAddToCart" 
      />
    </div>

    <CartSummary 
      :items="cartItems" 
      @update-quantity="handleUpdateQuantity" 
    />
  </div>
</template>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: sans-serif;
}
.controls-panel {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}
.search-box {
  flex-grow: 1;
  padding: 8px;
  border-radius: 4px;
  border: 1px solid #ccc;
}
select {
  padding: 8px;
  border-radius: 4px;
  border: 1px solid #ccc;
}
.product-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}
</style>