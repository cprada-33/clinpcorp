<template>
  <v-container fluid>
    <v-row>
      <v-col>
        <static-services-banner
          :title="bannerData.title"
          :description="bannerData.description"
          :image-src="bannerData.imageSrc"
          :image-alt="bannerData.imageAlt"
          :button-text="bannerData.buttonText"
          :button-color="bannerData.buttonColor"
          :image-position="bannerData.imagePosition" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="specializedBrokerData.title"
          :products="specializedBrokerData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const bannerData = computed(() => ({
  title: t("services.commercial.bannerTitle"),
  description: t("services.commercial.bannerDescription"),
  imageSrc: "/layout/banner_one.webp",
  imageAlt: t("services.commercial.bannerTitle"),
  buttonText: t("services.banner.buttonText"),
  buttonColor: "secondary",
  imagePosition: "right" as const,
}));

const specializedBrokerData = computed(() => ({
  title: t("services.commercial.specializedBroker.title"),
  products: [
    {
      id: 1,
      icon: "mdi-cube-outline",
      title: t("services.commercial.specializedBroker.sugar.title"),
      description: t("services.commercial.specializedBroker.sugar.description"),
    },
    {
      id: 2,
      icon: "mdi-gold",
      title: t("services.commercial.specializedBroker.metals.title"),
      description: t("services.commercial.specializedBroker.metals.description"),
    },
    {
      id: 3,
      icon: "mdi-pine-tree",
      title: t("services.commercial.specializedBroker.timber.title"),
      description: t("services.commercial.specializedBroker.timber.description"),
    },
    {
      id: 4,
      icon: "mdi-cube",
      title: t("services.commercial.specializedBroker.construction.title"),
      description: t("services.commercial.specializedBroker.construction.description"),
    },
    {
      id: 5,
      icon: "mdi-fire",
      title: t("services.commercial.specializedBroker.coal.title"),
      description: t("services.commercial.specializedBroker.coal.description"),
    },
    {
      id: 6,
      icon: "mdi-leaf",
      title: t("services.commercial.specializedBroker.agricultural.title"),
      description: t("services.commercial.specializedBroker.agricultural.description"),
    },
  ],
}));
</script>
