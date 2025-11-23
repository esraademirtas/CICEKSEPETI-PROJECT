<template>
  <div class="container">
    <div class="product-detail">
      <div class="product-gallery">
        <div class="thumbnail-gallery">
          <div 
            v-for="(url, index) in urunResimleri" 
            :key="index"
            class="thumbnail" 
            :class="{ active: currentImageIndex === index }"
            @click="changeImage(index)"
            role="button"
            tabindex="0"
            @keyup.enter="changeImage(index)"
          >
            <img 
              :src="url" 
              :alt="`${urunBilgisi.adi} - ${index + 1}`" 
              loading="lazy"
            >
          </div>
        </div>
        <div class="main-image-container">
          <a 
            :href="currentImage" 
            class="image-link" 
            target="_blank" 
            :title="`${urunBilgisi.adi} - Büyük görüntüle`"
            rel="noopener noreferrer"
          >
            <img 
              :src="currentImage" 
              :alt="urunBilgisi.adi" 
              class="main-image"
              loading="eager"
            >
          </a>
        </div>
      </div>
      
      <div class="product-info">
        <div class="price-rating-card">
          <div class="product-title-section">
            <h1 class="product-title-light">{{ urunBilgisi.adi }}</h1>
          </div>
          <div class="price-delivery-rating-container">
            <div class="price-delivery-section">
              <div class="price-container">
                <span class="price">{{ urunBilgisi.fiyat }}</span>
                <div class="delivery-info">
                  <i class="fas fa-shipping-fast" aria-hidden="true"></i> 
                  {{ urunBilgisi.teslimat }}
                </div>
              </div>
            </div>
            <div class="rating-section">
              <button 
                class="rating-link" 
                @click.prevent="handleRatingClick"
                aria-label="Ürün değerlendirmelerini görüntüle"
              >
                {{ urunBilgisi.degerlendirme.sayi }} Değerlendirme
              </button>
            </div>
          </div>
        </div>
        
        <!-- Lokasyon ve Teslimat Bilgileri -->
        <div class="location-delivery-card" @click="openLocationModal" role="button" tabindex="0">
          <div class="location-section">
            <div class="location-title">
              <i class="fas fa-map-marker-alt location-icon" aria-hidden="true"></i>
              Teslimat Adresi
            </div>
            <input 
              type="text" 
              class="location-input" 
              :value="selectedAddress" 
              readonly
              :placeholder="teslimatAyarlari.placeholder"
              aria-label="Teslimat adresi"
            >
          </div>
          
          <div class="delivery-section">
            <div class="payment-options-horizontal">
              <div class="delivery-main">
                <i class="fas fa-bolt" aria-hidden="true"></i> 
                {{ teslimatAyarlari.hizliTeslimat }}
              </div>
              <button 
                class="payment-option-text" 
                @click.stop="handlePaymentOption('taksit')"
                aria-label="Taksit seçenekleri"
              >
                {{ odemeSecenekleri.taksit }}
              </button>
              <button 
                class="payment-option-text" 
                @click.stop="handlePaymentOption('guvenli')"
                aria-label="Güvenli ödeme bilgisi"
              >
                {{ odemeSecenekleri.guvenli }}
              </button>
            </div>
          </div>
        </div>
        
        <div class="divider"></div>
        
        <!-- Sipariş Butonu ve Favori Alanı -->
        <div class="order-favorite-section">
          <button 
            class="order-btn" 
            @click="addToCart" 
            :disabled="isOrderLoading"
            :aria-label="isOrderLoading ? 'Sipariş işleniyor' : 'Sepete ekle'"
          >
            <i class="fas fa-shopping-cart" aria-hidden="true"></i> 
            <span v-if="isOrderLoading">{{ siparisAyarlari.yukleniyor }}</span>
            <span v-else>{{ siparisAyarlari.buton }}</span>
          </button>
          <div class="favorite-side">
            <button 
              :class="favoriteIconClass" 
              @click="toggleFavorite"
              :aria-label="isFavorited ? 'Favorilerden çıkar' : 'Favorilere ekle'"
            ></button>
            <div class="favorite-count-text">{{ formattedFavoriteCount }}</div>
          </div>
        </div>
        
        <div class="divider"></div>
        
        <!-- Görsel Onayı Kartı -->
        <div 
          class="visual-confirm" 
          @click="handleVisualConfirm"
          role="button"
          tabindex="0"
          aria-label="Görsel onay özelliği hakkında bilgi"
        >
          <div class="visual-title">
            <span class="visual-icon">🟧</span>
            {{ ozellikler.gorselOnay.baslik }}
          </div>
          <div class="visual-desc">
            {{ ozellikler.gorselOnay.aciklama }}
          </div>
        </div>
      </div>
    </div>
    
    <div class="info-text">
      {{ urunBilgisi.bilgiNotu }}
    </div>
  </div>

  <!-- Adres Seçim -->
  <div 
    class="location-modal" 
    :class="{ active: showLocationModal }" 
    @click="closeLocationModal"
    role="dialog"
    aria-labelledby="modal-title"
    aria-modal="true"
    v-if="showLocationModal"
  >
    <div class="modal-content" @click.stop>
      <h3 class="modal-title" id="modal-title">{{ modalAyarlari.baslik }}</h3>
      <input 
        type="text" 
        class="modal-input" 
        v-model="tempAddress"
        :placeholder="modalAyarlari.placeholder"
        @keyup.enter="confirmLocation"
        ref="addressInput"
        aria-label="Teslimat adresi girin"
      >
      <div class="modal-buttons">
        <button 
          class="modal-btn cancel" 
          @click="closeLocationModal"
          aria-label="Adres seçimini iptal et"
        >
          {{ modalAyarlari.iptal }}
        </button>
        <button 
          class="modal-btn confirm" 
          @click="confirmLocation"
          :disabled="!tempAddress.trim()"
          aria-label="Adresi onayla"
        >
          {{ modalAyarlari.onayla }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'

const props = defineProps({
  productData: {
    type: Object,
    default: () => ({
      urunBilgisi: {
        adi: "",
        fiyat: "",
        teslimat: "",
        bilgiNotu: "",
        degerlendirme: {
          yildiz: 0,
          sayi: 0
        }
      },
      urunResimleri: [],
      teslimatAyarlari: {
        placeholder: "",
        hizliTeslimat: ""
      },
      odemeSecenekleri: {
        taksit: "",
        guvenli: ""
      },
      siparisAyarlari: {
        buton: "Sepete Ekle",
        yukleniyor: "İşleniyor..."
      },
      ozellikler: {
        gorselOnay: {
          baslik: "",
          aciklama: ""
        }
      },
      modalAyarlari: {
        baslik: "",
        placeholder: "",
        iptal: "İptal",
        onayla: "Onayla"
      }
    }),
    validator: (value) => {
      return value && 
             value.urunBilgisi && 
             Array.isArray(value.urunResimleri)
    }
  },
  initialFavoriteCount: {
    type: Number,
    default: 0,
    validator: (value) => value >= 0
  },
  initialFavoriteState: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits([
  'favorite-added',
  'favorite-removed',
  'product-added',
  'location-updated',
  'rating-clicked',
  'payment-option-clicked',
  'visual-confirm-clicked'
])

const currentImageIndex = ref(0)
const isFavorited = ref(props.initialFavoriteState)
const favoriteCount = ref(props.initialFavoriteCount)
const isOrderLoading = ref(false)
const selectedAddress = ref('')
const showLocationModal = ref(false)
const tempAddress = ref('')
const addressInput = ref(null)

// PROPS'LARDAN VERİ AL
const urunBilgisi = computed(() => props.productData.urunBilgisi || {})
const urunResimleri = computed(() => props.productData.urunResimleri || [])
const teslimatAyarlari = computed(() => props.productData.teslimatAyarlari || {})
const odemeSecenekleri = computed(() => props.productData.odemeSecenekleri || {})
const siparisAyarlari = computed(() => props.productData.siparisAyarlari || {})
const ozellikler = computed(() => props.productData.ozellikler || {})
const modalAyarlari = computed(() => props.productData.modalAyarlari || {})
const currentImage = computed(() => 
  urunResimleri.value[currentImageIndex.value] || ''
)

const favoriteIconClass = computed(() => 
  isFavorited.value ? 
  'fas fa-heart favorite-icon active' : 
  'fas fa-heart favorite-icon'
)

const formattedFavoriteCount = computed(() => {
  if (favoriteCount.value >= 1000) {
    return `${(favoriteCount.value / 1000).toFixed(1)}K Kişinin Favorisi`
  }
  return `${favoriteCount.value} Kişinin Favorisi`
})

// METHODS
const changeImage = (index) => {
  if (index >= 0 && index < urunResimleri.value.length) {
    currentImageIndex.value = index
  }
}
const toggleFavorite = () => {
  const oldState = isFavorited.value
  isFavorited.value = !isFavorited.value
  
  if (isFavorited.value && !oldState) {
    favoriteCount.value++
    emit('favorite-added')
  } else if (!isFavorited.value && oldState) {
    favoriteCount.value = Math.max(0, favoriteCount.value - 1)
    emit('favorite-removed')
  }
}
const addToCart = async () => {
  if (isOrderLoading.value) return
  
  isOrderLoading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 1500))
    emit('product-added', {
      ...urunBilgisi.value,
      image: currentImage.value
    })
  } catch (error) {
    console.error('Sepete ekleme hatası:', error)
  } finally {
    isOrderLoading.value = false
  }
}
const openLocationModal = async () => {
  tempAddress.value = selectedAddress.value
  showLocationModal.value = true
  
  await nextTick()
  if (addressInput.value) {
    addressInput.value.focus()
  }
}
const closeLocationModal = () => {
  showLocationModal.value = false
  tempAddress.value = ''
}
const confirmLocation = () => {
  const address = tempAddress.value.trim()
  if (address) {
    selectedAddress.value = address
    emit('location-updated', address)
    closeLocationModal()
  }
}
const handleRatingClick = () => {
  emit('rating-clicked', urunBilgisi.value.degerlendirme)
}
const handlePaymentOption = (type) => {
  emit('payment-option-clicked', { 
    type, 
    option: odemeSecenekleri.value[type] 
  })
}
const handleVisualConfirm = () => {
  emit('visual-confirm-clicked', ozellikler.value.gorselOnay)
}
const handleKeydown = (e) => {
  if (e.key === 'Escape' && showLocationModal.value) {
    closeLocationModal()
  }
  
  if (!showLocationModal.value) {
    if ((e.key === ' ' || e.key === 'Enter') && !e.target.classList.contains('order-btn')) {
      e.preventDefault()
      addToCart()
    }
    if (e.key === 'f' || e.key === 'F') {
      e.preventDefault()
      toggleFavorite()
    }
  }
}

