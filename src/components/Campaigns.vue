<template>
  <div class="campaigns-container">
    <!-- ÜST SATIR - 2 BÜYÜK KART -->
    <div class="top-row">
      <div 
        v-for="campaign in ustKampanyalar" 
        :key="campaign.id"
        class="campaign-card large-card" 
        :class="'card-' + campaign.id"
        :style="{ backgroundImage: 'url(' + campaign.resim + ')' }"
        @click="navigateToCategory(campaign.kategori)"
      >
        <div class="campaign-content">
          <div class="campaign-title">{{ campaign.baslik }}</div>
          <div class="delivery-badge">{{ campaign.teslimat }}</div>
        </div>
      </div>
    </div>

    <!-- İKİNCİ SATIR - 3 KART -->
    <div class="bottom-row">
      <div 
        v-for="campaign in ortaKampanyalar" 
        :key="campaign.id"
        class="campaign-card" 
        :class="'card-' + campaign.id"
        :style="{ backgroundImage: 'url(' + campaign.resim + ')' }"
        @click="navigateToCategory(campaign.kategori)"
      >
        <div class="campaign-content">
          <div class="campaign-title">{{ campaign.baslik }}</div>
          <div class="delivery-badge">{{ campaign.teslimat }}</div>
        </div>
      </div>
    </div>

    <!-- YENİ SATIR - 2 KART -->
    <div class="new-row">
      <div 
        v-for="campaign in altKampanyalar" 
        :key="campaign.id"
        class="campaign-card large-card" 
        :class="'card-' + campaign.id"
        :style="{ backgroundImage: 'url(' + campaign.resim + ')' }"
        @click="navigateToCategory(campaign.kategori)"
      >
        <div class="campaign-content">
          <div class="campaign-title">{{ campaign.baslik }}</div>
          <div class="delivery-badge">{{ campaign.teslimat }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Campaigns',
  props: {
    kampanyalar: {
      type: Object,
      default: () => ({
        ustKampanyalar: [
          {
            id: 1,
            baslik: "ÇİÇEK ARANJMANLARI",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/5bc68c71-72ff-45c6-bdba-e2eda35001c0/Cicek-Aranjmanlari-tur.jpg",
            kategori: "flower-arrangements"
          },
          {
            id: 2,
            baslik: "DOĞUM GÜNÜ ÇİÇEKLERİ",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/1693e991-32f5-4a82-a553-6d0a23459b38/Cok-Satanlar-Cicek-Bonnyfood-tur.jpg",
            kategori: "birthday-flowers"
          }
        ],
        ortaKampanyalar: [
          {
            id: 3,
            baslik: "SONBAHAR İNDİRİMİ",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/f7ec45ea-d47f-4e49-a8a4-1e3dd989aab8/Dogum-Gunu-Cicekleri-tur.jpg",
            kategori: "autumn-sale"
          },
          {
            id: 4,
            baslik: "ÇOK SATANLAR",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/cd040bab-945b-49ef-bd3c-68f64bc9d016/Kasim-Ayi-Cicegi-tur.jpg",
            kategori: "bestsellers"
          },
          {
            id: 5,
            baslik: "EKİM'İN MASUMİYETİ",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/98c841b1-73cc-4cce-afd0-fd090c2b6598/Yeni-Is-Cicekleri-tur.jpg",
            kategori: "october-innocence"
          }
        ],
        altKampanyalar: [
          {
            id: 6,
            baslik: "YENİ ÜRÜNLER",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/382a31df-d328-4121-9094-173ecdfe0169/Yeni-Urunler-tur.jpg",
            kategori: "new-products"
          },
          {
            id: 7,
            baslik: "GURME LEZZETLER",
            teslimat: "AYNI GÜN TESLİMAT",
            resim: "https://cdn04.ciceksepeti.com/sliders/4adc98fa-a614-421a-959e-90ebd398b28d/Gurme-Lezzetler-tur.jpg",
            kategori: "gourmet-tastes"
          }
        ]
      })
    }
  },
  setup(props, { emit }) {
    const navigateToCategory = (category) => {
      emit('campaign-clicked', category);
    }

    return {
      navigateToCategory,
      ustKampanyalar: props.kampanyalar.ustKampanyalar,
      ortaKampanyalar: props.kampanyalar.ortaKampanyalar,
      altKampanyalar: props.kampanyalar.altKampanyalar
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
    height: 180px;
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
    height: 200px;
    border-radius: 8px;
}

.campaign-content {
    display: none;
}

.campaign-title, .delivery-badge {
    display: none;
}

/* Kart arka plan stilleri - Artık inline style ile yönetiliyor */
.card-1, .card-2, .card-3, .card-4, .card-5, .card-6, .card-7 {
    border-radius: 8px;
}

.card-3, .card-4, .card-5 {
    height: 160px;
}

@media (max-width: 768px) {
    .campaigns-container {
        padding: 15px 15px 15px 15px;
    }
    
    .top-row, .bottom-row, .new-row {
        grid-template-columns: 1fr;
    }
    .campaign-card {
        height: 150px;
        border-radius: 8px;
        background-size: cover;
    }
    .large-card {
        height: 170px;
        border-radius: 8px;
        background-size: cover;
    }
    
    .card-3, .card-4, .card-5 {
        height: 140px;
        background-size: cover;
        background-position: center 45%;
    }
    
    .card-1, .card-2, .card-6, .card-7 {
        background-size: cover;
        border-radius: 8px;
    }
}
</style>