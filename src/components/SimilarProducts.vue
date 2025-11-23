<template>
  <div class="container">
    <div class="similar-products">
      <h2 class="section-title">{{ title }}</h2>
      <div 
        class="products-grid" 
        :style="{ gridTemplateColumns: `repeat(${columns}, 1fr)` }"
      >
        <div 
          v-for="(product, index) in products" 
          :key="getProductKey(product, index)"
          class="product-card"
          @click="handleProductClick(product)"
          role="button"
          tabindex="0"
          @keyup.enter="handleProductClick(product)"
        >
          <img 
            :src="product.imageUrl" 
            :alt="product.name" 
            class="product-image"
            loading="lazy"
          >
          <div class="product-category">{{ product.category }}</div>
          <div class="product-name">{{ product.name }}</div>
          <div class="product-price">
            <span class="current-price">{{ product.price }}</span>
            <div class="installment">{{ product.installment }}</div>
          </div>
        </div>
      </div>
      
      <!-- Boş state -->
      <div v-if="products.length === 0" class="empty-state">
        <i class="fas fa-search empty-icon"></i>
        <p class="empty-text">Gösterilecek ürün bulunamadı</p>
      </div>
    </div>
  </div>
</template>

<script setup>

const props = defineProps({
  title: {
    type: String,
    default: "İlginizi Çekebilecek Benzer Seçenekler"
  },
  products: {
    type: Array,
    default: () => [],  // veri App.vue'den gelmeli
    validator: (value) => {
      // Data validation
      return Array.isArray(value) && value.every(item => 
        item.id && item.name && item.price && item.imageUrl
      )
    }
  },
  columns: {
    type: Number,
    default: 7,
    validator: (value) => value > 0 && value <= 10  //Validation
  }
})

const emit = defineEmits(['product-click'])

// COMPUTED (Gerekirse eklenebilir)
// const visibleProducts = computed(() => props.products.slice(0, 20))

const getProductKey = (product, index) => {
  return product.id || `product-${index}`
}

const handleProductClick = (product) => {
  if (!product?.id) {
    console.warn('Geçersiz ürün seçildi:', product)
    return
  }
  
  // UI feedback
  alert(`${product.name}\n${product.price}\n\nÜrün detay sayfasına yönlendiriliyorsunuz...`)
  
  //business logic App.vue'de
  emit('product-click', product)
}

//  Lifecycle hooks
// onMounted(() => {
//   console.log('SimilarProducts mounted')
// })
</script>

<style scoped>
.similar-products {
    background: white;
    border-radius: 12px;
    padding: 25px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    margin: 30px auto 0;
    max-width: 1400px;
}

.section-title {
    font-size: 24px;
    font-weight: 600;
    color: #2c3e50;
    margin-bottom: 25px;
    padding-bottom: 15px;
    border-bottom: 2px solid #e9ecef;
    text-align: center;
}

.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 15px;
}

.product-card {
    background: #fff;
    border: 1px solid #e9ecef;
    border-radius: 10px;
    padding: 12px;
    cursor: pointer;
    min-height: 280px;
    display: flex;
    flex-direction: column;
    transition: all 0.3s ease;
}

.product-card:hover {
    transform: translateY(-2px);
    border-color: #007bff;
    box-shadow: 0 6px 20px rgba(0, 123, 255, 0.15);
}

.product-image {
    width: 100%;
    height: 120px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 8px;
    background: #f8f9fa;
}

.product-category {
    color: #28a745;
    font-size: 10px;
    font-weight: 600;
    margin-bottom: 4px;
    text-transform: uppercase;
}

.product-name {
    font-size: 12px;
    font-weight: 600;
    color: #2c3e50;
    line-height: 1.3;
    flex: 1;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.product-price {
    margin-top: 4px;
}

.current-price {
    font-size: 14px;
    font-weight: 700;
    color: #dc3545;
}

.installment {
    color: #28a745;
    font-size: 10px;
    font-weight: 500;
}

.empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 40px 20px;
    color: #6c757d;
    text-align: center;
}

@media (max-width: 768px) {
    .similar-products {
        padding: 20px;
        margin: 20px 10px 0;
    }
    
    .products-grid {
        grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
        gap: 12px;
    }
    
    .product-card {
        min-height: 260px;
        padding: 10px;
    }
    
    .product-image {
        height: 100px;
    }
}

@media (max-width: 480px) {
    .products-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }
    
    .product-card {
        min-height: 240px;
        padding: 8px;
    }
    
    .product-image {
        height: 90px;
    }
    
    .section-title {
        font-size: 20px;
    }
}
</style>