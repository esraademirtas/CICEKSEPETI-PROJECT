<template>
  <div class="sepetim-container">
    <div class="page-title">Sepetim</div>
    
    <div class="content-wrapper">
      <div class="product-section">
        <div class="product-card" v-if="cartItems.length > 0">
          <div v-for="item in cartItems" :key="item.id" class="cart-item-wrapper">
            <button class="remove-button" @click="removeFromCart(item.id)" title="Sepetten Çıkar">×</button>
            <div class="product-image-container">
              <img v-if="item.imageUrl" :src="item.imageUrl" :alt="item.title" class="product-image">
            </div>
            <div class="product-info">
              <div class="product-title">{{ item.title }}</div>
              
              <div class="delivery-info">
                <div class="delivery-row">
                  <span class="delivery-label">Teslimat Tarihi:</span>
                  <span class="delivery-value">{{ item.deliveryDate }}</span>
                </div>
                <div class="delivery-row">
                  <span class="delivery-label">Teslimat:</span>
                  <span class="free-delivery">{{ item.deliveryType }}</span>
                </div>
                <div class="price-row">
                  <span class="price-label">Fiyat:</span>
                  <span class="price">{{ formatPrice(item.price) }} TL</span>
                </div>
                <div class="quantity-row" v-if="showQuantityControls">
                  <span class="quantity-label">Adet:</span>
                  <div class="quantity-controls">
                    <button @click="decreaseQuantity(item.id)">-</button>
                    <span>{{ item.quantity }}</span>
                    <button @click="increaseQuantity(item.id)">+</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="empty-cart">
          <div class="empty-cart-content">
            <i class="fas fa-shopping-cart empty-cart-icon"></i>
            <div class="empty-cart-text">Sepetinizde ürün bulunmamaktadır.</div>
          </div>
        </div>

        <a href="#" class="back-link">
          <i class="fas fa-arrow-left"></i>
          Alışverişe geri dön
        </a>
      </div>
      
      <div class="order-summary">
        <button class="buy-button top-button" @click="buyNow" :disabled="cartItems.length === 0">
          <i class="fas fa-lock"></i>
          SATIN AL
        </button>
        
        <div class="summary-title">Sipariş Özeti</div>
        
        <div class="summary-content">
          <div class="summary-item">
            <span class="summary-label">Ara Toplam ({{ cartItemCount }} Ürün)</span>
            <span class="summary-value">{{ formatPrice(subtotal) }} TL</span>
          </div>
          
          <div class="coupon-section">
            <div class="coupon-header">
              <span class="coupon-status" v-if="discount > 0">- {{ formatPrice(discount) }} TL İndirim</span>
            </div>
            <div class="discount-input-group">
              <input 
                type="text" 
                class="discount-input" 
                placeholder="Kodu girin" 
                v-model="couponCode"
              >
              <button class="apply-button" @click="applyCoupon">Kullan</button>
            </div>
          </div>
          
          <div class="total-section">
            <span class="total-label">Toplam:</span>
            <span class="total-value">{{ formatPrice(total) }} TL</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  cartItems: {
    type: Array,
    default: () => []  // Boş array
  },
  showQuantityControls: {
    type: Boolean,
    default: true
  },
  availableCoupons: {
    type: Array,
    default: () => []
  },
  discountRate: {
    type: Number,
    default: 0
  }
})

const emit = defineEmits(['update-cart', 'remove-item', 'checkout', 'apply-coupon'])
const couponCode = ref('')
const discount = ref(0)

const cartItemCount = computed(() => {
  return props.cartItems.reduce((total, item) => total + item.quantity, 0)
})

const subtotal = computed(() => {
  return props.cartItems.reduce((total, item) => {
    return total + (item.price * item.quantity)
  }, 0)
})

const total = computed(() => {
  return subtotal.value - discount.value
})

const formatPrice = (price) => {
  return price.toFixed(2).replace('.', ',')
}

const applyCoupon = () => {
  if (couponCode.value.trim() === '') {
    alert('Lütfen bir kupon kodu girin!')
    return
  }
  
  // Business logic app.vue'ye taşınsın
  emit('apply-coupon', {
    code: couponCode.value,
    subtotal: subtotal.value
  })
}

