<template>
  <v-container class="py-15">
    <v-row align="center">
      <v-col cols="12" md="6">
        <h2 class="text-h3 font-weight-bold mb-6">{{ $t("about.title") }}</h2>
        <p class="text-body-1">
          {{ $t("about.description") }}
        </p>
        <p class="text-body-1 mt-4">
          {{ $t("about.mobileDescription") }}
        </p>
      </v-col>
      <v-col cols="12" md="6">
        <v-img
          src="/layout/banner_one.webp"
          alt="About Us"
          class="story-image"
          cover />
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped lang="scss">
.story-image {
  width: 100%;
  height: 100%;
  min-height: 400px;
  border-radius: 16px;
}

@media (max-width: 768px) {
  .story-image {
    min-height: 300px;
  }
}
</style>
