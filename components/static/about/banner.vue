<template>
  <v-container fluid class="px-0">
    <v-row>
      <v-col cols="12" class="banner-section pa-0">
        <div class="banner-image-wrapper">
          <img
            src="/layout/banner_about.jpg"
            :alt="$t('about.banner.imageAlt')"
            class="banner-image" />
          <div class="banner-overlay"></div>
          <div class="banner-content">
            <h1 class="banner-title">{{ $t("about.banner.title") }}</h1>
          </div>
        </div>
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped lang="scss">
.banner-section {
  position: relative;
  width: 100%;
}

.banner-image-wrapper {
  position: relative;
  width: 100%;
  height: 60vh;
  overflow: hidden;
}

.banner-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.banner-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgb(var(--v-theme-primary));
  opacity: 0.9;
  z-index: 1;
}

.banner-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  z-index: 2;
  width: 100%;
  padding: 0 2rem;
}

.banner-title {
  color: white;
  font-size: 3.5rem;
  font-weight: 700;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
  margin: 0;
  text-transform: uppercase;
}

@media (max-width: 768px) {
  .banner-image-wrapper {
    height: 40vh;
  }

  .banner-title {
    font-size: 2rem;
  }
}
</style>
