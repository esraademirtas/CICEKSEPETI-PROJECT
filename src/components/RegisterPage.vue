<template>
  <div class="register-wrapper">
    <div class="register-container">
      <div class="register-tabs">
        <button 
          class="tab" 
          :class="{ active: activeTab === 'login' }"
          @click="goToLogin"
        >
          {{ kayitAyarlari.girisYap }}
        </button>
        <button 
          class="tab active" 
          :class="{ active: activeTab === 'register' }"
        >
          {{ kayitAyarlari.uyeOl }}
        </button>
      </div>

      <div class="user-type-tabs">
        <button 
          v-for="userType in kullaniciTipleri" 
          :key="userType.value"
          class="user-type-tab" 
          :class="{ active: secilenKullaniciTipi === userType.value }"
          @click="secilenKullaniciTipi = userType.value"
        >
          {{ userType.label }}
        </button>
      </div>

      <form @submit.prevent="handleRegister">
        <div class="form-group">
          <label class="form-label">{{ kayitAyarlari.adSoyadEtiket }}</label>
          <input 
            v-model="fullName" 
            type="text" 
            class="form-input" 
            :placeholder="kayitAyarlari.adSoyadPlaceholder"
            required
          >
          <div class="error-message" :class="{ show: nameError }">
            {{ kayitAyarlari.adSoyadHata }}
          </div>
        </div>

        <div class="form-group">
          <label class="form-label">{{ kayitAyarlari.emailEtiket }}</label>
          <input 
            v-model="email" 
            type="email" 
            class="form-input" 
            :placeholder="kayitAyarlari.emailPlaceholder"
            required
          >
          <div class="error-message" :class="{ show: emailError }">
            {{ kayitAyarlari.emailHata }}
          </div>
        </div>

        <div class="form-group">
          <label class="form-label">{{ kayitAyarlari.sifreEtiket }}</label>
          <div class="password-input-container">
            <input 
              v-model="password" 
              :type="showPassword ? 'text' : 'password'" 
              class="form-input password-input" 
              :placeholder="kayitAyarlari.sifrePlaceholder"
              required
            >
            <button type="button" class="password-toggle" @click="togglePasswordVisibility">
              <svg v-if="showPassword" width="20" height="20" viewBox="0 0 24 24" fill="#666">
                <path d="M12 7c2.76 0 5 2.24 5 5 0 .65-.13 1.26-.36 1.83l2.92 2.92c1.51-1.26 2.7-2.89 3.43-4.75-1.73-4.39-6-7.5-11-7.5-1.4 0-2.74.25-3.98.7l2.16 2.16C10.74 7.13 11.35 7 12 7zM2 4.27l2.28 2.28.46.46C3.08 8.3 1.78 10.02 1 12c1.73 4.39 6 7.5 11 7.5 1.55 0 3.03-.3 4.38-.84l.42.42L19.73 22 21 20.73 3.27 3 2 4.27zM7.53 9.8l1.55 1.55c-.05.21-.08.43-.08.65 0 1.66 1.34 3 3 3 .22 0 .44-.03.65-.08l1.55 1.55c-.67.33-1.41.53-2.2.53-2.76 0-5-2.24-5-5 0-.79.2-1.53.53-2.2zm4.31-.78l3.15 3.15.02-.16c0-1.66-1.34-3-3-3l-.17.01z"/>
              </svg>
              <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="#666">
                <path d="M12 4.5C7 4.5 2.73 7.61 1 12c1.73 4.39 6 7.5 11 7.5s9.27-3.11 11-7.5c-1.73-4.39-6-7.5-11-7.5zM12 17c-2.76 0-5-2.24-5-5s2.24-5 5-5 5 2.24 5 5-2.24 5-5 5zm0-8c-1.66 0-3 1.34-3 3s1.34 3 3 3 3-1.34 3-3-1.34-3-3-3z"/>
              </svg>
            </button>
          </div>
          <div class="error-message" :class="{ show: passwordError }">
            {{ kayitAyarlari.sifreHata }}
          </div>
        </div>

        <div class="checkbox-group">
          <label class="checkbox-label">
            <input 
              v-model="commercialAgreement" 
              type="checkbox" 
              class="checkbox-input"
            >
            <span>{{ sozlesmeler.ticariIleti }}</span>
          </label>
        </div>

        <div class="checkbox-group">
          <label class="checkbox-label">
            <input 
              v-model="privacyAgreement" 
              type="checkbox" 
              class="checkbox-input"
              required
            >
            <span>{{ sozlesmeler.gizlilikSozlesmesi }} <span class="required">*</span></span>
          </label>
        </div>

        <div class="agreement-text">
          {{ sozlesmeler.uyelikSozlesmesi }}
        </div>

        <button 
          type="submit" 
          class="register-btn"
          :disabled="!privacyAgreement"
        >
          {{ kayitAyarlari.uyeOl }}
        </button>
      </form>

      <div class="social-register">
        <div class="social-divider">
          <span>{{ kayitAyarlari.digerUyeOl }}</span>
        </div>
        
        <div class="social-buttons">
          <button 
            v-for="sosyal in sosyalKayitlar" 
            :key="sosyal.tip"
            class="social-btn" 
            :class="sosyal.tip"
            @click="sosyalKayit(sosyal.tip)"
          >
            <component :is="sosyal.icon" />
            {{ sosyal.text }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

// SVG Icon Components
const FacebookIcon = {
  template: `
    <svg width="22" height="22" viewBox="0 0 24 24" fill="#1877F2">
      <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
    </svg>
  `
}

const GoogleIcon = {
  template: `
    <svg width="22" height="22" viewBox="0 0 24 24">
      <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
      <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
      <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
      <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
    </svg>
  `
}

export default {
  name: 'RegisterPage',
  components: {
    FacebookIcon,
    GoogleIcon
  },
  props: {
    kayitAyarlari: {
      type: Object,
      default: () => ({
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
      })
    },
    kullaniciTipleri: {
      type: Array,
      default: () => [
        {
          value: "individual",
          label: "Bireysel"
        },
        {
          value: "corporate",
          label: "Kurumsal"
        }
      ]
    },
    sosyalKayitlar: {
      type: Array,
      default: () => [
        {
          tip: "facebook",
          text: "Facebook ile Üye Ol",
          icon: "FacebookIcon"
        },
        {
          tip: "google",
          text: "Google ile Üye Ol", 
          icon: "GoogleIcon"
        }
      ]
    },
    sozlesmeler: {
      type: Object,
      default: () => ({
        ticariIleti: "Çiçeksepeti.com tarafından tarafıma ticari elektronik ileti gönderilmesine izin veriyorum.",
        gizlilikSozlesmesi: "Kişisel Verilerin İstenmesi ve Aktarımına Dair Aydınlatma Metni'ni okudum, anladım.",
        uyelikSozlesmesi: "Üyelik oluşturmakla Üyelik Sözleşmesi'ni kabul etmiş olursunuz."
      })
    },
    tema: {
      type: Object,
      default: () => ({
        renk: "#4CAF50",
        arkaplan: "white"
      })
    }
  },
  setup(props, { emit }) {
    const activeTab = ref('register')
    const secilenKullaniciTipi = ref('individual')
    const fullName = ref('')
    const email = ref('')
    const password = ref('')
    const showPassword = ref(false)
    const commercialAgreement = ref(false)
    const privacyAgreement = ref(false)
    const nameError = ref(false)
    const emailError = ref(false)
    const passwordError = ref(false)

    const validateEmail = (email) => {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return re.test(email)
    }

    const validateName = (name) => {
      return name.trim().length >= 2 && name.includes(' ')
    }

    const togglePasswordVisibility = () => {
      showPassword.value = !showPassword.value
    }

    const handleRegister = () => {
      nameError.value = !validateName(fullName.value)
      emailError.value = !validateEmail(email.value)
      passwordError.value = password.value.length < 6

      if (!nameError.value && !emailError.value && !passwordError.value && privacyAgreement.value) {
        emit('register-success', {
          fullName: fullName.value,
          email: email.value,
          userType: secilenKullaniciTipi.value,
          commercialAgreement: commercialAgreement.value
        })
      } else if (!privacyAgreement.value) {
        emit('register-error', 'Gizlilik sözleşmesi kabul edilmedi')
      } else {
        emit('register-error', 'Formda hatalar var')
      }
    }

    const goToLogin = () => {
      emit('go-to-login')
    }

    const sosyalKayit = (tip) => {
      emit('social-register', tip)
    }

    return {
      activeTab,
      secilenKullaniciTipi,
      fullName,
      email,
      password,
      showPassword,
      commercialAgreement,
      privacyAgreement,
      nameError,
      emailError,
      passwordError,
      togglePasswordVisibility,
      handleRegister,
      goToLogin,
      sosyalKayit
    }
  }
}
</script>

<style scoped>
.register-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  padding: 40px 20px;
}

