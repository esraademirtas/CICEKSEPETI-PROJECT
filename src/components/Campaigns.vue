<template>
  <div class="campaigns-container"> <!--Tüm kampanyaları saran ana container-->
    <!-- ÜST SATIR - 2 BÜYÜK KART -->
    <div class="top-row">
      <div
        v-for="campaign in topRowCampaigns"
        :key="campaign.id"
        class="campaign-card large-card"
        :class="`card-${campaign.id}`"
        :style="{ backgroundImage: `url('${campaign.imageUrl}')` }"
        @click="navigateToCategory(campaign.category)"
      >
        <div class="campaign-content" v-if="showContent">
          <div class="campaign-title">{{ campaign.title }}</div>
          <div class="delivery-badge">{{ campaign.badge }}</div>
        </div>
      </div>
    </div>

    <!-- İKİNCİ SATIR - 3 KART -->
    <div class="bottom-row">
      <div
        v-for="campaign in bottomRowCampaigns"
        :key="campaign.id"
        class="campaign-card"
        :class="`card-${campaign.id}`"
        :style="{ backgroundImage: `url('${campaign.imageUrl}')` }"
        @click="navigateToCategory(campaign.category)"
      >
        <div class="campaign-content" v-if="showContent">
          <div class="campaign-title">{{ campaign.title }}</div>
          <div class="delivery-badge">{{ campaign.badge }}</div>
        </div>
      </div>
    </div>

    <!-- ÜÇÜNCÜ SATIR - 2 KART -->
    <div class="new-row">
      <div
        v-for="campaign in newRowCampaigns"
        :key="campaign.id"
        class="campaign-card large-card"
        :class="`card-${campaign.id}`"
        :style="{ backgroundImage: `url('${campaign.imageUrl}')` }"
        @click="navigateToCategory(campaign.category)"
      >
        <div class="campaign-content" v-if="showContent">
          <div class="campaign-title">{{ campaign.title }}</div>
          <div class="delivery-badge">{{ campaign.badge }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  campaignsData: {
    type: Object,
    default: () => ({
      topRow: [],
      bottomRow: [],
      newRow: [],
    }),
  },
  categoryNames: {
    type: Object,
    default: () => ({}),
  },
  showContent: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["campaign-click"]);
const topRowCampaigns = computed(() => props.campaignsData.topRow || []);
const bottomRowCampaigns = computed(() => props.campaignsData.bottomRow || []);
const newRowCampaigns = computed(() => props.campaignsData.newRow || []);
const navigateToCategory = (category) => {
  const categoryName = props.categoryNames[category] || category;
  alert(`${categoryName} kategorisine yönlendiriliyorsunuz... 🎯`);
  emit("campaign-click", category);
};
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
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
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
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
}

.large-card {
  height: 200px;
  border-radius: 8px;
}

.campaign-content {
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
  padding: 15px;
  width: 100%;
  color: white;
}

.campaign-title {
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 5px;
}

.delivery-badge {
  font-size: 12px;
  background: #ff4444;
  padding: 2px 8px;
  border-radius: 12px;
  display: inline-block;
}

/* Kart arka plan stilleri */
.card-1 {
  background-position: center 30%;
}
.card-2 {
  background-position: center 40%;
}
.card-3 {
  background-position: center 45%;
  height: 160px;
}
.card-4 {
  background-position: center 50%;
  height: 160px;
}
.card-5 {
  background-position: center 48%;
  height: 160px;
}
.card-6 {
  background-position: center 30%;
}
.card-7 {
  background-position: center 35%;
}

@media (max-width: 768px) {
  .campaigns-container {
    padding: 15px 15px 15px 15px;
  }

  .top-row,
  .bottom-row,
  .new-row {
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

  .card-3,
  .card-4,
  .card-5 {
    height: 140px;
    background-size: cover;
    background-position: center 45%;
  }

  .card-1,
  .card-2,
  .card-6,
  .card-7 {
    background-size: cover;
    border-radius: 8px;
  }

  .campaign-content {
    padding: 10px;
  }

  .campaign-title {
    font-size: 14px;
  }

  .delivery-badge {
    font-size: 10px;
  }
}
</style>
