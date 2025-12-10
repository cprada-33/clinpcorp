<template>
  <v-container fluid>
    <v-row align="center" class="service-card-row">
      <v-col cols="12" md="6" :order="contentOrder" class="content-column">
        <div class="content-wrapper">
          <h1 class="text-h2 font-weight-bold font-italic pb-5">
            {{ title }}
          </h1>
          <p class="service-description">
            {{ description }}
          </p>
          <v-btn
            :color="buttonColor"
            :variant="buttonVariant"
            size="large"
            class="mt-4">
            {{ buttonText }}
          </v-btn>
        </div>
      </v-col>

      <v-col cols="12" md="6" :order="imageOrder">
        <v-img :src="imageSrc" :alt="imageAlt" class="service-image" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
interface Props {
  title: string;
  description: string;
  imageSrc: string;
  imageAlt?: string;
  buttonText: string;
  buttonColor?: string;
  buttonVariant?: "flat" | "elevated" | "tonal" | "outlined" | "text" | "plain";
  imagePosition?: "left" | "right";
}

const props = withDefaults(defineProps<Props>(), {
  imageAlt: "",
  buttonColor: "secondary",
  buttonVariant: "elevated",
  imagePosition: "right",
});

const imageOrder = computed(() => {
  return props.imagePosition === "left" ? 1 : 2;
});

const contentOrder = computed(() => {
  return props.imagePosition === "left" ? 2 : 1;
});
</script>

<style scoped lang="scss">
.service-card-row {
  min-height: 400px;
}

.service-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 16px;
}

.content-column {
  display: flex;
  align-items: center;
  padding: 2rem;
}

.content-wrapper {
  width: 100%;
}

.service-description {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #666;
  margin: 0;
}

@media (max-width: 768px) {
  .service-card-row {
    flex-direction: column !important;
    min-height: auto;
  }

  .image-column,
  .content-column {
    order: unset !important;
  }

  .image-container {
    aspect-ratio: 16 / 10;
  }

  .content-column {
    padding: 1rem;
  }

  .service-title {
    font-size: 1.5rem;
  }

  .service-description {
    font-size: 1rem;
  }
}
</style>
