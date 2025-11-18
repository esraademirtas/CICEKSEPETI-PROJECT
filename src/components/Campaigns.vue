<template>
  <div class="campaigns-container">
    <!-- ÜST SATIR - 2 BÜYÜK KART -->
    <div class="top-row">
      <div class="campaign-card large-card card-1" @click="navigateToCategory('flower-arrangements')">
        <div class="campaign-content">
          <div class="campaign-title">ÇİÇEK ARANJMANLARI</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>

      <div class="campaign-card large-card card-2" @click="navigateToCategory('birthday-flowers')">
        <div class="campaign-content">
          <div class="campaign-title">DOĞUM GÜNÜ ÇİÇEKLERİ</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>
    </div>

    <!-- İKİNCİ SATIR - 3 KART -->
    <div class="bottom-row">
      <div class="campaign-card card-3" @click="navigateToCategory('autumn-sale')">
        <div class="campaign-content">
          <div class="campaign-title">SONBAHAR İNDİRİMİ</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>

      <div class="campaign-card card-4" @click="navigateToCategory('bestsellers')">
        <div class="campaign-content">
          <div class="campaign-title">ÇOK SATANLAR</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>

      <div class="campaign-card card-5" @click="navigateToCategory('october-innocence')">
        <div class="campaign-content">
          <div class="campaign-title">EKİM'İN MASUMİYETİ</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>
    </div>

    <!-- YENİ SATIR - 2 KART -->
    <div class="new-row">
      <div class="campaign-card large-card card-6" @click="navigateToCategory('new-products')">
        <div class="campaign-content">
          <div class="campaign-title">YENİ ÜRÜNLER</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>

      <div class="campaign-card large-card card-7" @click="navigateToCategory('gourmet-tastes')">
        <div class="campaign-content">
          <div class="campaign-title">GURME LEZZETLER</div>
          <div class="delivery-badge">AYNI GÜN TESLİMAT</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Campaigns',
  setup() {
    const navigateToCategory = (category) => {
      const categoryNames = {
        'flower-arrangements': 'Çiçek Aranjmanları',
        'birthday-flowers': 'Doğum Günü Çiçekleri',
        'autumn-sale': 'Sonbahar İndirimi',
        'bestsellers': 'Çok Satanlar',
        'october-innocence': 'Ekim\'in Masumiyeti',
        'new-products': 'Yeni Ürünler',
        'gourmet-tastes': 'Gurme Lezzetler'
      };
      
      alert(`${categoryNames[category]} kategorisine yönlendiriliyorsunuz... 🎯`);
    }

    return {
      navigateToCategory
    }
  }
}
</script>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

.campaigns-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px 20px 20px 50px;
    background: white;
    border-bottom: none;
}

.top-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
    margin-bottom: 15px;
}

.bottom-row {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 15px;
    margin-bottom: 15px;
}

.new-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.campaign-card {
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    cursor: pointer;
    transition: all 0.3s ease;
    height: 180px; /* Normal kart yüksekliği azaltıldı */
    position: relative;
    display: flex;
    align-items: flex-end;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    border: 2px solid transparent;
}

.campaign-card:hover {
    transform: none;
    border: 2px solid #d1d1d1;
    box-shadow: 0 6px 20px rgba(0,0,0,0.25);
}

.large-card {
    height: 200px; /* Büyük kart yüksekliği de azaltıldı */
    border-radius: 8px;
}

.campaign-content {
    display: none;
}

.campaign-title, .delivery-badge {
    display: none;
}

/* Kart arka plan stilleri */
.card-1 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/5bc68c71-72ff-45c6-bdba-e2eda35001c0/Cicek-Aranjmanlari-tur.jpg');
    background-size: cover;
    background-position: center 30%;
    border-radius: 8px;
}

.card-2 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/1693e991-32f5-4a82-a553-6d0a23459b38/Cok-Satanlar-Cicek-Bonnyfood-tur.jpg');
    background-size: cover;
    background-position: center 40%;
    border-radius: 8px;
}

/* 3. KART - Doğum Günü Çiçekleri */
.card-3 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/f7ec45ea-d47f-4e49-a8a4-1e3dd989aab8/Dogum-Gunu-Cicekleri-tur.jpg');
    background-size: cover;
    background-position: center 45%; /* Pozisyon ayarlandı */
    border-radius: 8px;
    height: 160px; /* 3. kart için daha kısa yükseklik */
}

/* 4. KART - Kasım Ayı Çiçeği */
.card-4 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/cd040bab-945b-49ef-bd3c-68f64bc9d016/Kasim-Ayi-Cicegi-tur.jpg');
    background-size: cover;
    background-position: center 50%; /* Pozisyon ayarlandı */
    border-radius: 8px;
    height: 160px; /* 4. kart için daha kısa yükseklik */
}

/* 5. KART - Yeni İş Çiçekleri */
.card-5 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/98c841b1-73cc-4cce-afd0-fd090c2b6598/Yeni-Is-Cicekleri-tur.jpg');
    background-size: cover;
    background-position: center 48%; /* Pozisyon ayarlandı */
    border-radius: 8px;
    height: 160px; /* 5. kart için daha kısa yükseklik */
}

.card-6 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/382a31df-d328-4121-9094-173ecdfe0169/Yeni-Urunler-tur.jpg');
    background-size: cover;
    background-position: center 30%;
    border-radius: 8px;
}

.card-7 {
    background-image: url('https://cdn04.ciceksepeti.com/sliders/4adc98fa-a614-421a-959e-90ebd398b28d/Gurme-Lezzetler-tur.jpg');
    background-size: cover;
    background-position: center 35%;
    border-radius: 8px;
}

@media (max-width: 768px) {
    .campaigns-container {
        padding: 15px 15px 15px 15px;
    }
    
    .top-row, .bottom-row, .new-row {
        grid-template-columns: 1fr;
    }
    .campaign-card {
        height: 150px; /* Mobilde normal kart yüksekliği */
        border-radius: 8px;
        background-size: cover;
    }
    .large-card {
        height: 170px; /* Mobilde büyük kart yüksekliği */
        border-radius: 8px;
        background-size: cover;
    }
    
    /* Mobilde 3, 4, 5. kartlar için daha kısa yükseklik */
    .card-3, .card-4, .card-5 {
        height: 140px; /* Mobilde daha kısa */
        background-size: cover;
        background-position: center 45%;
    }
    
    .card-1, .card-2, .card-6, .card-7 {
        background-size: cover;
        border-radius: 8px;
    }
}
</style>