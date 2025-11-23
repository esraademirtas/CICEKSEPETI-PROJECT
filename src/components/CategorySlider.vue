<template>
  <div class="category-slider-container">
    <button
      class="slider-btn prev-btn"
      @click="slide('prev')"
      :disabled="isAtStart"
    >
      ‹
    </button>
    <div class="category-slider" ref="sliderRef">
      <div
        class="slider-track"
        :style="{ transform: `translateX(${currentPosition}px)` }"
      >
        <div
          v-for="category in categories"
          :key="category.id"
          class="category-item"
          @click="selectCategory(category)"
        >
          <div class="category-card">
            <div
              class="category-image"
              :style="{ backgroundImage: `url(${category.imageUrl})` }"
            ></div>
          </div>
          <div class="category-name">{{ category.name }}</div>
        </div>
      </div>
    </div>
    <button
      class="slider-btn next-btn"
      @click="slide('next')"
      :disabled="isAtEnd"
    >
      ›
    </button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from "vue";

const props = defineProps({
  categories: {
    type: Array,
    default: () => [],
  },
  cardWidth: {
    type: Number,
    default: 115,
  },
  visibleCards: {
    type: Number,
    default: 9,
  },
});

const emit = defineEmits(["category-selected"]);
const currentPosition = ref(0);
const maxPosition = ref(0);
const sliderRef = ref(null);
const isAtStart = computed(() => currentPosition.value >= 0);
const isAtEnd = computed(() => currentPosition.value <= maxPosition.value);

// Methods
const calculateMaxPosition = () => {
  if (!sliderRef.value) return;

  const containerWidth = sliderRef.value.offsetWidth;
  const totalWidth = props.categories.length * props.cardWidth;
  maxPosition.value = Math.min(0, containerWidth - totalWidth);
};

const slide = (direction) => {
  const slideAmount = props.cardWidth * 3;

  if (direction === "next" && !isAtEnd.value) {
    currentPosition.value = Math.max(
      maxPosition.value,
      currentPosition.value - slideAmount
    );
  } else if (direction === "prev" && !isAtStart.value) {
    currentPosition.value = Math.min(0, currentPosition.value + slideAmount);
  }
};

const selectCategory = (category) => {
  emit("category-selected", category);
};

// Lifecycle
onMounted(() => {
  nextTick(() => {
    calculateMaxPosition();
  });
});
</script>

<style scoped>
.category-slider-container {
  position: relative;
  max-width: 1100px;
  margin: 0 auto;
  background: white;
  padding: 5px 20px 5px 50px;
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
  cursor: pointer;
}

.category-card {
  width: 100px;
  height: 100px;
  background: white;
  border-radius: 50%;
  border: 1px solid #22c55e;
  box-shadow: 0 2px 8px rgba(34, 197, 94, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-bottom: 6px;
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
    flex: 0 0 85px;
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