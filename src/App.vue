<template>
  <div id="app">
    <div class="layout-container">
      <!-- SOL MENÜ - COMPONENT LİSTESİ -->
      <div class="sidebar">
        <h2 class="sidebar-title">Component'ler</h2>
        <div class="component-list">
          <button 
            v-for="component in componentList" 
            :key="component.name"
            class="component-btn" 
            :class="{ active: activeComponent === component.name }"
            @click="setActiveComponent(component.name)"
          >
            <span class="component-icon">{{ component.icon }}</span>
            <span class="component-name">{{ component.label }}</span>
          </button>
        </div>
      </div>

      <!-- SAĞ İÇERİK - SEÇİLEN COMPONENT -->
      <div class="main-content">
        <div class="content-header">
          <h1 class="page-title">{{ getActiveComponentLabel() }}</h1>
          <div class="component-info">
            Şu anda görüntülenen: <strong>{{ getActiveComponentLabel() }}</strong>
          </div>
        </div>

        <div class="component-container">
          <component 
            :is="activeComponent" 
            v-bind="getComponentProps()"
            @search-performed="handleSearch"
            @home-clicked="handleHomeClick"
            @login-clicked="handleLoginClick"
            @signup-clicked="handleSignupClick"
            @logout-clicked="handleLogoutClick"
            @cart-clicked="handleCartClick"
            @track-order-clicked="handleTrackOrder"
            @category-selected="handleCategorySelect"
            @campaign-clicked="handleCampaignClick"
            @product-selected="handleProductSelect"
            @favorite-added="handleFavoriteAdd"
            @favorite-removed="handleFavoriteRemove"
            @product-added="handleProductAdd"
            @location-updated="handleLocationUpdate"
            @rating-clicked="handleRatingClick"
            @payment-option-clicked="handlePaymentOption"
            @visual-confirm-clicked="handleVisualConfirm"
            @login-success="handleLoginSuccess"
            @login-error="handleLoginError"
            @forgot-password-clicked="handleForgotPassword"
            @social-login="handleSocialLogin"
            @register-success="handleRegisterSuccess"
            @register-error="handleRegisterError"
            @go-to-login="handleGoToLogin"
            @social-register="handleSocialRegister"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Tüm component'leri import et
import Header from './components/Header.vue'
import Sepetim from './components/Sepetim.vue'
import CategorySlider from './components/CategorySlider.vue'
import Campaigns from './components/Campaigns.vue'
import SimilarProducts from './components/SimilarProducts.vue'
import Footer from './components/Footer.vue'
import ProductDetail from './components/ProductDetail.vue'
import LoginPage from './components/LoginPage.vue'
import RegisterPage from './components/RegisterPage.vue'

// Active component state
const activeComponent = ref('Header')

// Component listesi
const componentList = [
  { name: 'Header', label: 'Header', icon: '🏠' },
  { name: 'Sepetim', label: 'Sepetim', icon: '🛒' },
  { name: 'CategorySlider', label: 'Kategori Slider', icon: '📱' },
  { name: 'Campaigns', label: 'Kampanyalar', icon: '🎯' },
  { name: 'SimilarProducts', label: 'Benzer Ürünler', icon: '📦' },
  { name: 'ProductDetail', label: 'Ürün Detayı', icon: '🔍' },
  { name: 'LoginPage', label: 'Giriş Sayfası', icon: '🔐' },
  { name: 'RegisterPage', label: 'Kayıt Sayfası', icon: '📝' },
  { name: 'Footer', label: 'Footer', icon: '📄' }
]

