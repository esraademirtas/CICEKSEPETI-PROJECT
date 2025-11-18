<template>
  <div class="container">
    <div class="similar-products">
      <h2 class="section-title">{{ baslik }}</h2>
      <div class="products-grid">
        <div 
          v-for="(product, index) in benzerUrunler" 
          :key="index"
          class="product-card"
          @click="handleProductClick(product)"
        >
          <img :src="product.imageUrl" :alt="product.name" class="product-image">
          <div class="product-category">{{ product.category }}</div>
          <div class="product-name">{{ product.name }}</div>
          <div class="product-price">
            <span class="current-price">{{ product.price }}</span>
            <div class="installment">{{ product.installment }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'SimilarProducts',
  props: {
    benzerUrunler: {
      type: Array,
      default: () => [
        {
          category: "Perşembe Ücretsiz Teslimat",
          name: "Pembe Gazete Kağıdı Bukette Beyaz Papatyalar",
          price: "469.99 TL",
          installment: "199 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/at5771-1/L/at5771-1-8dd62f3604fdf95-bcfc4c10.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat", 
          name: "Sarı Buket Kağıtlı Saksıda Çiftli Mor Orkide",
          price: "1299.00 TL",
          installment: "124.99 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/at5918-1/L/sari-buket-kagitli-saksida-ciftli-mor-orkide-at5918-d559dde4-e7c3-418f-99f6-928d3807a47b.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat",
          name: "2 Dal Beyaz Orkide Çiçeği", 
          price: "1199.00 TL",
          installment: "240 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/at773-1/L/2-dal-beyaz-orkide-cicegi-at773-24dab645-da4c-43fd-bbf6-737b5d15013d.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat",
          name: "Gazete Buket Kağıtlı Saksıda Beyaz Çiftli Orkide",
          price: "1249.00 TL", 
          installment: "229.00 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/vbt1302-1/L/gazete-buket-kagitli-saksida-beyaz-ciftli-orkide-vbt1302-d46dc497-e56d-412b-9eb8-2f01cf3500d5.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat", 
          name: "Sarı Bukette Beyaz Papatyalar",
          price: "539.99 TL",
          installment: "139.99 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/at5865-1/L/sari-bukette-beyaz-papatyalar-at5865-8be6236e-eddc-44c9-9447-0b8fe0b6c9f5.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat",
          name: "Saksıda Beyaz Spatifilyum",
          price: "619.99 TL",
          installment: "180 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/bt119-1/L/bt119-1-8dd12ef81d949e6-84af1dc7.jpg"
        },
        {
          category: "Perşembe Ücretsiz Teslimat",
          name: "Beyaz Çizgili Polimer Vazoda 5 Lila Gül ve Okaliptus",
          price: "649.99 TL",
          installment: "199.99 TL'den Başlayan Taksitlerle",
          imageUrl: "https://cdn03.ciceksepeti.com/cicek/vbt1416-1/L/beyaz-cizgili-polimer-vazoda-5-lila-gul-ve-okaliptus-vbt1416-6162a981-0273-4b1b-a8bd-91d70af9f91f.jpg"
        }
      ]
    },
    baslik: {
      type: String,
      default: "İlginizi Çekebilecek Benzer Seçenekler"
    },
    anaUrun: {
      type: Object,
      default: () => ({})
    }
  },
  setup(props, { emit }) {
    const handleProductClick = (product) => {
      emit('product-selected', product);
    }

    return {
      handleProductClick
    }
  }
}
</script>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f8f9fa;
    color: #333;
    line-height: 1.6;
}

.container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 20px;
}

.similar-products {
    background: white;
    border-radius: 12px;
    padding: 25px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    margin-top: 30px;
}

.section-title {
    font-size: 24px;
    font-weight: 600;
    color: #2c3e50;
    margin-bottom: 25px;
    padding-bottom: 15px;
    border-bottom: 2px solid #e9ecef;
    text-align: center;
}

.products-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 15px;
}

.product-card {
    background: #fff;
    border: 1px solid #e9ecef;
    border-radius: 10px;
    padding: 12px;
    transition: all 0.3s ease;
    cursor: pointer;
    position: relative;
    text-align: left;
    min-height: 280px;
    display: flex;
    flex-direction: column;
}

.product-card:hover {
    border-color: #6c757d;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.product-image {
    width: 100%;
    height: 120px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 8px;
    flex-shrink: 0;
}

.product-category {
    color: #27ae60;
    font-size: 10px;
    font-weight: 400;
    margin-bottom: 4px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    flex-shrink: 0;
}

.product-name {
    font-size: 12px;
    font-weight: 600;
    color: #2c3e50;
    margin-bottom: 0;
    line-height: 1.3;
    flex: 1;
    overflow: hidden;
    display: -webkit-box;
    -webkit-box-orient: vertical;
}

.product-price {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 2px;
    margin-top: 4px;
    flex-shrink: 0;
}

.current-price {
    font-size: 14px;
    font-weight: 400;
    color: #000000;
}

.installment {
    color: #27ae60;
    font-size: 10px;
    font-weight: 400;
    text-align: left;
    line-height: 1.2;
}

/* Responsive */
@media (max-width: 1400px) {
    .products-grid {
        grid-template-columns: repeat(6, 1fr);
    }
}

@media (max-width: 1200px) {
    .products-grid {
        grid-template-columns: repeat(5, 1fr);
    }
}

@media (max-width: 1024px) {
    .products-grid {
        grid-template-columns: repeat(4, 1fr);
    }
}

@media (max-width: 768px) {
    .products-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 12px;
    }
    
    .product-card {
        padding: 10px;
        min-height: 260px;
    }
    
    .section-title {
        font-size: 20px;
    }
    
    .product-image {
        height: 100px;
        margin-bottom: 6px;
    }
    
    .product-name {
        font-size: 11px;
    }
    
    .product-category {
        margin-bottom: 3px;
    }
}

@media (max-width: 600px) {
    .products-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .container {
        padding: 10px;
    }
    
    .similar-products {
        padding: 15px;
    }
    
    .products-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }
    
    .product-card {
        min-height: 250px;
        padding: 8px;
    }
    
    .product-image {
        height: 90px;
        margin-bottom: 5px;
    }
    
    .product-name {
        font-size: 10px;
    }
    
    .current-price {
        font-size: 12px;
    }
    
    .installment {
        font-size: 9px;
    }
}

@media (max-width: 360px) {
    .products-grid {
        grid-template-columns: 1fr;
    }
}
</style>