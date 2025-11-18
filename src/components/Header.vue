<template>
  <header class="header">
    <div class="main-header">
      <div class="container">
        <div class="logo">
          <div class="logo-container" @click="goHome">
            <img src="https://cdn.ciceksepeti.com/Themes/Ciceksepeti/Assets/images/ciceksepeti-logo-200.png" alt="çiçeksepeti" class="logo-image" />
          </div>
        </div>

        <div class="search-bar">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="Marka,ürün veya kategori ara..."
            class="search-input"
            @keyup.enter="performSearch"
          >
          <button class="search-btn" @click="performSearch">
            <svg class="search-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
              <circle cx="11" cy="11" r="8"/>
              <path d="m21 21-4.3-4.3"/>
            </svg>
          </button>
        </div>

        <div class="header-actions">
          <button class="action-btn" @click="trackOrder">
            <span class="text">Sipariş Takibi</span>
            <svg class="action-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 17H3V6a1 1 0 0 1 1-1h9a1 1 0 0 1 1 1v11M5 17h14M5 17l-1 4m15-4l1 4M9 17h6"/>
              <circle cx="7.5" cy="17.5" r="2.5"/>
              <circle cx="16.5" cy="17.5" r="2.5"/>
              <path d="M14 7h4"/>
            </svg>
          </button>
          
          <div class="membership-container">
            <button class="action-btn" @mouseenter="showMembershipDropdown = true" @mouseleave="hideMembershipDropdown">
              <svg class="action-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
                <circle cx="12" cy="7" r="4"/>
              </svg>
              <span class="text">Üyelik</span>
              <svg class="dropdown-arrow" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="m6 9 6 6 6-6"/>
              </svg>
            </button>
            
            <div v-if="showMembershipDropdown" class="membership-dropdown" @mouseenter="showMembershipDropdown = true" @mouseleave="hideMembershipDropdown">
              <button class="dropdown-btn login-btn" @click="login">
                Üye Girişi
              </button>
              <button class="dropdown-btn signup-btn" @click="signup">
                Üye Ol
              </button>
            </div>
          </div>
          
          <button class="action-btn cart-btn-green" @click="showCart">
            <svg class="action-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
              <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/>
              <line x1="3" y1="6" x2="21" y2="6"/>
              <path d="M16 10a4 4 0 0 1-8 0"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <nav class="bottom-nav">
      <div class="container">
        <a v-for="category in categories" :key="category" href="#" class="nav-item" @click="selectCategory(category)">
          {{ category }}
        </a>
      </div>
    </nav>
  </header>
</template>

<script>
import { ref, computed, onMounted, onUnmounted } from 'vue'

export default {
  name: 'Header',
  setup() {
    const searchQuery = ref('')
    const cartItems = ref([
      { id: 1, name: 'Kırmızı Gül Buketi', quantity: 1 },
      { id: 2, name: 'Orkide', quantity: 2 }
    ])
    const showMembershipDropdown = ref(false)

    const cartItemCount = computed(() => {
      return cartItems.value.reduce((total, item) => total + item.quantity, 0)
    })

    const categories = [
      'Çiçek', 
      'Yenilebilir Çiçek', 
      'Doğum Günü', 
      'Gönderim Amacı', 
      'Orkide/Saksı Çiçekleri', 
      'Hediye', 
      'Kişiye Özel', 
      'Hediye Setleri', 
      'El Yapımı Hediyeler'
    ]

    const toggleMembershipDropdown = () => {
      showMembershipDropdown.value = !showMembershipDropdown.value
    }

    const hideMembershipDropdown = () => {
      showMembershipDropdown.value = false;
    }

    const performSearch = () => {
      if (searchQuery.value.trim()) {
        alert('Arama yapılıyor: ' + searchQuery.value)
      }
    }

    const goHome = () => {
      alert('Ana sayfaya gidiliyor')
    }

    const login = () => {
      showMembershipDropdown.value = false
      alert('Üye girişi sayfasına gidiliyor')
    }

    const signup = () => {
      showMembershipDropdown.value = false
      alert('Üye ol sayfasına gidiliyor')
    }

    const showCart = () => {
      alert('Sepet gösteriliyor - Toplam ' + cartItemCount.value + ' ürün')
    }

    const trackOrder = () => {
      alert('Sipariş takibi sayfasına gidiliyor')
    }

    const selectCategory = (category) => {
      alert('Kategori seçildi: ' + category)
    }

    const handleClickOutside = (event) => {
      const membershipContainer = document.querySelector('.membership-container')
      if (membershipContainer && !membershipContainer.contains(event.target)) {
        showMembershipDropdown.value = false
      }
    }

    onMounted(() => {
      document.addEventListener('click', handleClickOutside)
    })

    onUnmounted(() => {
      document.removeEventListener('click', handleClickOutside)
    })

    return {
      searchQuery,
      cartItems,
      showMembershipDropdown,
      cartItemCount,
      categories,
      toggleMembershipDropdown,
      hideMembershipDropdown,
      performSearch,
      goHome,
      login,
      signup,
      showCart,
      trackOrder,
      selectCategory
    }
  }
}
</script>