.register-container {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 500px;
  padding: 60px 55px;
}

.register-tabs {
  display: flex;
  border-bottom: 1px solid #e0e0e0;
  margin-bottom: 25px;
}

.tab {
  flex: 1;
  padding: 16px;
  text-align: center;
  background: none;
  border: none;
  font-size: 18px;
  font-weight: 500;
  cursor: pointer;
  color: #666;
  transition: color 0.2s;
}

.tab.active {
  color: #4CAF50;
  border-bottom: 2px solid #4CAF50;
}

.tab:hover {
  color: #4CAF50;
}

.user-type-tabs {
  display: flex;
  background: #f8f9fa;
  border-radius: 6px;
  padding: 4px;
  margin-bottom: 25px;
}

.user-type-tab {
  flex: 1;
  padding: 12px;
  text-align: center;
  background: none;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  color: #666;
  transition: all 0.2s;
}

.user-type-tab.active {
  background: white;
  color: #4CAF50;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #333;
  font-size: 14px;
}

.form-input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 15px;
  transition: all 0.2s;
  background: white;
}

.form-input:hover {
  background: #f8f9fa;
  border-color: #bbb;
}

.form-input:focus {
  outline: none;
  border-color: #4CAF50;
}

.form-input::placeholder {
  color: #999;
}

