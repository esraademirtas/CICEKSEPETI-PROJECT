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
          >
            <img :src="url" :alt="urunBilgisi.adi + ' ' + (index + 1)">
          </div>
        </div>
        <div class="main-image-container">
          <a :href="currentImage" class="image-link" target="_blank" title="Büyük görüntüle">
            <img :src="currentImage" :alt="urunBilgisi.adi" class="main-image">
          </a>
        </div>
      </div>
      
      <div class="product-info">
        <!-- BİRLEŞTİRİLMİŞ KART: Ürün Adı, Fiyat, Teslimat ve Değerlendirme -->
        <div class="price-rating-card">
          <div class="product-title-section">
            <h1 class="product-title-light">{{ urunBilgisi.adi }}</h1>
          </div>
          <div class="price-delivery-rating-container">
            <div class="price-delivery-section">
              <div class="price-container">
                <span class="price">{{ urunBilgisi.fiyat }}</span>
                <div class="delivery-info">
                  <i class="fas fa-shipping-fast"></i> {{ urunBilgisi.teslimat }}
                </div>
              </div>
            </div>
            <div class="rating-section">
              <div class="stars">
                <i v-for="n in urunBilgisi.degerlendirme.yildiz" :key="n" class="fas fa-star"></i>
              </div>
              <a href="#" class="rating-link" @click.prevent="handleRatingClick">{{ urunBilgisi.degerlendirme.sayi }} Değerlendirme</a>
            </div>
          </div>
        </div>
        
        <!-- Lokasyon ve Teslimat Bilgileri -->
        <div class="location-delivery-card" @click="openLocationModal">
          <div class="location-section">
            <div class="location-title">
              <i class="fas fa-map-marker-alt location-icon"></i>
              Teslimat Adresi
            </div>
            <input 
              type="text" 
              class="location-input" 
              :value="selectedAddress" 
              readonly
              :placeholder="teslimatAyarlari.placeholder"
            >
          </div>
          
          <div class="delivery-section">
            <div class="payment-options-horizontal">
              <div class="delivery-main">
                <i class="fas fa-bolt"></i> {{ teslimatAyarlari.hizliTeslimat }}
              </div>
              <div class="payment-option" @click.stop="handlePaymentOption('taksit')">
                <i class="fas fa-credit-card"></i> {{ odemeSecenekleri.taksit }}
              </div>
              <div class="payment-option" @click.stop="handlePaymentOption('guvenli')">
                <i class="fas fa-shield-alt"></i> {{ odemeSecenekleri.guvenli }}
              </div>
            </div>
          </div>
        </div>
        
        <div class="divider"></div>
        
        <!-- Sipariş Butonu ve Favori Alanı -->
        <div class="order-favorite-section">
          <button class="order-btn" @click="addToCart" :disabled="isOrderLoading">
            <i class="fas fa-shopping-cart"></i> 
            <span v-if="isOrderLoading">{{ siparisAyarlari.yukleniyor }}</span>
            <span v-else>{{ siparisAyarlari.buton }}</span>
          </button>
          <div class="favorite-side">
            <i :class="favoriteIconClass" @click="toggleFavorite"></i>
            <div class="favorite-count">{{ favoriteCount }} Kişinin<br>Favorisi</div>
          </div>
        </div>
        
        <div class="divider"></div>
        
        <!-- Görsel Onayı Kartı - Su Yeşili -->
        <div class="visual-confirm" @click="handleVisualConfirm">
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

  <!-- Adres Seçim Modal -->
  <div class="location-modal" :class="{ active: showLocationModal }" @click="closeLocationModal">
    <div class="modal-content" @click.stop>
      <h3 class="modal-title">{{ modalAyarlari.baslik }}</h3>
      <input 
        type="text" 
        class="modal-input" 
        v-model="tempAddress"
        :placeholder="modalAyarlari.placeholder"
        @keyup.enter="confirmLocation"
      >
      <div class="modal-buttons">
        <button class="modal-btn cancel" @click="closeLocationModal">{{ modalAyarlari.iptal }}</button>
        <button class="modal-btn confirm" @click="confirmLocation">{{ modalAyarlari.onayla }}</button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'