<style scoped>
.header {
  background: white;
  /* box-shadow'ı tamamen kaldırın veya değiştirin */
  box-shadow: none; /* Yansımalı gölgeyi kaldır */
  font-family: Arial, sans-serif;
  width: 100%; 
  margin: 0;   
  padding: 0;
  position: relative;
  z-index: 1000;
  /* Alt border ekleyin */
  border-bottom: 1px solid #e0e0e0; /* Düz gri çizgi */
}

/* Header'ı daha sağa almak için margin'i arttır */
.container {
  max-width: 1100px;
  margin: 0 0 0 190px; /* 50px yerine 80px - daha sağa kaydı */
  padding: 0 20px; 
  display: flex;
  align-items: center;
}

/* DİKEY BOŞLUK ARTIRILDI */
.main-header {
  background: white;
  padding: 1rem 0;
  border-bottom: 1px solid #e0e0e0; /* Düz gri çizgi */
  width: 100%;
  margin-bottom: 0;
}

.main-header .container {
  justify-content: space-between;
  gap: 0.3rem;
}

/* LOGO BLOK GENİŞLİĞİ KISITLANDI (Sağa kaydırma için) */
.logo {
  width: 160px; 
  flex-shrink: 0;
}

.logo-container {
  display: flex;
  align-items: center;
  cursor: pointer;
  width: 160px; 
}

.logo-image {
  width: 160px; 
  height: 60px;
  object-fit: contain;
}

/* ARAMA ÇUBUĞU DÜZENLEMESİ */
.search-bar {
  display: flex;
  flex: 1;
  
  /* Maksimum genişlik kısaltıldı */
  max-width: 450px; 
  
  background: white;
  border: 1px solid #666;
  border-radius: 8px;
  overflow: hidden;
  
  /* Yükseklik artırıldı */
  height: 45px; 
  
  /* Logoya yaklaştırmak için dış boşluk azaltıldı */
  margin: 0 2rem 0 -10px; 
}

.search-bar:hover {
  background: #f8f9fa;
  border-color: #555;
}

.search-bar:hover .search-input {
  background: #f8f9fa;
}

.search-bar:hover .search-btn {
  background: #4CAF50;
}

.search-input {
  flex: 1;
  /* Yüksekliğe uydurmak için padding artırıldı */
  padding: 0.7rem 1rem; 
  
  border: none;
  outline: none;
  font-size: 0.9rem;
  background: white;
  transition: background-color 0.2s;
  border-radius: 8px 0 0 8px;
}

.search-input:hover {
  background: #f8f9fa;
}

.search-input:focus {
  background: white;
}

