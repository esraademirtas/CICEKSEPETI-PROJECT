<template>
  <div class="footer-container">
    <!-- Hakkımızda Kısmı -->
    <div class="about-section">
      <div class="about-content">
        <h2 class="about-title">
          Türkiye'nin En Büyük Çiçekçisi ve Hediye Platformu
        </h2>
        <div class="about-text">
          <p>
            ÇiçekSepeti her şehirde sahip olduğu Türkiye'nin en geniş çiçekçi
            ağı ve binlerce çeşit hediye seçeneği ile özel anlarınızı
            taçlandırıyor. Sürekli yenilikçi yaklaşımımız, hızlı teslimat
            seçeneklerimiz ve güvenilir hizmet anlayışımızla, her türlü özel gün
            için en estetik ve anlamlı seçimleri bir araya getiriyoruz.
          </p>
          <p>
            ÇiçekSepeti ile her anı unutulmaz kılın. Lider platformumuz
            üzerinden İstanbul ya da Ankara gibi büyük şehirlerin çiçekçi
            ağından ötesine ulaşın. Tüm Türkiye'deki sevdiklerinize her gün aynı
            gün teslim edilen premium taze çiçek ve gurme lezzet çeşitleri ile
            mutlu edin. Size en yakın çiçekçi olmanın yanı sıra, el yapım
            ürünlerden elektroniğe kadar birçok kategoride kolayca alışveriş
            yapabileceğiniz, kullanıcı dostu bir pazaryeri sunuyoruz.
          </p>
          <p>
            İstanbul'un çiçekçisi olarak kısa sürede tüm ülke genelinde tek
            lider çiçekçi adresi olan ÇiçekSepeti ile Türkiye'de ve İstanbul'da
            hızlı çiçek gönderimi deneyimine davranıştır. Yıllara dayalı
            tecrübemiz, güçlü dağıtım ağımız ve güvenilir çiçekçi iş
            birliklerimizle, İstanbul'un ve Türkiye'nin en uzak köşelerine bile
            dakikalar içinde ulaşan sorunsuz bir hizmet sunuyoruz.
          </p>
          <p>
            Sevdiklerinizi her yerde ve her zaman mutlu etmeniz için ÇiçekSepeti
            yanınızda. Siz de hızlı çiçek ve hediye teslimat avantajıyla son
            dakika alışverişlerinizi pratik bir şekilde tamamlayabilirsiniz.
          </p>
        </div>
      </div>
    </div>

    <div class="footer-top-banner">
      <div class="personal-data-notice">
        <p class="notice-text">
          Ciceksepeti.com olarak kişisel verilerinizin gizliliğini önemsiyoruz.
          6698 sayılı Kişisel Verilerin Korunması Kanunu kapsamında
          oluşturduğumuz<br />
          aydınlatma metnine <a href="#">buradan</a> ulaşabilirsiniz.
        </p>
      </div>
    </div>

    <!-- Ana Footer İçeriği -->
    <div class="footer-content">
      <div class="footer-section">
        <h3>{{ footerData.favoriler.title }}</h3>
        <ul class="footer-links">
          <li v-for="(link, index) in footerData.favoriler.links" :key="index">
            <a href="#">{{ link }}</a>
          </li>
        </ul>
      </div>

      <div class="footer-section">
        <h3>{{ footerData.kurumsal.title }}</h3>
        <ul class="footer-links">
          <li v-for="(link, index) in footerData.kurumsal.links" :key="index">
            <a href="#">{{ link }}</a>
          </li>
        </ul>
      </div>

      <div class="footer-section">
        <h3>{{ footerData.iletisim.title }}</h3>
        <ul class="footer-links">
          <li v-for="(link, index) in footerData.iletisim.links" :key="index">
            <a href="#">{{ link }}</a>
          </li>
        </ul>
      </div>

      <div class="footer-section">
        <h3>{{ footerData.ozelGunler.title }}</h3>
        <ul class="footer-links">
          <li v-for="(link, index) in footerData.ozelGunler.links" :key="index">
            <a href="#">{{ link }}</a>
          </li>
        </ul>
      </div>
    </div>

    <div class="footer-bottom">
      <p class="copyright">© 2025 ÇiçekSepeti.com - Tüm hakları saklıdır.</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const footerData = ref({
  favoriler: {
    title: "Faydalı Bilgiler",
    links: [
      "Çiçek Bakımı",
      "Çiçek Eşliğinde Notlar",
      "Çiçek Anlamları",
      "Özel Günler",
      "Mesimlere Göre Çiçekler",
      "Yenilebilir Çiçek Saklama Koşulları",
      "Site Haritası",
      "Ürün Sıralama Kriterleri",
      "Teslimat İpuçları",
      "Şipariş Güncelleme Süreçleri",
      "Sipariş Görsel Onay",
    ],
  },
  kurumsal: {
    title: "Kurumsal",
    links: [
      "Hakkımızda",
      "Çiçeksepeti Müşteri Politikası",
      "Ürün Güvenliği",
      "Kurumsal Müşterilerimiz",
      "Reklamlarımız",
      "Kampanyalar",
      "Duyarlı Pazarlama Hareketi",
      "Bilgi Toplumu Hizmetleri",
      "Çiçeksepeti Üyelik Sözleşmesi",
      "İş Ahlakı ve Etik Kuralları",
      "Kişisel Verilerin Korunması ve Gizlilik Politikası",
      "Çerez Politikası",
      "Bilgi Güvenliği Politikası",
      "Yeşil IT Politikası",
    ],
  },
  iletisim: {
    title: "İletişim",
    links: [
      "Bize Ulaşın",
      "Sıkça Sorulan Sorular",
      "Çiçeksepeti'nde Satış Yap",
      "Kolay İade",
      "Çiçeksepeti Pazaryeri Kolaylıkları",
      "Hesap Bilgileri",
    ],
  },
  ozelGunler: {
    title: "Özel Günler",
    links: [
      "Sevgililer Günü Hediyeleri",
      "Kadınlar Günü Hediyeleri",
      "Anneler Günü Hediyeleri",
      "Babalar Günü Hediyeleri",
      "Öğretmenler Günü Hediyeleri",
      "Yılbaşı Hediyeleri",
      "Black Friday",
      "Tıp Bayramı Hediyeleri",
      "Avukatlar Günü Hediyeleri",
      "Hemşireler Günü Hediyeleri",
      "Eczacılık Günü Hediyeleri",
      "Diş Hekimleri Günü Hediyeleri",
    ],
  },
});
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

