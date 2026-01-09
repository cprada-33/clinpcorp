<template>
  <v-container class="py-15">
    <v-row>
      <v-col cols="12" class="text-center mb-8">
        <h2 class="text-h3 font-weight-bold">{{ $t("about.corporateValues.title") }}</h2>
        <p class="text-h6 font-weight-regular text-grey-darken-1 mt-4">
          {{ $t("about.corporateValues.subtitle") }}
        </p>
      </v-col>
    </v-row>

    <v-row>
      <v-col
        v-for="value in values"
        :key="value.id"
        cols="12"
        md="4"
        class="d-flex justify-center mb-8">
        <static-about-values-card
          :image="value.image"
          :title="value.title"
          :description="value.description" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const values = computed(() => [
  {
    id: 1,
    image: "/layout/value-uno.png",
    title: t("about.corporateValues.values.integrity.title"),
    description: t("about.corporateValues.values.integrity.description"),
  },
  {
    id: 2,
    image: "/layout/value-dos.png",
    title: t("about.corporateValues.values.synergy.title"),
    description: t("about.corporateValues.values.synergy.description"),
  },
  {
    id: 3,
    image: "/layout/value-tres.png",
    title: t("about.corporateValues.values.commitment.title"),
    description: t("about.corporateValues.values.commitment.description"),
  },
]);
</script>
