<template>
  <div class="values-card">
    <div class="image-wrapper">
      <v-img :src="image" :alt="title" class="circular-image" cover />
    </div>
    <div class="card-content bg-primary">
      <h3 class="card-title text-white">{{ title }}</h3>
      <p class="card-description text-white">{{ description }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  image: string;
  title: string;
  description: string;
}

defineProps<Props>();
</script>

<style scoped lang="scss">
.values-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 350px;
  height: 400px;
  margin: 0 auto;
}

.image-wrapper {
  position: relative;
  z-index: 2;
  width: 200px;
  height: 200px;
  margin-bottom: -100px;
  padding: 8px;
  background-color: white;
  border-radius: 50%;
}

.circular-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.card-content {
  position: relative;
  z-index: 1;
  width: 100%;
  height: 300px;
  padding: 120px 2rem 2rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
}

.card-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.card-description {
  font-size: 1rem;
  line-height: 1.6;
  opacity: 0.95;
}

@media (max-width: 768px) {
  .image-wrapper {
    width: 150px;
    height: 150px;
    margin-bottom: -75px;
  }

  .card-content {
    padding: 90px 1.5rem 1.5rem;
  }

  .card-title {
    font-size: 1.25rem;
  }

  .card-description {
    font-size: 0.9rem;
  }
}
</style>
