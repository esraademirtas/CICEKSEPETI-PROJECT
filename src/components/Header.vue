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
          
          <!-- Hesabım -->
          <div class="membership-container">
            <button class="action-btn" @mouseenter="showAccountDropdown = true" @mouseleave="hideAccountDropdown">
              <svg class="action-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/>
                <circle cx="12" cy="7" r="4"/>
              </svg>
              <span class="text">Hesabım</span>
              <svg class="dropdown-arrow" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="m6 9 6 6 6-6"/>
              </svg>
            </button>
            
            <div v-if="showAccountDropdown" class="account-dropdown" @mouseenter="showAccountDropdown = true" @mouseleave="hideAccountDropdown">
              <div class="dropdown-section">
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('siparislerim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2M9 5a2 2 0 0 0 2 2h2a2 2 0 0 0 2-2M9 5a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2"/>
                  </svg>
                  Siparişlerim
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('kuponlarim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/>
                    <polyline points="14 2 14 8 20 8"/>
                    <path d="m9 15 2 2 4-4"/>
                  </svg>
                  Kuponlarım
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('degerlendirmelerim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
                  </svg>
                  Değerlendirmelerim
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('cuzdanim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <rect x="2" y="5" width="20" height="14" rx="2"/>
                    <path d="M2 10h20"/>
                  </svg>
                  Cüzdanım
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('favorilerim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/>
                  </svg>
                  Favorilerim
                </a>
              </div>
              
              <div class="dropdown-section">
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('hatirlatma')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <polyline points="12 6 12 12 16 14"/>
                  </svg>
                  Hatırlatma Servisi
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('uyelik')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/>
                    <circle cx="12" cy="7" r="4"/>
                  </svg>
                  Üyelik Bilgilerim
                </a>
                <a href="#" class="dropdown-item" @click.prevent="navigateTo('mesajlarim')">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                  </svg>
                  Mesajlarım
                </a>
              </div>
              
              <div class="dropdown-section">
                <a href="#" class="dropdown-item logout" @click.prevent="logout">
                  <svg class="dropdown-icon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
                    <polyline points="16 17 21 12 16 7"/>
                    <line x1="21" y1="12" x2="9" y2="12"/>
                  </svg>
                  Çıkış Yap
                </a>
              </div>
            </div>
          </div>
          
          <!-- Üyelik -->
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

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const searchQuery = ref('')
//sepette 1 ürün
const cartItems = ref([
  { id: 1, name: 'Çizgili Cam Vazoda 5 Pembe Gül ve Gardak Güller', quantity: 1 },
])
const showMembershipDropdown = ref(false)
const showAccountDropdown = ref(false)
const cartItemCount = computed(() => {
  return cartItems.value.reduce((total, item) => total + item.quantity, 0)
})

// STATIC DATA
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

const navigateTo = (page) => {
  showAccountDropdown.value = false
  alert(`${page} sayfasına gidiliyor`)
}

const logout = () => {
  showAccountDropdown.value = false
  alert('Çıkış yapılıyor...')
}

// DROPDOWN CONTROLS
const toggleMembershipDropdown = () => {
  showMembershipDropdown.value = !showMembershipDropdown.value
}

const hideMembershipDropdown = () => {
  showMembershipDropdown.value = false
}

const hideAccountDropdown = () => {
  showAccountDropdown.value = false
}

// CLICK OUTSIDE DETECTION
const handleClickOutside = (event) => {
  const membershipContainers = document.querySelectorAll('.membership-container')
  
  // Üyelik dropdown kontrolü 
  if (membershipContainers[1] && !membershipContainers[1].contains(event.target)) {
    showMembershipDropdown.value = false
  }
  
  // Hesabım dropdown kontrolü 
  if (membershipContainers[0] && !membershipContainers[0].contains(event.target)) {
    showAccountDropdown.value = false
  }
}

// LIFECYCLE HOOKS
onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.header {
  background: white;
  box-shadow: none;
  font-family: Arial, sans-serif;
  width: 100%; 
  margin: 0;   
  padding: 0;
  position: relative;
  z-index: 1000;
  border-bottom: 1px solid #e0e0e0;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px; 
  display: flex;
  align-items: center;
}

.main-header {
  background: white;
  padding: 1rem 0;
  border-bottom: 1px solid #e0e0e0;
  width: 100%;
  margin-bottom: 0;
}

.main-header .container {
  justify-content: space-between;
  gap: 0.3rem;
}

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

.search-bar {
  display: flex;
  flex: 1;
  max-width: 450px; 
  background: white;
  border: 1px solid #666;
  border-radius: 8px;
  overflow: hidden;
  height: 45px; 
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
  font-size: 0.9rem;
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
  background: white;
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
  font-size: 0.8rem;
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
  z-index: 1100;
  margin-top: 0.2rem;
}

.account-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  padding: 0.8rem 0;
  min-width: 220px;
  z-index: 1101;
  margin-top: 0.2rem;
}

.dropdown-section {
  padding: 0 0;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.6rem 1rem;
  color: #333;
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 500;
  transition: all 0.2s ease;
  border: none;
  background: none;
  width: 100%;
  text-align: left;
  cursor: pointer;
}

.dropdown-item:hover {
  background: #f8f9fa;
  color: #2196F3;
}

.dropdown-item.logout {
  color: #dc3545;
}

.dropdown-item.logout:hover {
  background: #f8d7da;
  color: #c82333;
}

.dropdown-icon {
  flex-shrink: 0;
  color: #666;
}

.dropdown-item:hover .dropdown-icon {
  color: #2196F3;
}

.dropdown-item.logout:hover .dropdown-icon {
  color: #c82333;
}

.dropdown-divider {
  height: 1px;
  background: #e9ecef;
  margin: 0.5rem 0;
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

  .membership-dropdown,
  .account-dropdown {
    right: 0;
    left: auto;
  }
  
  .nav-item {
    font-size: 0.7rem;
    padding: 0.15rem 0.4rem;
  }
  
  .action-btn .text {
    font-size: 0.7rem;
  }
  
  .account-dropdown {
    min-width: 200px;
  }
}
</style>