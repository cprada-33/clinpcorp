<template>
  <v-container class="py-8 bg-white rounded-xl">
    <v-row>
      <v-col cols="12" class="text-center">
        <h2 class="text-h5 font-weight-bold">{{ $t("staticContent.contactChannels.title") }}</h2>
      </v-col>
    </v-row>

    <v-row v-for="channel in channels" :key="channel.id">
      <v-col cols="2" class="d-flex align-center justify-center pa-0">
        <v-icon :icon="channel.icon" size="30" color="secondary" />
      </v-col>
      <v-col cols="10" class="d-flex flex-column">
        <h3 class="text-h6 font-weight-bold">{{ channel.title }}</h3>
        <p class="text-body-1">{{ channel.text }}</p>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const channels = computed(() => [
  {
    id: 1,
    icon: "mdi-phone",
    title: t("staticContent.contactChannels.phone"),
    text: t("contact.phone"),
  },
  {
    id: 2,
    icon: "mdi-email",
    title: t("staticContent.contactChannels.email"),
    text: t("contact.email"),
  },
  {
    id: 3,
    icon: "mdi-map-marker",
    title: t("staticContent.contactChannels.location"),
    text: t("contact.offices.usa.address"),
  },
]);
</script>
