<template>
  <v-container class="py-15">
    <h1 class="text-center py-10">
      {{ $t("home.services.title") }}
    </h1>
    <v-row>
      <v-col
        v-for="service in services"
        :key="service.id"
        cols="12"
        md="4"
        class="d-flex flex-column align-center text-center">
        <v-icon :icon="service.logo" size="64" color="secondary" class="mb-4" />
        <h3 class="mb-2">{{ $t(service.titleKey) }}</h3>
        <p class="text-body-2">{{ $t(service.descriptionKey) }}</p>
      </v-col>
    </v-row>
    <v-row>
      <v-col class="d-flex justify-center">
        <common-btn
          :text="$t('home.services.viewAll')"
          class="bg-secondary my-10"
          :to="$localePath('/services/maritime')" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const services = [
  {
    id: 1,
    titleKey: "services.maritime.title",
    descriptionKey: "services.maritime.description",
    logo: "mdi-waves",
  },
  {
    id: 2,
    titleKey: "services.logistical.title",
    descriptionKey: "services.logistical.description",
    logo: "mdi-cogs",
  },
  {
    id: 3,
    titleKey: "services.commercial.title",
    descriptionKey: "services.commercial.description",
    logo: "mdi-handshake",
  },
];
</script>