export default {
  name: 'ProductDetail',
  props: {
    urunBilgisi: {
      type: Object,
      default: () => ({
        adi: "Pembe Beton Saksıda Pembe Lilyum",
        fiyat: "859,99 TL",
        teslimat: "Ücretsiz Teslimat",
        bilgiNotu: "Yukarıda verilen teslimat süreleri tahmini olup mevzuattaki yasal sürelerin aşılmaması koşuluyla sapmalar yaşanabilmektedir.",
        degerlendirme: {
          yildiz: 5,
          sayi: 1270
        }
      })
    },
    urunResimleri: {
      type: Array,
      default: () => [
        "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd4608e05ff9a8-a491bc06.jpg",
        "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd45fceb1f3817-d211b60e.jpg",
        "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd4143792b02f7-6e9bc994.jpg",
        "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd41438ca331cb-b6c9ece6.jpg",
        "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd41439aeb078a-3016b673.jpg"
      ]
    },
    teslimatAyarlari: {
      type: Object,
      default: () => ({
        placeholder: "Göndereceğiniz mahalleyi, Okul, Hastane vb. seçin",
        hizliTeslimat: "Yarın / Ücretsiz Teslimat"
      })
    },
    odemeSecenekleri: {
      type: Object,
      default: () => ({
        taksit: "6 Aya Varan Taksit",
        guvenli: "Güvenli Ödeme"
      })
    },
    siparisAyarlari: {
      type: Object,
      default: () => ({
        buton: "Sipariş Ver",
        yukleniyor: "İşleniyor..."
      })
    },
    ozellikler: {
      type: Object,
      default: () => ({
        gorselOnay: {
          baslik: "Görsel Onayı!",
          aciklama: "Siparişin yola çıkmadan gör! Hazırlanan siparişinizin fotoğrafını önce siz görür ve onaylarsınız."
        }
      })
    },
    modalAyarlari: {
      type: Object,
      default: () => ({
        baslik: "Teslimat Adresini Seçin",
        placeholder: "Mahalle, okul, hastane vb. girin...",
        iptal: "İptal",
        onayla: "Onayla"
      })
    }
  },
  setup(props, { emit }) {
    // Reactive data
    const currentImageIndex = ref(0)
    const isFavorited = ref(false)
    const favoriteCount = ref(27476)
    const isOrderLoading = ref(false)
    const selectedAddress = ref(props.teslimatAyarlari.placeholder)
    const showLocationModal = ref(false)
    const tempAddress = ref('')

    // Computed properties
    const currentImage = computed(() => props.urunResimleri[currentImageIndex.value])
    const favoriteIconClass = computed(() => 
      isFavorited.value ? 'fas fa-heart favorite-icon active' : 'fas fa-heart favorite-icon'
    )

    // Methods
    const changeImage = (index) => {
      currentImageIndex.value = index
    }

    const toggleFavorite = () => {
      isFavorited.value = !isFavorited.value
      if (isFavorited.value) {
        favoriteCount.value++
        emit('favorite-added')
      } else {
        favoriteCount.value--
        emit('favorite-removed')
      }
    }

    const addToCart = () => {
      isOrderLoading.value = true
      setTimeout(() => {
        emit('product-added', props.urunBilgisi)
        isOrderLoading.value = false
      }, 2000)
    }

    const openLocationModal = () => {
      tempAddress.value = selectedAddress.value
      showLocationModal.value = true
    }

    const closeLocationModal = () => {
      showLocationModal.value = false
    }

    const confirmLocation = () => {
      if (tempAddress.value.trim()) {
        selectedAddress.value = tempAddress.value
        closeLocationModal()
        emit('location-updated', tempAddress.value)
      }
    }

    const handleRatingClick = () => {
      emit('rating-clicked')
    }

    const handlePaymentOption = (type) => {
      emit('payment-option-clicked', type)
    }

    const handleVisualConfirm = () => {
      emit('visual-confirm-clicked')
    }

    // Keyboard shortcuts
    onMounted(() => {
      const handleKeydown = (e) => {
        if (e.key === 'Escape' && showLocationModal.value) {
          closeLocationModal()
        }
        if (e.key === ' ' && !e.target.classList.contains('order-btn')) {
          e.preventDefault()
          addToCart()
        }
        if (e.key === 'f' || e.key === 'F') {
          e.preventDefault()
          toggleFavorite()
        }
      }

      document.addEventListener('keydown', handleKeydown)
    })

    return {
      currentImageIndex,
      isFavorited,
      favoriteCount,
      isOrderLoading,
      selectedAddress,
      showLocationModal,
      tempAddress,
      currentImage,
      favoriteIconClass,
      changeImage,
      toggleFavorite,
      addToCart,
      openLocationModal,
      closeLocationModal,
      confirmLocation,
      handleRatingClick,
      handlePaymentOption,
      handleVisualConfirm
    }
  }
}
</script>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f8f9fa;
    color: #333;
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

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
    transition: all 0.3s ease;
}

.thumbnail:hover {
    border-color: #27ae60;
    transform: scale(1.05);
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

/* BİRLEŞTİRİLMİŞ KART: Ürün Adı, Fiyat, Teslimat ve Değerlendirme */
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

.stars {
    color: #f39c12;
    display: flex;
    gap: 2px;
}

.stars i {
    font-size: 16px;
}

.rating-link {
    color: #007bff;
    font-size: 14px;
    font-weight: 500;
    text-decoration: none;
    transition: all 0.3s ease;
    border-bottom: 1px solid transparent;
    padding-bottom: 1px;
}

.rating-link:hover {
    color: #0056b3;
    border-bottom-color: #007bff;
    text-decoration: none;
}

.rating-link:active {
    color: #004085;
    transform: translateY(1px);
}

/* YENİ KART: Lokasyon ve Teslimat Bilgileri - GÜNCELLENDİ */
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

.payment-option {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #7f8c8d;
    font-size: 14px;
    cursor: pointer;
    transition: color 0.3s ease;
    padding: 5px 0;
}

.payment-option:hover {
    color: #495057;
}

.divider {
    height: 1px;
    background: #e9ecef;
    margin: 20px 0;
}

/* YENİ: Sipariş Butonu ve Favori Alanı */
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
}

.favorite-icon:hover {
    transform: scale(1.2);
    color: #c0392b;
}

.favorite-icon.active {
    color: #c0392b;
    animation: heartBeat 0.6s ease;
}

.favorite-count {
    color: #7f8c8d;
    font-size: 12px;
    text-align: center;
    font-weight: 500;
}

@keyframes heartBeat {
    0% { transform: scale(1); }
    25% { transform: scale(1.3); }
    50% { transform: scale(1); }
    75% { transform: scale(1.2); }
    100% { transform: scale(1); }
}

/* YENİ: Görsel Onayı Kartı - Su Yeşili */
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

/* Loading spinner */
.fa-spinner {
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

/* Thumbnail active state animation */
.thumbnail.active {
    animation: pulse 0.6s ease;
}

@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.05); }
    100% { transform: scale(1); }
}

/* Responsive Design */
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
    
    .payment-option {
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
.favorite-icon:focus {
    outline: 2px solid #007bff;
    outline-offset: 2px;
}

.thumbnail:focus {
    border-color: #007bff;
}

/* YENİ: Adres seçimi modal için */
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