.footer-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  background-color: white;
  border-radius: 0;
  box-shadow: none;
}

.about-section {
  padding: 40px 20px 40px 50px;
  border-bottom: 1px solid #e0e0e0;
}

.about-content {
  max-width: 100%;
}

.about-title {
  color: #333;
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 20px;
  text-align: left; 
}

.about-text {
  color: #666;
  font-size: 14px;
  line-height: 1.6;
  text-align: justify;
}

.about-text p {
  margin-bottom: 15px;
}

.about-text p:last-child {
  margin-bottom: 0;
}

/* Üst Banner */
.footer-top-banner {
  background: white;
  padding: 20px 20px 20px 50px;
  border-bottom: 1px solid #e0e0e0;
}

.personal-data-notice {
  text-align: center;
}

.notice-text {
  color: #333;
  font-size: 14px;
  line-height: 1.5;
  margin-bottom: 0;
}

.notice-text a {
  color: #333;
  text-decoration: underline;
  font-weight: normal;
}

.notice-text a:hover {
  color: #333;
  text-decoration: underline;
}

/* Ana Footer İçeriği */
.footer-content {
  padding: 40px 20px 30px 50px;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 40px;
}

.footer-section h3 {
  color: #1976d2;
  margin-bottom: 20px;
  font-size: 16px;
  font-weight: bold;
  text-transform: none;
  text-align: center;
}

.footer-links {
  list-style: none;
  text-align: center;
}

.footer-links li {
  margin-bottom: 12px;
}

.footer-links a {
  text-decoration: none;
  color: #666;
  font-size: 14px;
  line-height: 1.4;
  display: block;
  transition: none;
}

.footer-links a:hover {
  color: #666;
  text-decoration: none;
}

.footer-bottom {
  padding: 20px 20px 20px 50px;
  border-top: 1px solid #e0e0e0;
  background: #f9f9f9;
  text-align: center;
}

.copyright {
  font-size: 12px;
  color: #999;
  margin: 0;
}

@media (max-width: 992px) {
  .about-section {
    padding: 30px 20px 30px 20px;
  }

  .footer-content {
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
    padding: 30px 20px 20px 20px;
  }

  .footer-top-banner,
  .footer-bottom {
    padding: 15px 20px;
  }
}

@media (max-width: 576px) {
  .about-section {
    padding: 25px 15px 25px 15px;
  }

  .about-title {
    font-size: 20px;
    text-align: left;
  }

  .about-text {
    font-size: 13px;
    text-align: left;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 25px;
    padding: 25px 15px 15px 15px;
  }

  .footer-top-banner {
    padding: 15px 15px;
  }

  .footer-bottom {
    padding: 15px 15px;
  }

  .personal-data-notice,
  .footer-section h3,
  .footer-links,
  .footer-bottom {
    text-align: center;
  }
}
</style>
