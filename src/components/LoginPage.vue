<template>
  <div class="login-wrapper">
    <div class="login-container">
      <div class="login-tabs">
        <button 
          class="tab" 
          :class="{ active: activeTab === 'login' }"
          @click="activeTab = 'login'"
        >
          {{ loginAyarlari.girisYap }}
        </button>
        <button 
          class="tab disabled-tab" 
          :class="{ active: activeTab === 'register' }"
          disabled
        >
          {{ loginAyarlari.uyeOl }}
        </button>
      </div>

      <form @submit.prevent="handleLogin">
        <div class="form-group">
          <label class="form-label">{{ loginAyarlari.emailEtiket }}</label>
          <input 
            v-model="email" 
            type="email" 
            class="form-input" 
            :placeholder="loginAyarlari.emailPlaceholder"
            required
          >
          <div class="error-message" :class="{ show: emailError }">
            {{ loginAyarlari.emailHata }}
          </div>
        </div>

        <div class="form-group">
          <label class="form-label">{{ loginAyarlari.sifreEtiket }}</label>
          <div class="password-input-container">
            <input 
              v-model="password" 
              :type="showPassword ? 'text' : 'password'" 
              class="form-input password-input" 
              :placeholder="loginAyarlari.sifrePlaceholder"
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
            {{ loginAyarlari.sifreHata }}
          </div>
        </div>

        <div class="forgot-password">
          <a href="#" @click.prevent="forgotPassword">{{ loginAyarlari.sifremiUnuttum }}</a>
        </div>

        <button type="submit" class="login-btn">
          {{ loginAyarlari.girisYap }}
        </button>
      </form>

      <div class="social-login">
        <div class="social-divider">
          <span>{{ loginAyarlari.digerGiris }}</span>
        </div>
        
        <div class="social-buttons">
          <button 
            v-for="sosyal in sosyalGirisler" 
            :key="sosyal.tip"
            class="social-btn" 
            :class="sosyal.tip"
            @click="sosyalGiris(sosyal.tip)"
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
  name: 'LoginPage',
  components: {
    FacebookIcon,
    GoogleIcon
  },
  props: {
    loginAyarlari: {
      type: Object,
      default: () => ({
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
      })
    },
    sosyalGirisler: {
      type: Array,
      default: () => [
        {
          tip: "facebook",
          text: "Facebook İle Giriş Yap",
          icon: "FacebookIcon"
        },
        {
          tip: "google", 
          text: "Google İle Giriş Yap",
          icon: "GoogleIcon"
        }
      ]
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
    const showPassword = ref(false)
    const activeTab = ref('login')
    const email = ref('')
    const password = ref('')
    const emailError = ref(false)
    const passwordError = ref(false)

    const validateEmail = (email) => {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return re.test(email)
    }

    const togglePasswordVisibility = () => {
      showPassword.value = !showPassword.value
    }

    const handleLogin = () => {
      emailError.value = !validateEmail(email.value)
      passwordError.value = password.value.length < 6

      if (!emailError.value && !passwordError.value) {
        emit('login-success', {
          email: email.value,
          password: password.value
        })
      } else {
        emit('login-error', {
          emailError: emailError.value,
          passwordError: passwordError.value
        })
      }
    }

    const forgotPassword = () => {
      emit('forgot-password-clicked')
    }

    const sosyalGiris = (tip) => {
      emit('social-login', tip)
    }

    return {
      showPassword,
      activeTab,
      email,
      password,
      emailError,
      passwordError,
      togglePasswordVisibility,
      handleLogin,
      forgotPassword,
      sosyalGiris
    }
  }
}
</script>

<style scoped>
.login-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  padding: 40px 20px;
}

.login-container {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 500px;
  padding: 60px 55px;
}

.login-tabs {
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

.form-group {
  margin-bottom: 15px;
}

.form-label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
  color: #333;
  font-size: 15px;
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

.forgot-password {
  text-align: right;
  margin-bottom: 25px;
}

.forgot-password a {
  color: #1565C0;
  text-decoration: none;
  font-size: 14px;
}

.forgot-password a:hover {
  text-decoration: none;
}

.login-btn {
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
}

.login-btn:hover {
  background: #45a049;
}

.social-login {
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

.disabled-tab {
  color: #999 !important;
  cursor: not-allowed !important;
}

.disabled-tab:hover {
  color: #999 !important;
  background: none !important;
}
</style>