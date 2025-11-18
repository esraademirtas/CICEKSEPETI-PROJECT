<template>
  <div class="sepetim-container">
    <div class="page-title">Sepetim - {{ kullanici.ad || 'Misafir' }}</div>
    
    <div class="product-section">
      <div class="product-card" v-if="isProductInCart">
        <button class="remove-button" @click="removeFromCart" title="Sepetten Çıkar">×</button>
        <div class="product-image-container">
          <img v-if="urunData.resim" :src="urunData.resim" :alt="urunData.adi" class="product-image">
          <img v-else-if="productImageUrl" :src="productImageUrl" alt="Ürün resmi" class="product-image">
        </div>
        <div class="product-info">
          <div class="product-title">{{ urunData.adi || 'Çizgili Cam Vazoda 5 Pembe Gül ve Gardak Güller' }}</div>
          
          <div class="delivery-info">
            <div class="delivery-date">Teslimat Tarihi:</div>
            <div>{{ urunData.teslimatTarihi || '30 Ekim, Perşembe, 09:00 - 12:00' }}</div>
            <div class="free-delivery">Ücretsiz Teslimat</div>
            <div class="price">{{ formatPrice(productPrice) }} TL</div>
          </div>
        </div>
      </div>

      <div v-else class="product-card">
        <div class="product-info">
          <div style="text-align: center; padding: 40px; color: #666;">
            Sepetinizde ürün bulunmamaktadır.
          </div>
        </div>
      </div>

      <a href="#" class="back-link">Alışverişe geri dön</a>
    </div>
    
    <div class="order-summary">
      <div class="summary-title">Sipariş Özeti</div>
      
      <div class="summary-item-gray">
        <span>Ara Toplam ({{ isProductInCart ? cartItemCount : 0 }} Ürün)</span>
        <span>{{ formatPrice(subtotal) }} TL</span>
      </div>
      
      <div class="discount-section">
        <input type="text" class="discount-input" placeholder="Kupon Kodu" v-model="couponCode">
        <button class="apply-button" @click="applyCoupon">Kullan</button>
      </div>
      
      <div class="summary-item" v-if="discount > 0">
        <span>İndirim</span>
        <span>-{{ formatPrice(discount) }} TL</span>
      </div>
      
      <div class="total">
        <span>Toplam:</span>
        <span>{{ formatPrice(total) }} TL</span>
      </div>
      
      <button class="buy-button" @click="buyNow">Satın Al</button>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
  name: 'Sepetim',
  props: {
    urunData: {
      type: Object,
      default: () => ({
        adi: 'Çizgili Cam Vazoda 5 Pembe Gül ve Gardak Güller',
        fiyat: 1149.00,
        adet: 1,
        resim: '',
        teslimatTarihi: '30 Ekim, Perşembe, 09:00 - 12:00'
      })
    },
    kullanici: {
      type: Object,
      default: () => ({
        ad: '',
        email: ''
      })
    }
  },
  setup(props) {
    // ARTIK VERİLERİ PROP'LARDAN ALIYORUZ - HOCANIN İSTEDİĞİ GİBİ
    const productPrice = ref(props.urunData.fiyat)
    const cartItemCount = ref(props.urunData.adet)
    const productImageUrl = ref(props.urunData.resim)
    
    const couponCode = ref('')
    const discount = ref(0)
    const isProductInCart = ref(true)
    
    // Computed properties
    const subtotal = computed(() => {
      return isProductInCart.value ? productPrice.value * cartItemCount.value : 0
    })
    
    const total = computed(() => {
      return subtotal.value - discount.value
    })
    
    // Methods
    const formatPrice = (price) => {
      return price.toFixed(2).replace('.', ',')
    }
    
    const applyCoupon = () => {
      if (couponCode.value === 'INDIRIM10') {
        discount.value = subtotal.value * 0.1
        alert('Kupon kodu başarıyla uygulandı!')
      } else if (couponCode.value) {
        alert('Geçersiz kupon kodu!')
      }
    }
    
    const buyNow = () => {
      if (!isProductInCart.value) {
        alert('Sepetinizde ürün bulunmamaktadır!')
        return
      }
      alert('Satın alma işlemi başlatılıyor!')
    }
    
    const removeFromCart = () => {
      if (confirm('Bu ürünü sepetinizden çıkarmak istediğinizden emin misiniz?')) {
        isProductInCart.value = false
        alert('Ürün sepetinizden çıkarıldı!')
      }
    }
    
    return {
      productPrice,
      cartItemCount,
      productImageUrl,
      couponCode,
      discount,
      isProductInCart,
      subtotal,
      total,
      formatPrice,
      applyCoupon,
      buyNow,
      removeFromCart
    }
  }
}
</script>

<style scoped>
/* CSS KODU AYNI KALACAK */
.sepetim-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 30px;
  align-items: start;
}

.page-title {
  grid-column: 1;
  font-size: 18px;
  font-weight: 400;
  color: #333;
  margin-bottom: 15px;
  padding: 0;
}

.product-section {
  grid-column: 1;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.product-card {
  background: white;
  border-radius: 8px;
  padding: 25px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  gap: 20px;
  position: relative;
}

.remove-button {
  position: absolute;
  top: 15px;
  right: 15px;
  background: #ff4757;
  color: white;
  border: none;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}

.remove-button:hover {
  background: #ff3742;
}

.product-image-container {
  position: relative;
  flex-shrink: 0;
}

.product-image {
  width: 120px;
  height: 120px;
  border-radius: 8px;
  object-fit: cover;
}

.product-title {
  font-size: 16px;
  font-weight: 600;
  text-decoration: underline;
  margin-bottom: 15px;
  text-align: left;
}

.product-info {
  flex: 1;
}

.delivery-info {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #e0e0e0;
}

.delivery-date {
  font-weight: 600;
  margin-bottom: 8px;
}

.free-delivery {
  color: #4caf50;
  font-weight: 500;
  margin: 8px 0;
}

.price {
  font-size: 20px;
  font-weight: 600;
  margin-top: 15px;
}

.order-summary {
  background: white;
  border-radius: 8px;
  padding: 25px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 20px;
  grid-column: 2;
  grid-row: 1 / span 2;
}

.summary-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e0e0e0;
  text-align: center;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  padding: 5px 0;
}

.summary-item-gray {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  padding: 12px 15px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.discount-section {
  display: flex;
  margin: 20px 0;
}

.discount-input {
  flex: 1;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px 0 0 4px;
  font-size: 14px;
}

.apply-button {
  background: #ff9800;
  color: white;
  border: none;
  padding: 0 20px;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.3s;
}

.apply-button:hover {
  background: #f57c00;
}

.total {
  display: flex;
  justify-content: space-between;
  font-size: 20px;
  font-weight: 600;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
  margin-top: 15px;
}

.buy-button {
  background: #4caf50;
  color: white;
  border: none;
  padding: 15px 30px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 16px;
  width: 100%;
  margin-top: 20px;
  transition: background 0.3s;
}

.buy-button:hover {
  background: #45a049;
}

.back-link {
  color: #333;
  text-decoration: none;
  font-weight: 400;
  display: inline-block;
  margin-top: 15px;
}

.back-link:hover {
  text-decoration: underline;
}

/* Responsive */
@media (max-width: 768px) {
  .sepetim-container {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .order-summary {
    position: static;
    grid-column: 1;
    grid-row: auto;
  }
  
  .product-card {
    flex-direction: column;
  }
  
  .product-image {
    width: 100%;
    height: 200px;
  }
  
  .page-title {
    grid-column: 1;
  }
}
</style>