<template>
  <div class="app-container">
    <!-- Sol Component Listesi -->
    <div class="sidebar">
      <h2 class="sidebar-title">Component'ler</h2>
      <div class="component-list">
        <div
          v-for="component in components"
          :key="component.id"
          class="component-item"
          :class="{ active: activeComponent === component.id }"
          @click="setActiveComponent(component.id)"
        >
          <i :class="component.icon"></i>
          <span class="component-text">{{ component.name }}</span>
        </div>
      </div>
    </div>

    <!-- Sağ İçerik Alanı -->
    <div class="content-area">
      <div class="component-header">
        <h1>{{ getActiveComponentName }}</h1>
        <div class="component-info">
          {{ getActiveComponentDescription }}
        </div>
      </div>

      <div class="component-container">
        <!-- Header Component -->
        <div
          v-if="activeComponent === 'header'"
          class="component-wrapper header-component"
        >
          <Header />
        </div>

        <!-- Campaigns Component -->
        <div v-if="activeComponent === 'campaigns'" class="component-wrapper">
          <Campaigns
            :campaigns-data="campaignsData"
            :category-names="categoryNames"
            :show-content="false"
            @campaign-click="handleCampaignClick"
          />
        </div>

        <!-- CategorySlider Component -->
        <div
          v-if="activeComponent === 'categoryslider'"
          class="component-wrapper"
        >
          <CategorySlider
            :categories="categoryList"
            :card-width="115"
            :visible-cards="9"
            @category-selected="handleCategorySelect"
          />
        </div>

        <!-- ProductDetail Component -->
        <div
          v-if="activeComponent === 'productdetail'"
          class="component-wrapper"
        >
          <ProductDetail
            :product-data="productDetailData"
            :initial-favorite-count="27476"
            :initial-favorite-state="false"
            @favorite-added="handleFavoriteAdd"
            @product-added="handleProductAdd"
            @location-updated="handleLocationUpdate"
          />
        </div>

        <!-- SimilarProducts Component -->
        <div
          v-if="activeComponent === 'similarproducts'"
          class="component-wrapper"
        >
          <SimilarProducts
            :title="'İlginizi Çekebilecek Benzer Seçenekler'"
            :products="similarProductsList"
            :columns="7"
            @product-click="handleSimilarProductClick"
          />
        </div>

        <!-- Sepetim Component -->
        <div v-if="activeComponent === 'sepetim'" class="component-wrapper">
          <Sepetim
            :cart-items="cartItems"
            :show-quantity-controls="true"
            :available-coupons="['INDIRIM10', 'INDIRIM20']"
            @update-cart="handleCartUpdate"
            @remove-item="handleRemoveItem"
            @checkout="handleCheckout"
            @apply-coupon="handleApplyCoupon"
          />
        </div>

        <!-- LoginPage Component -->
        <div v-if="activeComponent === 'loginpage'" class="component-wrapper">
          <LoginPage />
        </div>

        <!-- RegisterPage Component -->
        <div
          v-if="activeComponent === 'registerpage'"
          class="component-wrapper"
        >
          <RegisterPage />
        </div>

        <!-- Footer Component -->
        <div v-if="activeComponent === 'footer'" class="component-wrapper">
          <Footer />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

import Header from "./components/Header.vue";
import Campaigns from "./components/Campaigns.vue";
import CategorySlider from "./components/CategorySlider.vue";
import ProductDetail from "./components/ProductDetail.vue";
import SimilarProducts from "./components/SimilarProducts.vue";
import Sepetim from "./components/Sepetim.vue";
import LoginPage from "./components/LoginPage.vue";
import RegisterPage from "./components/RegisterPage.vue";
import Footer from "./components/Footer.vue";

// Active component state
const activeComponent = ref("header");