onMounted(() => {
  selectedAddress.value = teslimatAyarlari.value.placeholder || 'Teslimat adresinizi seçin'
  document.addEventListener('keydown', handleKeydown)
})
onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
})

defineExpose({
  changeImage,
  toggleFavorite,
  addToCart
})
</script>

<style scoped>
.product-detail {
    display: flex;
    flex-wrap: wrap;
    gap: 30px;
    background: white;
    border-radius: 12px;
    padding: 25px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    position: relative;
}

.product-gallery {
    display: flex;
    gap: 15px;
    flex: 1;
    min-width: 300px;
    position: relative;
}

.thumbnail-gallery {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 80px;
}

.thumbnail {
    width: 80px;
    height: 80px;
    border-radius: 8px;
    overflow: hidden;
    cursor: pointer;
    border: 2px solid transparent;
    transition: border-color 0.2s ease;
}

.thumbnail:hover {
    border-color: #ddd;
    transform: none;
}

.thumbnail.active {
    border-color: #27ae60;
}

.thumbnail img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.main-image-container {
    flex: 1;
    text-align: center;
    position: relative;
}

.main-image {
    width: 100%;
    max-width: 400px;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.image-link {
    display: inline-block;
    text-decoration: none;
    color: inherit;
}

.product-info {
    flex: 1;
    min-width: 300px;
}

.price-rating-card {
    background: #f8f9fa;
    border-radius: 10px;
    padding: 25px;
    margin-bottom: 20px;
    border: 1px solid #e9ecef;
}

.product-title-section {
    margin-bottom: 20px;
}

.product-title-light {
    font-size: 24px;
    font-weight: 400;
    color: #2c3e50;
    margin: 0;
    line-height: 1.4;
}

.price-delivery-rating-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}

