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
          :title="baseFreightData.title"
          :products="baseFreightData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="specializedCapacityData.title"
          :products="specializedCapacityData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="freightManagementData.title"
          :products="freightManagementData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const bannerData = computed(() => ({
  title: t("services.maritime.bannerTitle"),
  description: t("services.maritime.bannerDescription"),
  imageSrc: "/layout/banner_one.webp",
  imageAlt: t("services.maritime.bannerTitle"),
  buttonText: t("services.banner.buttonText"),
  buttonColor: "secondary",
  imagePosition: "right" as const,
}));

const baseFreightData = computed(() => ({
  title: t("services.maritime.baseFreight.title"),
  products: [
    {
      id: 1,
      icon: "mdi-ferry",
      title: t("services.maritime.baseFreight.apx.title"),
      description: t("services.maritime.baseFreight.apx.description"),
    },
    {
      id: 2,
      icon: "mdi-ferry",
      title: t("services.maritime.baseFreight.ass.title"),
      description: t("services.maritime.baseFreight.ass.description"),
    },
    {
      id: 3,
      icon: "mdi-ferry",
      title: t("services.maritime.baseFreight.mec.title"),
      description: t("services.maritime.baseFreight.mec.description"),
    },
  ],
}));

const specializedCapacityData = computed(() => ({
  title: t("services.maritime.specializedCapacity.title"),
  products: [
    {
      id: 4,
      icon: "mdi-calendar-check",
      title: t("services.maritime.specializedCapacity.guaranteedSlot.title"),
      description: t("services.maritime.specializedCapacity.guaranteedSlot.description"),
    },
    {
      id: 5,
      icon: "mdi-ship-wheel",
      title: t("services.maritime.specializedCapacity.dedicatedVessel.title"),
      description: t("services.maritime.specializedCapacity.dedicatedVessel.description"),
    },
    {
      id: 6,
      icon: "mdi-clock-fast",
      title: t("services.maritime.specializedCapacity.priorityLoading.title"),
      description: t("services.maritime.specializedCapacity.priorityLoading.description"),
    },
  ],
}));

const freightManagementData = computed(() => ({
  title: t("services.maritime.freightManagement.title"),
  products: [
    {
      id: 7,
      icon: "mdi-file-document-outline",
      title: t("services.maritime.freightManagement.flatRate.title"),
      description: t("services.maritime.freightManagement.flatRate.description"),
    },
    {
      id: 8,
      icon: "mdi-package-variant",
      title: t("services.maritime.freightManagement.integratedMultimodal.title"),
      description: t("services.maritime.freightManagement.integratedMultimodal.description"),
    },
  ],
}));
</script>
