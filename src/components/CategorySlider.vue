<template>
  <div class="category-slider-container">
    <button class="slider-btn prev-btn" @click="slide('prev')" :disabled="currentPosition >= 0">
      ‹
    </button>
    
    <div class="category-slider">
      <div class="slider-track" :style="{ transform: 'translateX(' + currentPosition + 'px)' }">
        <div 
          v-for="category in kategoriler" 
          :key="category.id" 
          class="category-item" 
          @click="selectCategory(category)"
        >
          <div class="category-card">
            <div 
              class="category-image" 
              :style="{ backgroundImage: 'url(' + category.imageUrl + ')' }"
            ></div>
          </div>
          <div class="category-name">{{ category.name }}</div>
        </div>
      </div>
    </div>
    
    <button class="slider-btn next-btn" @click="slide('next')" :disabled="currentPosition <= maxPosition">
      ›
    </button>
  </div>
</template>

<script>
import { ref, computed } from 'vue';

export default {
  name: 'CategorySlider',
  props: {
    kategoriler: {
      type: Array,
      default: () => [
        { 
          id: 1, 
          name: "Çok Satanlar", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/d5b04c2e-d566-4375-beaa-e19e77daf62b/-ok-Satanlar-tur.png" 
        },
        { 
          id: 2, 
          name: "Yenilebilir Çiçekler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/b27af7d4-25bc-443b-be01-005baf09e46a/Yenilebilir-i-ekler-tur.png" 
        },
        { 
          id: 3, 
          name: "Kişiye Özel Ürünler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/264bb2d7-fa67-414b-a5dd-72eaeb33128d/Ki-iye-zel-r-nler-tur.png" 
        },
        { 
          id: 4, 
          name: "Premium Çiçekler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/3f3c73c5-078d-440c-8d19-1610cd2c3b31/Premium-i-ekler-tur.png" 
        },
        { 
          id: 5, 
          name: "Gurme Lezzetler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/6a04800e-a003-4452-aafd-f6dd4fe4d291/Gurme-Lezzetler-tur.png" 
        },
        { 
          id: 6, 
          name: "Aynı Gün Hediye Seti", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/1843e114-b6c7-42f6-81a3-44ac45c79d14/Ayn-G-n-Hediye-Seti-tur.png" 
        },
        { 
          id: 7, 
          name: "Doğum Günü", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/345316e0-e653-4256-a6f0-ca1e5287c998/Do-um-G-n--tur.png" 
        },
        { 
          id: 8, 
          name: "Geçmiş Olsun", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/d6193894-db14-4c91-8007-6cd56a4a9396/Ge-mi-Olsun-tur.png" 
        },
        { 
          id: 9, 
          name: "Özür Çiçekleri", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/5a133f1f-e594-4422-96f5-d176570eef69/-z-r-i-ekleri-tur.png" 
        },
        { 
          id: 10, 
          name: "Yeni Bebek", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/cb19c4c3-93d5-4a5c-92f2-34b89591b1e6/Yeni-Bebek-tur.jpg" 
        },
        { 
          id: 11, 
          name: "Vazoda Güller", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/cae7e993-f682-4caf-8e9e-38e7babb9052/Vazoda-G-ller-tur.png" 
        },
        { 
          id: 12, 
          name: "Çelenkler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/9e24f718-7848-47f0-98fb-7dfef5a4eed6/-elenkler-tur.png" 
        },
        { 
          id: 13, 
          name: "İçimden Geldi", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/ecb4ad04-491b-4271-b971-22f18593d164/-imden-Geldi-tur.png" 
        },
        { 
          id: 14, 
          name: "Lilyum & Zambak", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/db21cb90-3d91-4b02-a354-bf70cdbf77ad/Lilyum-Zambak-tur.png" 
        },
        { 
          id: 15, 
          name: "Ayçiçeği", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/81865f6a-0652-4117-a29f-584429bb307f/Ay-i-e-i-tur.png" 
        },
        { 
          id: 16, 
          name: "Teraryumlar", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/9c6a09a1-acfb-4073-865d-e6786167da02/Teraryumlar-tur.png" 
        },
        { 
          id: 17, 
          name: "Mini Çiçekler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/e38b7d18-1aff-40e8-9ee2-a2a3676613fb/Mini-i-ekler-tur.png" 
        },
        { 
          id: 18, 
          name: "Yeni Ürünler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/a1ec778d-d6db-495d-b2d4-c1910d42531d/Yeni-r-nler-tur.png" 
        },
        { 
          id: 19, 
          name: "Yeni Ürünler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/4cae2b96-373a-4765-b812-4a25764a83c6/Yeni-r-nler-tur.png" 
        },
        { 
          id: 20, 
          name: "Kağıt Helvalı Gurme Lezzetler", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/410292ab-752a-4007-a570-9d7b6fa7c250/Ka-t-Helval-Gurme-Lezzetler-tur.jpg" 
        },
        { 
          id: 21, 
          name: "Yıl Dönümü Çiçekleri", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/7d24a340-8359-49ae-9de0-9e23951b7bf5/Y-l-D-n-m-i-ekleri-tur.png" 
        },
        { 
          id: 22, 
          name: "Çiçekli Hediye Setleri", 
          imageUrl: "https://cdn04.ciceksepeti.com/sliders/b84d5c8c-7835-48d1-9612-6b80c31bfc6d/-i-ekli-Hediye-Setleri-tur.png" 
        }
      ]
    },
    sliderAyarlari: {
      type: Object,
      default: () => ({
        cardWidth: 115,
        visibleCards: 9
      })
    }
  },
  setup(props, { emit }) {
    const currentPosition = ref(0);

    // Artık prop'tan alıyoruz
    const maxPosition = computed(() => {
      return -((props.kategoriler.length - props.sliderAyarlari.visibleCards) * props.sliderAyarlari.cardWidth);
    });

    const slide = (direction) => {
      if (direction === 'next') {
        if (currentPosition.value > maxPosition.value) {
          currentPosition.value -= props.sliderAyarlari.cardWidth;
        }
      } else if (direction === 'prev') {
        if (currentPosition.value < 0) {
          currentPosition.value += props.sliderAyarlari.cardWidth;
        } else {
          currentPosition.value = maxPosition.value;
        }
      }
    };

    const selectCategory = (category) => {
      emit('category-selected', category);
    };

    return {
      currentPosition,
      maxPosition,
      slide,
      selectCategory
    };
  }
}
</script>

