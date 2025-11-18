<template>
  <div class="footer-container">
    <!-- Hakkımızda Bölümü -->
    <div class="about-section">
      <div class="about-content">
        <h2 class="about-title">{{ hakkimizda.baslik }}</h2>
        <div class="about-text">
          <p v-for="(paragraf, index) in hakkimizda.icerik" :key="index">{{ paragraf }}</p>
        </div>
      </div>
    </div>

    <!-- Üst Banner -->
    <div class="footer-top-banner">
      <div class="personal-data-notice">
        <p class="notice-text" v-html="veriGuvenligi.metin"></p>
      </div>
    </div>
    
    <!-- Ana Footer İçeriği -->
    <div class="footer-content">
      <div 
        v-for="(section, key) in footerSections" 
        :key="key"
        class="footer-section"
      >
        <h3>{{ section.title }}</h3>
        <ul class="footer-links">
          <li v-for="(link, index) in section.links" :key="index">
            <a href="#">{{ link }}</a>
          </li>
        </ul>
      </div>
    </div>
    
    <!-- Alt Bilgi -->
    <div class="footer-bottom">
      <p class="copyright">{{ telifHakki }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Footer',
  props: {
    hakkimizda: {
      type: Object,
      default: () => ({
        baslik: "Türkiye'nin En Büyük Çiçekçisi ve Hediye Platformu",
        icerik: [
          "ÇiçekSepeti her şehirde sahip olduğu Türkiye'nin en geniş çiçekçi ağı ve binlerce çeşit hediye seçeneği ile özel anlarınızı taçlandırıyor. Sürekli yenilikçi yaklaşımımız, hızlı teslimat seçeneklerimiz ve güvenilir hizmet anlayışımızla, her türlü özel gün için en estetik ve anlamlı seçimleri bir araya getiriyoruz.",
          "ÇiçekSepeti ile her anı unutulmaz kılın. Lider platformumuz üzerinden İstanbul ya da Ankara gibi büyük şehirlerin çiçekçi ağından ötesine ulaşın. Tüm Türkiye'deki sevdiklerinize her gün aynı gün teslim edilen premium taze çiçek ve gurme lezzet çeşitleri ile mutlu edin. Size en yakın çiçekçi olmanın yanı sıra, el yapım ürünlerden elektroniğe kadar birçok kategoride kolayca alışveriş yapabileceğiniz, kullanıcı dostu bir pazaryeri sunuyoruz.",
          "İstanbul'un çiçekçisi olarak kısa sürede tüm ülke genelinde tek lider çiçekçi adresi olan ÇiçekSepeti ile Türkiye'de ve İstanbul'da hızlı çiçek gönderimi deneyimine davranıştır. Yıllara dayalı tecrübemiz, güçlü dağıtım ağımız ve güvenilir çiçekçi iş birliklerimizle, İstanbul'un ve Türkiye'nin en uzak köşelerine bile dakikalar içinde ulaşan sorunsuz bir hizmet sunuyoruz.",
          "Sevdiklerinizi her yerde ve her zaman mutlu etmeniz için ÇiçekSepeti yanınızda. Siz de hızlı çiçek ve hediye teslimat avantajıyla son dakika alışverişlerinizi pratik bir şekilde tamamlayabilirsiniz."
        ]
      })
    },
    veriGuvenligi: {
      type: Object,
      default: () => ({
        metin: `Ciceksepeti.com olarak kişisel verilerinizin gizliliğini önemsiyoruz. 6698 sayılı Kişisel Verilerin Korunması Kanunu kapsamında oluşturduğumuz<br>
          aydınlatma metnine <a href="#">buradan</a> ulaşabilirsiniz.`
      })
    },
    footerSections: {
      type: Object,
      default: () => ({
        favoriler: {
          title: "Favori bilgiler",
          links: [
            "Çiçek bakımı",
            "Çiçek ertipimde hottar",
            "Çiçek aralımları",
            "Özel güvenliği",
            "Konumlarını göre çiçeksiz",
            "Yenilebilir cicel soklama koşulları",
            "Sıra haftası",
            "Ürün kullanıcı kriterleri",
            "Hedmet moduları",
            "Bilginin geneticilere storederi",
            "Elektrik güvenli olayı"
          ]
        },
        kurumsal: {
          title: "Kurumsal",
          links: [
            "Hakkımızda",
            "Çiçekleşme möteni politikası",
            "Ürün güvenliği",
            "Kurumsal müşterilerimizi",
            "Rektanslarımız",
            "Kampanyalar",
            "Dünya pazarlama hesebeli",
            "Rüyü birliğinin kurumsal",
            "Çiçekleşme uygulama satışmanızı",
            "İş ankara ve etik kuralları",
            "Kişisel verilerin korunması ve güzlük politikası",
            "Çiçek politikası",
            "Mali güvenliği makinesi",
            "Yakıt et politikası"
          ]
        },
        iletisim: {
          title: "İletişim",
          links: [
            "Bize ulaşım",
            "Birce standardı sorular",
            "Çiçekleştiriyoruz satış yaşı",
            "Kadır hak",
            "Çiçekleşme i paravram kolaydıkları",
            "Hesap bilgeleri"
          ]
        },
        ozelGunler: {
          title: "Özel günler",
          links: [
            "Sinoplâm günü hediyeleri",
            "Kololları günü hediyeleri",
            "Ancaklar günü hediyeleri",
            "Blusları günü hediyeleri",
            "Öğretmenler günü hediyeleri",
            "Yüksek hediyeleri",
            "Bluslı pratay",
            "Türk durum hediyeleri",
            "Ancaklar günü hediyeleri",
            "Hemeysefer günü hediyeleri",
            "Eurasikalı günü hediyeleri",
            "Diş hekimleri günü hediyeleri"
          ]
        }
      })
    },
    telifHakki: {
      type: String,
      default: "© 2025 ÇiçekSepeti.com - Tüm hakları saklıdır."
    }
  },
  setup(props) {
    return {
      // Props'ları direkt kullanabiliriz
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

.footer-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  background-color: white;
  border-radius: 0;
  box-shadow: none;
}

/* Hakkımızda Bölümü */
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

/* Responsive Tasarım */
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