// Component prop'ları
const componentProps = {
  Header: {
    siteBilgisi: {
      logo: 'https://cdn.ciceksepeti.com/Themes/Ciceksepeti/Assets/images/ciceksepeti-logo-200.png',
      siteAdi: 'çiçeksepeti',
      placeholder: 'Marka,ürün veya kategori ara...'
    },
    kullanici: {
      ad: 'Esra',
      email: 'esra@example.com'
    },
    kategoriler: [
      'Çiçek', 'Yenilebilir Çiçek', 'Doğum Günü', 'Gönderim Amacı', 
      'Orkide/Saksı Çiçekleri', 'Hediye', 'Kişiye Özel', 'Hediye Setleri', 'El Yapımı Hediyeler'
    ],
    sepetUrunleri: [
      { id: 1, name: 'Kırmızı Gül Buketi', quantity: 1 },
      { id: 2, name: 'Orkide', quantity: 2 }
    ]
  },
  Sepetim: {
    urunData: {
      adi: 'Çizgili Cam Vazoda 5 Pembe Gül ve Gardak Güller',
      fiyat: 1149.00,
      adet: 1,
      resim: '',
      teslimatTarihi: '30 Ekim, Perşembe, 09:00 - 12:00'
    },
    kullanici: {
      ad: 'Esra',
      email: 'esra@example.com'
    }
  },
  CategorySlider: {
    kategoriler: [
      { id: 1, name: "Çok Satanlar", imageUrl: "https://cdn04.ciceksepeti.com/sliders/d5b04c2e-d566-4375-beaa-e19e77daf62b/-ok-Satanlar-tur.png" },
      { id: 2, name: "Yenilebilir Çiçekler", imageUrl: "https://cdn04.ciceksepeti.com/sliders/b27af7d4-25bc-443b-be01-005baf09e46a/Yenilebilir-i-ekler-tur.png" }
      // ... diğer kategoriler
    ],
    sliderAyarlari: {
      cardWidth: 115,
      visibleCards: 9
    }
  },
  Campaigns: {
    kampanyalar: {
      ustKampanyalar: [
        {
          id: 1,
          baslik: "ÇİÇEK ARANJMANLARI",
          teslimat: "AYNI GÜN TESLİMAT",
          resim: "https://cdn04.ciceksepeti.com/sliders/5bc68c71-72ff-45c6-bdba-e2eda35001c0/Cicek-Aranjmanlari-tur.jpg",
          kategori: "flower-arrangements"
        }
        // ... diğer kampanyalar
      ]
    }
  },
  SimilarProducts: {
    benzerUrunler: [
      {
        category: "Perşembe Ücretsiz Teslimat",
        name: "Pembe Gazete Kağıdı Bukette Beyaz Papatyalar",
        price: "469.99 TL",
        installment: "199 TL'den Başlayan Taksitlerle",
        imageUrl: "https://cdn03.ciceksepeti.com/cicek/at5771-1/L/at5771-1-8dd62f3604fdf95-bcfc4c10.jpg"
      }
      // ... diğer ürünler
    ],
    baslik: "İlginizi Çekebilecek Benzer Seçenekler"
  },
  ProductDetail: {
    urunBilgisi: {
      adi: "Pembe Beton Saksıda Pembe Lilyum",
      fiyat: "859,99 TL",
      teslimat: "Ücretsiz Teslimat",
      bilgiNotu: "Yukarıda verilen teslimat süreleri tahmini olup mevzuattaki yasal sürelerin aşılmaması koşuluyla sapmalar yaşanabilmektedir.",
      degerlendirme: {
        yildiz: 5,
        sayi: 1270
      }
    }
    // ... diğer prop'lar
  },
  LoginPage: {
    loginAyarlari: {
      girisYap: "Giriş Yap",
      uyeOl: "Üye Ol",
      emailEtiket: "E-posta",
      emailPlaceholder: "E-posta adresiniz",
      emailHata: "Lütfen geçerli bir e-posta adresi girin",
      sifreEtiket: "Şifre",
      sifrePlaceholder: "Şifre",
      sifreHata: "Şifre en az 6 karakter olmalıdır",
      sifremiUnuttum: "Şifremi Unuttum",
      digerGiris: "Diğer Giriş Seçenekleri"
    }
  },
  RegisterPage: {
    kayitAyarlari: {
      girisYap: "Giriş Yap",
      uyeOl: "Üye Ol",
      adSoyadEtiket: "Ad Soyad",
      adSoyadPlaceholder: "Adınız Soyadınız",
      adSoyadHata: "Lütfen geçerli bir ad soyad girin",
      emailEtiket: "E-posta",
      emailPlaceholder: "E-posta adresiniz",
      emailHata: "Lütfen geçerli bir e-posta adresi girin",
      sifreEtiket: "Şifre",
      sifrePlaceholder: "Şifre",
      sifreHata: "Şifre en az 6 karakter olmalıdır",
      digerUyeOl: "Diğer Üye Olma Seçenekleri"
    }
  },
  Footer: {
    hakkimizda: {
      baslik: "Türkiye'nin En Büyük Çiçekçisi ve Hediye Platformu",
      icerik: [
        "ÇiçekSepeti her şehirde sahip olduğu Türkiye'nin en geniş çiçekçi ağı ve binlerce çeşit hediye seçeneği ile özel anlarınızı taçlandırıyor...",
        // ... diğer paragraflar
      ]
    }
  }
}

// Methods
const setActiveComponent = (componentName) => {
  activeComponent.value = componentName
}

const getActiveComponentLabel = () => {
  const component = componentList.find(c => c.name === activeComponent.value)
  return component ? component.label : 'Component'
}

const getComponentProps = () => {
  return componentProps[activeComponent.value] || {}
}

// Event handlers - HOCANIN İSTEDİĞİ PROP SİSTEMİ
const handleSearch = (query) => {
  console.log('Arama yapıldı:', query)
  alert(`Arama: ${query}`)
}

