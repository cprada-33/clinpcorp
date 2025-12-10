<template>
  <v-container class="py-8 bg-white rounded-xl">
    <v-row>
      <v-col cols="12" class="text-center">
        <h2 class="text-h5 font-weight-bold">Other ways to reach us</h2>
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
const channels = [
  {
    id: 1,
    icon: "mdi-phone",
    title: "Phone",
    text: "+1 786 6593582",
  },
  {
    id: 2,
    icon: "mdi-email",
    title: "Email",
    text: "info@clinpcorp.com",
  },
  {
    id: 3,
    icon: "mdi-map-marker",
    title: "Location",
    text: "123 Business Street, City, Country",
  },
];
</script>