<style scoped>
.category-slider-container {
  position: relative;
  max-width: 1100px;
  margin: 0 auto;
  background: white;
  border-radius: 0;
  padding: 5px 20px 5px 50px;
  border-top: none;
  box-shadow: none;
  margin-top: 0;
}

.category-slider {
  overflow: hidden;
  position: relative;
  margin: 0 10px 0 0;
}

.slider-track {
  display: flex;
  transition: transform 0.4s ease-in-out;
  gap: 15px;
  padding: 5px 0;
}

.category-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  flex: 0 0 100px;
}

.category-card {
  width: 100px;
  height: 100px;
  background: white;
  border-radius: 50%;
  cursor: pointer;
  transition: none;
  border: 1px solid #22c55e;
  box-shadow: 0 2px 8px rgba(34, 197, 94, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-bottom: 6px;
}

.category-card:hover {
  transform: none;
  border-color: #22c55e;
  box-shadow: 0 2px 8px rgba(34, 197, 94, 0.3);
}

.category-image {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  border-radius: 50%;
}

.category-name {
  font-size: 12px;
  font-weight: 400;
  color: #166534;
  text-align: center;
  line-height: 1.2;
  margin-top: 3px;
  max-width: 90px;
}

.slider-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 24px;
  height: 24px;
  background: white;
  border: 1px solid #d1d5db;
  border-radius: 50%;
  color: #6b7280;
  font-size: 12px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.slider-btn:hover:not(:disabled) {
  background: #f8f9fa;
  border-color: #9ca3af;
  color: #374151;
}

.prev-btn {
  left: 5px;
}

.next-btn {
  right: 5px;
}

.slider-btn:disabled {
  background: #f3f4f6;
  border-color: #d1d5db;
  color: #9ca3af;
  cursor: not-allowed;
  opacity: 0.5;
}

@media (max-width: 768px) {
  .category-slider-container {
    padding: 12px 8px 12px 15px;
  }
  
  .category-item {
    flex: 0 0 100px;
  }

  .category-card {
    width: 85px;
    height: 85px;
  }

  .category-name {
    font-size: 11px;
    max-width: 85px;
  }
  
  .slider-btn {
    width: 20px;
    height: 20px;
    font-size: 10px;
  }
  
  .prev-btn {
    left: 3px;
  }
  
  .next-btn {
    right: 3px;
  }
  
  .slider-track {
    gap: 12px;
  }
}
</style>