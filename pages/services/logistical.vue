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
          :title="landTransportationData.title"
          :products="landTransportationData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="valueAddedServicesData.title"
          :products="valueAddedServicesData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="specializedServicesData.title"
          :products="specializedServicesData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const bannerData = computed(() => ({
  title: t("services.logistical.bannerTitle"),
  description: t("services.logistical.bannerDescription"),
  imageSrc: "/layout/banner_one.webp",
  imageAlt: t("services.logistical.bannerTitle"),
  buttonText: t("services.banner.buttonText"),
  buttonColor: "secondary",
  imagePosition: "right" as const,
}));

const landTransportationData = computed(() => ({
  title: t("services.logistical.landTransportation.title"),
  products: [
    {
      id: 1,
      icon: "mdi-truck-fast",
      title: t("services.logistical.landTransportation.directCLM.title"),
      description: t("services.logistical.landTransportation.directCLM.description"),
    },
    {
      id: 2,
      icon: "mdi-warehouse",
      title: t("services.logistical.landTransportation.comprehensiveCLM.title"),
      description: t("services.logistical.landTransportation.comprehensiveCLM.description"),
    },
    {
      id: 3,
      icon: "mdi-earth",
      title: t("services.logistical.landTransportation.internationalCLM.title"),
      description: t("services.logistical.landTransportation.internationalCLM.description"),
    },
  ],
}));

const valueAddedServicesData = computed(() => ({
  title: t("services.logistical.valueAddedServices.title"),
  products: [
    {
      id: 4,
      icon: "mdi-package-variant-closed",
      title: t("services.logistical.valueAddedServices.consolidation.title"),
      description: t("services.logistical.valueAddedServices.consolidation.description"),
    },
    {
      id: 5,
      icon: "mdi-map-marker-path",
      title: t("services.logistical.valueAddedServices.techTrack.title"),
      description: t("services.logistical.valueAddedServices.techTrack.description"),
    },
    {
      id: 6,
      icon: "mdi-file-document-check",
      title: t("services.logistical.valueAddedServices.customsCare.title"),
      description: t("services.logistical.valueAddedServices.customsCare.description"),
    },
  ],
}));

const specializedServicesData = computed(() => ({
  title: t("services.logistical.specializedServices.title"),
  products: [
    {
      id: 7,
      icon: "mdi-shield-check",
      title: t("services.logistical.specializedServices.secure.title"),
      description: t("services.logistical.specializedServices.secure.description"),
    },
  ],
}));
</script>