.price-delivery-section {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.price-container {
    display: flex;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
}

.price {
    font-size: 32px;
    font-weight: 600;
    color: #2c3e50;
    font-family: 'Segoe UI', Arial, sans-serif;
}

.delivery-info {
    color: #27ae60;
    font-weight: 600;
    font-size: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
}

.rating-section {
    display: flex;
    align-items: center;
    gap: 10px;
}

.rating-link {
    color: #000;
    font-size: 14px;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.3s ease;
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;
}

.rating-link:hover {
    color: #007bff;
    text-decoration: underline;
}

.location-delivery-card {
    background: #f8f9fa;
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 20px;
    border: 1px solid #e9ecef;
    cursor: pointer;
    transition: all 0.3s ease;
}

.location-delivery-card:hover {
    background: #e9ecef;
    transform: translateY(-2px);
}

.location-section {
    margin-bottom: 15px;
}

.location-title {
    font-weight: 600;
    margin-bottom: 8px;
    color: #2c3e50;
    display: flex;
    align-items: center;
    gap: 8px;
}

.location-icon {
    color: #e74c3c;
}

.location-input {
    width: 100%;
    padding: 12px 15px;
    border: 2px solid #e9ecef;
    border-radius: 8px;
    font-size: 14px;
    background: white;
    cursor: pointer;
    transition: border-color 0.3s ease;
}

.location-input:hover {
    border-color: #007bff;
}

.location-input:focus {
    outline: none;
    border-color: #007bff;
    box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}

.delivery-section {
    margin-bottom: 0;
}

.payment-options-horizontal {
    display: flex;
    align-items: center;
    gap: 20px;
    flex-wrap: wrap;
}

.delivery-main {
    color: #27ae60;
    font-weight: 600;
    font-size: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 0;
}

.payment-option-text {
    background: none;
    border: none;
    color: #000;
    font-size: 14px;
    cursor: pointer;
    padding: 0;
    transition: color 0.3s ease;
    text-decoration: none;
}

.payment-option-text:hover {
    color: #007bff;
    text-decoration: underline;
}

.divider {
    height: 1px;
    background: #e9ecef;
    margin: 20px 0;
}

.order-favorite-section {
    display: flex;
    align-items: center;
    gap: 15px;
    margin: 25px 0 20px 0;
}

.order-btn {
    background: linear-gradient(135deg, #28a745, #20c997);
    color: white;
    border: none;
    padding: 18px 30px;
    font-size: 18px;
    font-weight: bold;
    border-radius: 10px;
    cursor: pointer;
    flex: 1;
    transition: transform 0.3s, box-shadow 0.3s;
    position: relative;
    overflow: hidden;
}

.order-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 12px rgba(40, 167, 69, 0.3);
}

.order-btn:active {
    transform: translateY(0);
}

.order-btn:disabled {
    opacity: 0.7;
    cursor: not-allowed;
    transform: none;
}

.favorite-side {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    min-width: 80px;
}

.favorite-icon {
    color: #e74c3c;
    font-size: 24px;
    cursor: pointer;
    transition: all 0.3s ease;
    background: none;
    border: none;
    padding: 0;
}

.favorite-icon:hover {
    transform: scale(1.2);
    color: #c0392b;
}

.favorite-icon.active {
    color: #c0392b;
    animation: heartBeat 0.6s ease;
}

.favorite-count-text {
    color: #000;
    font-size: 12px;
    text-align: center;
    font-weight: 500;
    white-space: nowrap;
}

@keyframes heartBeat {
    0% { transform: scale(1); }
    25% { transform: scale(1.3); }
    50% { transform: scale(1); }
    75% { transform: scale(1.2); }
    100% { transform: scale(1); }
}

.visual-confirm {
    background: #d1ecf1;
    border: 1px solid #bee5eb;
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 20px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.visual-confirm:hover {
    background: #c1e0e8;
    transform: translateY(-2px);
}

.visual-title {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 600;
    margin-bottom: 8px;
    color: #0c5460;
}

.visual-icon {
    color: #0c5460;
    font-size: 18px;
}

.visual-desc {
    color: #0c5460;
    font-size: 14px;
    line-height: 1.5;
}

.info-text {
    margin-top: 20px;
    font-size: 12px;
    color: #7f8c8d;
    text-align: center;
    border-top: 1px solid #ecf0f1;
    padding-top: 15px;
}

@media (max-width: 768px) {
    .product-detail {
        flex-direction: column;
    }
    
    .product-gallery, .product-info {
        min-width: 100%;
    }
    
    .thumbnail-gallery {
        flex-direction: row;
        width: 100%;
        order: 2;
        margin-top: 15px;
        justify-content: center;
    }
    
    .thumbnail {
        width: 60px;
        height: 60px;
    }
    
    .main-image-container {
        order: 1;
    }
    
    .price-delivery-rating-container {
        flex-direction: column;
        align-items: flex-start;
        gap: 15px;
    }
    
    .price-container {
        flex-direction: column;
        align-items: flex-start;
        gap: 8px;
    }
    
    .price {
        font-size: 28px;
    }
    
    .product-title-light {
        font-size: 22px;
    }
    
    .location-delivery-card {
        padding: 15px;
    }
    
    .payment-options-horizontal {
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
    }
    
    .order-favorite-section {
        flex-direction: column;
        gap: 10px;
    }
    
    .favorite-side {
        flex-direction: row;
        justify-content: center;
        gap: 10px;
    }
}

@media (max-width: 480px) {
    .container {
        padding: 10px;
    }
    
    .product-detail {
        padding: 15px;
    }
    
    .product-title-light {
        font-size: 20px;
    }
    
    .price {
        font-size: 26px;
    }
    
    .rating-section {
        flex-direction: column;
        align-items: flex-start;
        gap: 5px;
    }
    
    .payment-options-horizontal {
        gap: 8px;
    }
    
    .payment-option-text {
        font-size: 13px;
    }
    
    .order-btn {
        padding: 15px 20px;
        font-size: 16px;
    }
}

/* Focus styles for keyboard navigation */
.order-btn:focus,
.rating-link:focus,
.thumbnail:focus,
.favorite-icon:focus,
.payment-option-text:focus {
    outline: 2px solid #007bff;
    outline-offset: 2px;
}

.thumbnail:focus {
    border-color: #007bff;
}

.location-modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 1000;
    justify-content: center;
    align-items: center;
}

.location-modal.active {
    display: flex;
}

.modal-content {
    background: white;
    padding: 30px;
    border-radius: 12px;
    width: 90%;
    max-width: 500px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.modal-title {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 20px;
    color: #2c3e50;
}

.modal-input {
    width: 100%;
    padding: 12px 15px;
    border: 2px solid #e9ecef;
    border-radius: 8px;
    font-size: 14px;
    margin-bottom: 15px;
}

.modal-input:focus {
    outline: none;
    border-color: #007bff;
}

.modal-buttons {
    display: flex;
    gap: 10px;
    justify-content: flex-end;
}

.modal-btn {
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 500;
    transition: all 0.3s ease;
}

.modal-btn.cancel {
    background: #6c757d;
    color: white;
}

.modal-btn.confirm {
    background: #007bff;
    color: white;
}

.modal-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}
</style>