// Component listesi
const components = ref([
  {
    id: "header",
    name: "Header",
    icon: "fas fa-header",
    description: "Üst navigasyon ve arama çubuğu",
  },
  {
    id: "campaigns",
    name: "Kampanyalar",
    icon: "fas fa-bullhorn",
    description: "Kampanya kartları ve indirimler",
  },
  {
    id: "categoryslider",
    name: "Kategori Slider",
    icon: "fas fa-sliders-h",
    description: "Kategori kaydırma ve gezinme",
  },
  {
    id: "productdetail",
    name: "Ürün Detayı",
    icon: "fas fa-cube",
    description: "Ürün detay sayfası ve sipariş işlemleri",
  },
  {
    id: "similarproducts",
    name: "Benzer Ürünler",
    icon: "fas fa-th-large",
    description: "İlgili ürün önerileri",
  },
  {
    id: "sepetim",
    name: "Sepetim",
    icon: "fas fa-shopping-cart",
    description: "Alışveriş sepeti ve özet",
  },
  {
    id: "loginpage",
    name: "Giriş",
    icon: "fas fa-sign-in-alt",
    description: "Kullanıcı giriş formu",
  },
  {
    id: "registerpage",
    name: "Kayıt",
    icon: "fas fa-user-plus",
    description: "Yeni kullanıcı kayıt formu",
  },
  {
    id: "footer",
    name: "Footer",
    icon: "fas fa-window-restore",
    description: "Alt bilgi ve linkler",
  },
]);

// Computed properties
const getActiveComponentName = computed(() => {
  const comp = components.value.find((c) => c.id === activeComponent.value);
  return comp ? comp.name : "Component";
});

const getActiveComponentDescription = computed(() => {
  const comp = components.value.find((c) => c.id === activeComponent.value);
  return comp ? comp.description : "Component açıklaması";
});

// Methods
const setActiveComponent = (componentId) => {
  activeComponent.value = componentId;
};

