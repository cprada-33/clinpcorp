<template>
  <v-container class="py-10">
    <v-row>
      <v-col>
        <h3 class="text-h4 font-weight-bold mb-8">{{ title }}</h3>
      </v-col>
    </v-row>

    <v-row class="d-flex flex-column">
      <v-col
        v-for="product in products"
        :key="product.id"
        cols="12"
        md="12"
        class="d-flex align-start mb-6">
        <v-icon :icon="product.icon" size="48" color="secondary" class="mr-4" />
        <div>
          <h4 class="text-h6 font-weight-bold mb-2">{{ product.title }}</h4>
          <p class="text-body-1">{{ product.description }}</p>
        </div>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
interface Product {
  id: number;
  icon: string;
  title: string;
  description: string;
}

interface Props {
  title: string;
  products: Product[];
}

defineProps<Props>();
</script>

<style scoped lang="scss">
.v-col {
  transition: transform 0.2s ease;

  &:hover {
    transform: translateX(4px);
  }
}
</style>