.checkbox-group {
  margin-bottom: 15px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 13px;
  color: #555;
  line-height: 1.4;
  cursor: pointer;
}

.checkbox-input {
  margin-top: 2px;
  min-width: 16px;
  height: 16px;
  accent-color: #4CAF50;
}

.required {
  color: #d32f2f;
}

.agreement-text {
  font-size: 12px;
  color: #666;
  margin-top: 20px;
  text-align: center;
  line-height: 1.4;
}

.register-btn {
  width: 100%;
  padding: 14px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 17px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
  margin-top: 20px;
}

.register-btn:hover {
  background: #45a049;
}

.register-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.social-register {
  margin-top: 30px;
  text-align: center;
}

.social-divider {
  position: relative;
  margin-bottom: 20px;
  color: #666;
  font-size: 14px;
}

.social-divider::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #e0e0e0;
}

.social-divider span {
  background: white;
  padding: 0 15px;
  position: relative;
}

.social-buttons {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.social-btn {
  padding: 14px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  font-size: 15px;
  transition: background-color 0.2s;
  width: 100%;
}

.social-btn:hover {
  background: #f5f5f5;
}

.error-message {
  color: #d32f2f;
  font-size: 12px;
  margin-top: 5px;
  display: none;
}

.error-message.show {
  display: block;
}

.password-input-container {
  position: relative;
  width: 100%;
}

.password-input {
  padding-right: 50px !important;
}

.password-toggle {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s;
}

.password-toggle:hover {
  background: #f0f0f0;
}
</style>