const buyNow = () => {
  if (props.cartItems.length === 0) {
    alert('Sepetinizde ürün bulunmamaktadır!')
    return
  }
  
  emit('checkout', {
    items: props.cartItems,
    subtotal: subtotal.value,
    discount: discount.value,
    total: total.value,
    couponCode: couponCode.value
  })
}

const removeFromCart = (itemId) => {
  if (confirm('Bu ürünü sepetinizden çıkarmak istediğinizden emin misiniz?')) {
    emit('remove-item', itemId)
    discount.value = 0
    couponCode.value = ''
  }
}

const increaseQuantity = (itemId) => {
  const item = props.cartItems.find(item => item.id === itemId)
  if (item) {
    emit('update-cart', {
      itemId,
      quantity: item.quantity + 1
    })
  }
}

const decreaseQuantity = (itemId) => {
  const item = props.cartItems.find(item => item.id === itemId)
  if (item && item.quantity > 1) {
    emit('update-cart', {
      itemId,
      quantity: item.quantity - 1
    })
  }
}

// Discount'ı dışarıdan almak için
const setDiscount = (amount) => {
  discount.value = amount
}

// Dışarıya expose edelim app.vue kontrol edebilsin
defineExpose({
  setDiscount
})
</script>

<style scoped>
.sepetim-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f8f9fa;
  min-height: 100vh;
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid #e9ecef;
}

.content-wrapper {
  display: grid;
  grid-template-columns: 1fr 350px;
  gap: 25px;
  align-items: start;
}

.product-section {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.product-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  border: 1px solid #e9ecef;
}

.cart-item-wrapper {
  display: flex;
  gap: 20px;
  position: relative;
}

.remove-button {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #dc3545;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
}

.product-image {
  width: 120px;
  height: 120px;
  border-radius: 10px;
  object-fit: cover;
}

.product-info {
  flex: 1;
}

.product-title {
  font-size: 17px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 10px;
}

.delivery-info {
  border-top: 1px solid #e9ecef;
  padding-top: 12px;
}

.delivery-row, .price-row, .quantity-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 8px;
}

.delivery-label, .price-label, .quantity-label {
  font-weight: 600;
  color: #000000;
  min-width: 110px;
}

.delivery-value, .price-value, .quantity-value {
  color: #000000;
}

.free-delivery {
  color: #000000;
  font-weight: 500;
}

.price {
  font-size: 20px;
  font-weight: 700;
  color: #000000;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.quantity-controls button {
  width: 30px;
  height: 30px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
}

.quantity-count {
  color: #000000 !important;
  font-weight: 700;
  min-width: 30px;
  text-align: center;
  font-size: 16px;
}

.empty-cart {
  background: white;
  border-radius: 12px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  border: 1px solid #e9ecef;
}

.empty-cart-icon {
  font-size: 48px;
  color: #000000;
  margin-bottom: 15px;
}

.order-summary {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  border: 1px solid #e9ecef;
  position: sticky;
  top: 20px;
}

.buy-button {
  background: #28a745;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  width: 100%;
  margin-bottom: 15px;
}

.summary-title {
  font-size: 16px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 15px;
  text-align: center;
}

.summary-content {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #000000;
}

.coupon-section {
  background: #f8f9fa;
  border-radius: 6px;
  padding: 12px;
  border: 1px solid #e9ecef;
  margin: 10px 0;
  color: #000000;
}

.discount-input-group {
  display: flex;
  gap: 8px;
  margin-top: 8px;
}

.discount-input {
  flex: 1;
  padding: 8px;
  border: 1px solid #e9ecef;
  border-radius: 4px;
}

.apply-button {
  background: #ff9800;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}

.total-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
  margin: 10px 0;
  color: #000000;
}

.total-value {
  font-size: 18px;
  font-weight: 700;
  color: #000000;
}

.back-link {
  color: #000000;
  text-decoration: underline;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 0;
  border: none;
  border-radius: 0;
  margin-top: 10px;
  background: transparent;
}

@media (max-width: 768px) {
  .content-wrapper {
    grid-template-columns: 1fr;
  }
  
  .cart-item-wrapper {
    flex-direction: column;
    text-align: center;
  }
  
  .product-image {
    width: 100%;
    max-width: 200px;
    height: 150px;
  }
}

@media (max-width: 480px) {
  .sepetim-container {
    padding: 15px 10px;
  }
}
</style>