const handleHomeClick = () => {
  console.log('Ana sayfaya gidiliyor')
  alert('Ana sayfaya yönlendiriliyorsunuz...')
}

const handleLoginClick = () => {
  console.log('Giriş sayfasına gidiliyor')
  setActiveComponent('LoginPage')
}

const handleSignupClick = () => {
  console.log('Kayıt sayfasına gidiliyor')
  setActiveComponent('RegisterPage')
}

const handleLogoutClick = () => {
  console.log('Çıkış yapılıyor')
  alert('Çıkış yapılıyor...')
}

const handleCartClick = (itemCount) => {
  console.log('Sepet gösteriliyor:', itemCount)
  setActiveComponent('Sepetim')
}

const handleTrackOrder = () => {
  console.log('Sipariş takibi')
  alert('Sipariş takip sayfasına yönlendiriliyorsunuz...')
}

const handleCategorySelect = (category) => {
  console.log('Kategori seçildi:', category)
  alert(`"${category}" kategorisi seçildi!`)
}

const handleCampaignClick = (campaign) => {
  console.log('Kampanya tıklandı:', campaign)
  alert(`"${campaign}" kampanyasına yönlendiriliyorsunuz...`)
}

const handleProductSelect = (product) => {
  console.log('Ürün seçildi:', product)
  setActiveComponent('ProductDetail')
}

// Diğer event handler'lar...
const handleFavoriteAdd = () => console.log('Favori eklendi')
const handleFavoriteRemove = () => console.log('Favori kaldırıldı')
const handleProductAdd = (product) => console.log('Ürün sepete eklendi:', product)
const handleLocationUpdate = (location) => console.log('Konum güncellendi:', location)
const handleRatingClick = () => console.log('Değerlendirmeler gösteriliyor')
const handlePaymentOption = (type) => console.log('Ödeme seçeneği:', type)
const handleVisualConfirm = () => console.log('Görsel onayı gösteriliyor')
const handleLoginSuccess = (data) => console.log('Giriş başarılı:', data)
const handleLoginError = (error) => console.log('Giriş hatası:', error)
const handleForgotPassword = () => console.log('Şifre sıfırlama')
const handleSocialLogin = (type) => console.log('Sosyal giriş:', type)
const handleRegisterSuccess = (data) => console.log('Kayıt başarılı:', data)
const handleRegisterError = (error) => console.log('Kayıt hatası:', error)
const handleGoToLogin = () => setActiveComponent('LoginPage')
const handleSocialRegister = (type) => console.log('Sosyal kayıt:', type)
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: #f5f5f5;
  color: #333;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
  display: flex;
}

/* ANA LAYOUT */
.layout-container {
  display: flex;
  width: 100%;
  min-height: 100vh;
}

/* SOL MENÜ */
.sidebar {
  width: 280px;
  background: white;
  border-right: 1px solid #e0e0e0;
  padding: 20px;
  position: fixed;
  height: 100vh;
  overflow-y: auto;
  z-index: 100;
}

.sidebar-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 2px solid #4CAF50;
}

.component-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.component-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 15px;
  background: none;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
  width: 100%;
}

.component-btn:hover {
  background: #f8f9fa;
  border-color: #4CAF50;
  transform: translateX(5px);
}

.component-btn.active {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.component-icon {
  font-size: 18px;
  width: 24px;
  text-align: center;
}

.component-name {
  font-size: 14px;
  font-weight: 500;
}

/* SAĞ İÇERİK */
.main-content {
  flex: 1;
  margin-left: 280px;
  min-height: 100vh;
  background: #f8f9fa;
}

.content-header {
  background: white;
  padding: 25px 30px;
  border-bottom: 1px solid #e0e0e0;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 8px;
}

.component-info {
  color: #666;
  font-size: 14px;
}

.component-container {
  padding: 30px;
  max-width: 1400px;
  margin: 0 auto;
}

/* Responsive */
@media (max-width: 768px) {
  .layout-container {
    flex-direction: column;
  }
  
  .sidebar {
    position: static;
    width: 100%;
    height: auto;
    border-right: none;
    border-bottom: 1px solid #e0e0e0;
  }
  
  .main-content {
    margin-left: 0;
  }
  
  .component-list {
    flex-direction: row;
    overflow-x: auto;
    gap: 5px;
  }
  
  .component-btn {
    min-width: 120px;
    flex-direction: column;
    gap: 5px;
    padding: 10px;
  }
  
  .component-name {
    font-size: 12px;
    text-align: center;
  }
  
  .content-header {
    padding: 20px 15px;
  }
  
  .component-container {
    padding: 15px;
  }
}
</style>