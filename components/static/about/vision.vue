<template>
  <v-container class="py-15 bg-white rounded-xl">
    <v-row>
      <v-col cols="12" class="text-center">
        <h2 class="text-h3 font-weight-bold">{{ $t("about.mission.title") }} & {{ $t("about.vision.title") }}</h2>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" class="text-center">
        <p class="text-h6 font-weight-regular text-grey-darken-1">
          {{ $t("about.corporateValues.subtitle") }}
        </p>
      </v-col>
    </v-row>

    <v-row class="mt-8">
      <v-col
        cols="12"
        md="6"
        class="d-flex flex-column align-center text-center">
        <v-icon
          icon="mdi-eye-outline"
          size="64"
          color="secondary"
          class="mb-4" />
        <h3 class="text-h5 font-weight-bold mb-4">{{ $t("about.vision.title") }}</h3>
        <p class="text-body-1">
          {{ $t("about.vision.description") }}
        </p>
      </v-col>

      <v-col
        cols="12"
        md="6"
        class="d-flex flex-column align-center text-center">
        <v-icon icon="mdi-target" size="64" color="secondary" class="mb-4" />
        <h3 class="text-h5 font-weight-bold mb-4">{{ $t("about.mission.title") }}</h3>
        <p class="text-body-1">
          {{ $t("about.mission.description") }}
        </p>
      </v-col>
    </v-row>
  </v-container>
</template>