// Sample data for props
const campaignsData = ref({
  topRow: [
    {
      id: 1,
      title: "ÇİÇEK ARANJMANLARI",
      category: "flower-arrangements",
      imageUrl: "https://cdn04.ciceksepeti.com/sliders/5bc68c71-72ff-45c6-bdba-e2eda35001c0/Cicek-Aranjmanlari-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
    {
      id: 2,
      title: "DOĞUM GÜNÜ ÇİÇEKLERİ",
      category: "birthday-flowers",
      imageUrl:"https://cdn04.ciceksepeti.com/sliders/1693e991-32f5-4a82-a553-6d0a23459b38/Cok-Satanlar-Cicek-Bonnyfood-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
  ],
  bottomRow: [
    {
      id: 3,
      title: "SONBAHAR İNDİRİMİ",
      category: "autumn-sale",
      imageUrl: "https://cdn04.ciceksepeti.com/sliders/f7ec45ea-d47f-4e49-a8a4-1e3dd989aab8/Dogum-Gunu-Cicekleri-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
    {
      id: 4,
      title: "ÇOK SATANLAR",
      category: "bestsellers",
      imageUrl:"https://cdn04.ciceksepeti.com/sliders/cd040bab-945b-49ef-bd3c-68f64bc9d016/Kasim-Ayi-Cicegi-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
    {
      id: 5,
      title: "EKİM'İN MASUMİYETİ",
      category: "october-innocence",
      imageUrl:"https://cdn04.ciceksepeti.com/sliders/98c841b1-73cc-4cce-afd0-fd090c2b6598/Yeni-Is-Cicekleri-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
  ],
  newRow: [
    {
      id: 6,
      title: "YENİ ÜRÜNLER",
      category: "new-products",
      imageUrl:"https://cdn04.ciceksepeti.com/sliders/382a31df-d328-4121-9094-173ecdfe0169/Yeni-Urunler-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
    {
      id: 7,
      title: "GURME LEZZETLER",
      category: "gourmet-tastes",
      imageUrl: "https://cdn04.ciceksepeti.com/sliders/4adc98fa-a614-421a-959e-90ebd398b28d/Gurme-Lezzetler-tur.jpg",
      badge: "AYNI GÜN TESLİMAT",
    },
  ],
});

const categoryNames = ref({
  "flower-arrangements": "Çiçek Aranjmanları",
  "birthday-flowers": "Doğum Günü Çiçekleri",
  "autumn-sale": "Sonbahar İndirimi",
  "bestsellers": "Çok Satanlar",
  "october-innocence": "Ekim'in Masumiyeti",
  "new-products": "Yeni Ürünler",
  "gourmet-tastes": "Gurme Lezzetler",
});
//Slider
const categoryList = ref([
  {
    id: 1,
    name: "Çok Satanlar", imageUrl: "https://cdn04.ciceksepeti.com/sliders/d5b04c2e-d566-4375-beaa-e19e77daf62b/-ok-Satanlar-tur.png",
  },
  {
    id: 2,
    name: "Yenilebilir Çiçekler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/b27af7d4-25bc-443b-be01-005baf09e46a/Yenilebilir-i-ekler-tur.png",
  },
  {
    id: 3,
    name: "Kişiye Özel Ürünler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/264bb2d7-fa67-414b-a5dd-72eaeb33128d/Ki-iye-zel-r-nler-tur.png",
  },
  {
    id: 4,
    name: "Premium Çiçekler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/3f3c73c5-078d-440c-8d19-1610cd2c3b31/Premium-i-ekler-tur.png",
  },
  {
    id: 5,
    name: "Gurme Lezzetler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/6a04800e-a003-4452-aafd-f6dd4fe4d291/Gurme-Lezzetler-tur.png",
  },
  {
    id: 6,
    name: "Aynı Gün Hediye Seti", imageUrl:"https://cdn04.ciceksepeti.com/sliders/1843e114-b6c7-42f6-81a3-44ac45c79d14/Ayn-G-n-Hediye-Seti-tur.png",
  },
  {
    id: 7,
    name: "Doğum Günü", imageUrl:"https://cdn04.ciceksepeti.com/sliders/345316e0-e653-4256-a6f0-ca1e5287c998/Do-um-G-n--tur.png",
  },
  {
    id: 8,
    name: "Geçmiş Olsun", imageUrl:"https://cdn04.ciceksepeti.com/sliders/d6193894-db14-4c91-8007-6cd56a4a9396/Ge-mi-Olsun-tur.png",
  },
  {
    id: 9,
    name: "Özür Çiçekleri", imageUrl:"https://cdn04.ciceksepeti.com/sliders/5a133f1f-e594-4422-96f5-d176570eef69/-z-r-i-ekleri-tur.png",
  },
  {
    id: 10,
    name: "Yeni Bebek", imageUrl:"https://cdn04.ciceksepeti.com/sliders/cb19c4c3-93d5-4a5c-92f2-34b89591b1e6/Yeni-Bebek-tur.jpg",
  },
  {
    id: 11,
    name: "Vazoda Güller", imageUrl:"https://cdn04.ciceksepeti.com/sliders/cae7e993-f682-4caf-8e9e-38e7babb9052/Vazoda-G-ller-tur.png",
  },
  {
    id: 12,
    name: "Çelenkler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/9e24f718-7848-47f0-98fb-7dfef5a4eed6/-elenkler-tur.png",
  },
  {
    id: 13,
    name: "İçimden Geldi", imageUrl:"https://cdn04.ciceksepeti.com/sliders/ecb4ad04-491b-4271-b971-22f18593d164/-imden-Geldi-tur.png",
  },
  {
    id: 14,
    name: "Lilyum & Zambak", imageUrl:"https://cdn04.ciceksepeti.com/sliders/db21cb90-3d91-4b02-a354-bf70cdbf77ad/Lilyum-Zambak-tur.png",
  },
  {
    id: 15,
    name: "Ayçiçeği", imageUrl:"https://cdn04.ciceksepeti.com/sliders/81865f6a-0652-4117-a29f-584429bb307f/Ay-i-e-i-tur.png",
  },
  {
    id: 16,
    name: "Teraryumlar", imageUrl:"https://cdn04.ciceksepeti.com/sliders/9c6a09a1-acfb-4073-865d-e6786167da02/Teraryumlar-tur.png",
  },
  {
    id: 17,
    name: "Mini Çiçekler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/e38b7d18-1aff-40e8-9ee2-a2a3676613fb/Mini-i-ekler-tur.png",
  },
  {
    id: 18,
    name: "Yeni Ürünler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/a1ec778d-d6db-495d-b2d4-c1910d42531d/Yeni-r-nler-tur.png",
  },
  {
    id: 19,
    name: "Yeni Ürünler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/4cae2b96-373a-4765-b812-4a25764a83c6/Yeni-r-nler-tur.png",
  },
  {
    id: 20,
    name: "Kağıt Helvalı Gurme Lezzetler", imageUrl:"https://cdn04.ciceksepeti.com/sliders/410292ab-752a-4007-a570-9d7b6fa7c250/Ka-t-Helval-Gurme-Lezzetler-tur.jpg",
  },
  {
    id: 21,
    name: "Yıl Dönümü Çiçekleri", imageUrl:"https://cdn04.ciceksepeti.com/sliders/7d24a340-8359-49ae-9de0-9e23951b7bf5/Y-l-D-n-m-i-ekleri-tur.png",
  },
  {
    id: 22,
    name: "Çiçekli Hediye Setleri", imageUrl:"https://cdn04.ciceksepeti.com/sliders/b84d5c8c-7835-48d1-9612-6b80c31bfc6d/-i-ekli-Hediye-Setleri-tur.png",
  },
]);

const productDetailData = ref({
  urunBilgisi: {
    adi: "Pembe Beton Saksıda Pembe Lilyum",
    fiyat: "859,99 TL",
    teslimat: "Ücretsiz Teslimat",
    bilgiNotu:
      "Yukarıda verilen teslimat süreleri tahmini olup mevzuattaki yasal sürelerin aşılmaması koşuluyla sapmalar yaşanabilmektedir.",
    degerlendirme: {
      yildiz: 5,
      sayi: 1270,
    },
  },
  urunResimleri: [
    "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd4608e05ff9a8-a491bc06.jpg",
    "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd45fceb1f3817-d211b60e.jpg",
    "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd4143792b02f7-6e9bc994.jpg",
    "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd41438ca331cb-b6c9ece6.jpg",
    "https://cdn03.ciceksepeti.com/cicek/at5716-1/L/at5716-1-8dd41439aeb078a-3016b673.jpg",
  ],
  teslimatAyarlari: {
    placeholder: "Göndereceğiniz mahalleyi, Okul, Hastane vb. seçin",
    hizliTeslimat: "Yarın / Ücretsiz Teslimat",
  },
  odemeSecenekleri: {
    taksit: "6 Aya Varan Taksit",
    guvenli: "Güvenli Ödeme",
  },
  siparisAyarlari: {
    buton: "Sipariş Ver",
    yukleniyor: "İşleniyor...",
  },
  ozellikler: {
    gorselOnay: {
      baslik: "Görsel Onayı!",
      aciklama:
        "Siparişin yola çıkmadan gör! Hazırlanan siparişinizin fotoğrafını önce siz görür ve onaylarsınız.",
    },
  },
  modalAyarlari: {
    baslik: "Teslimat Adresini Seçin",
    placeholder: "Mahalle, okul, hastane vb. girin",
    iptal: "İptal",
    onayla: "Onayla",
  },
});

const similarProductsList = ref([
  {
    id: 1,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Pembe Gazete Kağıdı Bukette Beyaz Papatyalar",
    price: "469.99 TL",
    installment: "199 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/at5771-1/L/at5771-1-8dd62f3604fdf95-bcfc4c10.jpg",
  },
  {
    id: 2,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Sarı Buket Kağıtlı Saksıda Çiftli Mor Orkide",
    price: "1299.00 TL",
    installment: "124.99 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/at5918-1/L/sari-buket-kagitli-saksida-ciftli-mor-orkide-at5918-d559dde4-e7c3-418f-99f6-928d3807a47b.jpg",
  },
  {
    id: 3,
    category: "Perşembe Ücretsiz Teslimat",
    name: "2 Dal Beyaz Orkide Çiçeği",
    price: "1199.00 TL",
    installment: "240 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/at773-1/L/2-dal-beyaz-orkide-cicegi-at773-24dab645-da4c-43fd-bbf6-737b5d15013d.jpg",
  },
  {
    id: 4,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Gazete Buket Kağıtlı Saksıda Beyaz Çiftli Orkide",
    price: "1249.00 TL",
    installment: "229.00 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/vbt1302-1/L/gazete-buket-kagitli-saksida-beyaz-ciftli-orkide-vbt1302-d46dc497-e56d-412b-9eb8-2f01cf3500d5.jpg",
  },
  {
    id: 5,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Sarı Bukette Beyaz Papatyalar",
    price: "539.99 TL",
    installment: "139.99 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/at5865-1/L/sari-bukette-beyaz-papatyalar-at5865-8be6236e-eddc-44c9-9447-0b8fe0b6c9f5.jpg",
  },
  {
    id: 6,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Saksıda Beyaz Spatifilyum",
    price: "619.99 TL",
    installment: "180 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/bt119-1/L/bt119-1-8dd12ef81d949e6-84af1dc7.jpg",
  },
  {
    id: 7,
    category: "Perşembe Ücretsiz Teslimat",
    name: "Beyaz Çizgili Polimer Vazoda 5 Lila Gül ve Okaliptus",
    price: "649.99 TL",
    installment: "199.99 TL'den Başlayan Taksitlerle",
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/vbt1416-1/L/beyaz-cizgili-polimer-vazoda-5-lila-gul-ve-okaliptus-vbt1416-6162a981-0273-4b1b-a8bd-91d70af9f91f.jpg",
  },
]);
//sepetim
const cartItems = ref([
  {
    id: 1,
    title: "Çizgili Cam Vazoda 5 Pembe Gül ve Gardak Güller",
    price: 1149.0,
    quantity: 1,
    imageUrl:"https://cdn03.ciceksepeti.com/cicek/vbt1477-1/L/cizgili-cam-vazoda-5-pembe-gul-ve-cardak-guller-vbt1477-a27a6409-df52-4d96-a90c-cabd0bf5a189.jpg",
    deliveryDate: "30 Ekim, Perşembe, 09:00 - 12:00",
    deliveryType: "Ücretsiz Teslimat",
  },
]);

const handleApplyCoupon = ({ code, subtotal }) => {
  let discountAmount = 0;

  if (code === "INDIRIM10") {
    discountAmount = subtotal * 0.1;
  } else if (code === "INDIRIM20") {
    discountAmount = subtotal * 0.2;
  }
};
const handleCampaignClick = (category) => {
  console.log("Kampanya tıklandı:", category);
};

const handleCategorySelect = (category) => {
  console.log("Kategori seçildi:", category);
};

const handleFavoriteAdd = () => {
  console.log("Favorilere eklendi");
};

const handleProductAdd = (product) => {
  console.log("Ürün sepete eklendi:", product);
};

const handleLocationUpdate = (address) => {
  console.log("Adres güncellendi:", address);
};

const handleSimilarProductClick = (product) => {
  console.log("Benzer ürün tıklandı:", product);
};

const handleCartUpdate = ({ itemId, quantity }) => {
  console.log("Sepet güncellendi:", itemId, quantity);
};

const handleRemoveItem = (itemId) => {
  console.log("Ürün sepetten çıkarıldı:", itemId);
};

const handleCheckout = (checkoutData) => {
  console.log("Ödeme işlemi:", checkoutData);
};

// Initialize
onMounted(() => {
  console.log("App mounted - Tüm componentler hazır");
});
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.app-container {
  display: flex;
  min-height: 100vh;
  background-color: #f8f9fa;
}

.sidebar {
  width: 220px;
  background: white;
  border-right: 1px solid #e9ecef;
  padding: 15px;
  box-shadow: 2px 0 10px rgba(0, 0, 0, 0.1);
  overflow-y: auto;
  position: fixed;
  height: 100vh;
  left: 0;
  top: 0;
  z-index: 1000;
}

.sidebar-title {
  font-size: 16px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 15px;
  padding-bottom: 12px;
  border-bottom: 2px solid #e9ecef;
}

.component-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.component-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  color: #495057;
  font-weight: 500;
  font-size: 14px;
}

.component-item:hover {
  background: #f8f9fa;
  color: #007bff;
  transform: translateX(3px);
}

.component-item.active {
  background: #007bff;
  color: white;
  box-shadow: 0 2px 8px rgba(0, 123, 255, 0.3);
}

.component-item i {
  width: 16px;
  text-align: center;
  font-size: 12px;
}

.component-text {
  font-size: 13px;
  font-weight: 500;
}
/*sağ içerik alanı*/
.content-area {
  flex: 1;
  margin-left: 220px; 
  padding: 0;
  min-height: 100vh;
  width: calc(100% - 220px);
}

.component-header {
  background: white;
  padding: 20px 30px;
  border-bottom: 1px solid #e9ecef;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
}

.component-header h1 {
  font-size: 24px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 6px;
}

.component-info {
  color: #6c757d;
  font-size: 13px;
  font-weight: 400;
}

.component-container {
  padding: 25px 30px;
  background: #f8f9fa;
  min-height: calc(100vh - 110px);
  width: 100%;
}

.component-wrapper {
  background: white;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  overflow: visible;
  width: 100%;
  max-width: none;
  position: relative;
}

.component-wrapper:has(> .header-component) {
  overflow: visible;
}

@media (max-width: 1024px) {
  .sidebar {
    width: 200px;
  }

  .content-area {
    margin-left: 200px;
    width: calc(100% - 200px);
  }
}

@media (max-width: 768px) {
  .app-container {
    flex-direction: column;
  }

  .sidebar {
    position: relative;
    width: 100%;
    height: auto;
    border-right: none;
    border-bottom: 1px solid #e9ecef;
    padding: 12px 15px;
  }

  .content-area {
    margin-left: 0;
    width: 100%;
  }

  .component-list {
    flex-direction: row;
    overflow-x: auto;
    gap: 8px;
    padding-bottom: 5px;
  }

  .component-item {
    white-space: nowrap;
    min-width: fit-content;
    padding: 8px 12px;
    font-size: 13px;
  }

  .component-header {
    padding: 15px 20px;
  }

  .component-header h1 {
    font-size: 20px;
  }

  .component-container {
    padding: 15px 20px;
  }
}
@media (max-width: 480px) {
  .sidebar {
    padding: 10px 12px;
  }
  .sidebar-title {
    font-size: 14px;
    margin-bottom: 12px;
  }
  .component-header {
    padding: 12px 15px;
  }
  .component-header h1 {
    font-size: 18px;
  }
  .component-info {
    font-size: 12px;
  }
  .component-container {
    padding: 12px 15px;
  }
  .component-item {
    padding: 6px 10px;
    font-size: 12px;
    gap: 6px;
  }
  .component-item i {
    font-size: 11px;
    width: 14px;
  }
  .component-text {
    font-size: 12px;
  }
}
.sidebar::-webkit-scrollbar {
  width: 4px;
}
.sidebar::-webkit-scrollbar-track {
  background: #f1f1f1;
}
.sidebar::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 2px;
}
.sidebar::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
.component-wrapper > * {
  max-width: none !important;
  width: 100% !important;
}
</style>
