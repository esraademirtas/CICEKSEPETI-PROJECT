<template>
  <div id="app">
    <Header />
    <main class="main-content">
      <div class="content-wrapper">
        <CategorySlider />
        <Campaigns />
        </div>
    </main>
    <Footer />
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Campaigns from './components/Campaigns.vue' 
import CategorySlider from './components/CategorySlider.vue'
// Diğer component import'ları
</script>

<style> 
/* Sadece #app ve ana layout stilleri burada kalacak */

/* 1. Ana Uygulama Kapsayıcısı */
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  width: 100%;
}

/* 2. ANA İÇERİK ALANI (Tüm Genişlikte Beyaz Arka Plan) */
.main-content {
  flex: 1;
  display: flex;
  justify-content: center; /* İçindeki sarıcıyı ortalamak için */
  width: 100%;
  
  /* Boşlukları kaldırıyoruz */
  padding: 0; 
  background-color: #ffffff; /* Arka planı kesinlikle beyaz yapar */
}

/* 3. İÇERİK SARICISI (Header içeriğiyle aynı genişlikte ortalamak için) */
.content-wrapper {
  /* KRİTİK DEĞİŞİKLİK: Header ile aynı maksimum genişlik */
  max-width: 1200px; 
  width: 100%;
  margin: 0 auto; /* Ortalamayı sağlar */
  
  /* Boşluklar */
  padding: 0 20px 20px 20px; 
}

/* ... Diğer App.vue'ya özgü stilleriniz varsa buraya eklenebilir ... */
</style>