.search-btn {
  background: #4CAF50;
  color: white;
  border: none;
  /* Yüksekliğe uydurmak için padding artırıldı */
  padding: 0.5rem; 
  
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 500;
  transition: background-color 0.2s;
  min-width: 35px;
  border-radius: 0 8px 8px 0;
}

.search-btn:hover {
  background: #2196F3;
}

.header-actions {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  min-width: 180px;
  justify-content: flex-end;
}

.action-btn {
  display: flex;
  flex-direction: row;
  align-items: center;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.3rem 0.5rem;
  border-radius: 4px;
  transition: background-color 0.2s;
  gap: 0.3rem;
  white-space: nowrap;
}

.action-btn:hover {
  background: #f5f5f5;
}

.action-btn .text {
  font-size: 0.9rem; /* Aksiyon yazıları boyutu */
  color: #666;
  white-space: nowrap;
  order: 2;
}

.action-icon {
  color: #666;
  order: 1;
}

.dropdown-arrow {
  color: #666;
  order: 3;
  margin-left: 0.2rem;
}

.cart-btn-green {
  background: #4CAF50 !important;
  border-radius: 4px;
  padding: 0.4rem 0.5rem;
}

.cart-btn-green:hover {
  background: #45a049 !important;
}

.cart-btn-green .action-icon {
  color: white !important;
  stroke: white !important;
  width: 16px;
  height: 16px;
}

.bottom-nav {
  background: white; /* Slider ile aynı beyaz */
  border-top: 1px solid #e9ecef;
  border-bottom: 1px solid #e9ecef;
  padding: 0.8rem 0;
  overflow-x: auto;
  width: 100%;
  position: relative;
  margin-bottom: 0;
}

.bottom-nav .container {
  gap: 0;
  justify-content: flex-start;
}

.nav-item {
  color: #333;
  text-decoration: none;
  font-size: 0.8rem; /* Alt menü yazı boyutu güncellendi */
  font-weight: 500;
  white-space: nowrap;
  padding: 0.2rem 0.6rem; 
  transition: color 0.2s;
  position: relative;
  border-right: 1px solid #f0f0f0;
  display: block;
}

.nav-item:last-child {
  border-right: none;
}

.nav-item:hover {
  color: #2196F3;
}

.nav-item:hover::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  right: 0;
  height: 2px;
  background: #2196F3;
}

.membership-container {
  position: relative;
  display: inline-block;
}

.membership-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 0.3rem;
  min-width: 100px;
  z-index: 1000;
  margin-top: 0.2rem;
}

.dropdown-btn {
  width: 100%;
  padding: 0.4rem 0.6rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;
  font-weight: 500;
  transition: all 0.2s ease;
  text-align: center;
  margin-bottom: 0.15rem;
}

.dropdown-btn:last-child {
  margin-bottom: 0;
}

.login-btn {
  background: #4CAF50;
  color: white;
}

.login-btn:hover {
  background: #45a049;
}

.signup-btn {
  background: white;
  color: #333;
  border: 1px solid #e0e0e0 !important;
}

.signup-btn:hover {
  background: #f8f9fa;
  border-color: #ccc !important;
}

@media (max-width: 768px) {
  .main-header .container {
    flex-direction: column;
    gap: 0.6rem;
  }
  
  .search-bar {
    max-width: 100%;
    height: 30px;
    order: 2;
    margin: 0 1rem;
  }
  
  .header-actions {
    width: 100%;
    justify-content: space-around;
    order: 3;
    margin-right: 0;
    min-width: auto;
  }
  
  .logo {
    order: 1;
    margin-left: 0;
    width: auto;
  }
  
  .logo-container {
    width: auto;
  }
  
  .bottom-nav .container {
    gap: 0.3rem;
    padding-left: 1rem;
  }

  .membership-dropdown {
    right: -50%;
  }
  
  .nav-item {
    font-size: 0.7rem;
    padding: 0.15rem 0.4rem;
  }
  
  .action-btn .text {
    font-size: 0.7rem;
  }
}
</style>