<template>
  <v-app-bar elevation="0" :style="{ zIndex: 1050 }" class="border-b-sm">
    <div class="hidden-sm-and-down d-flex align-center">
      <NuxtLink :to="localePath('/')">
        <v-img src="/logo.png" alt="Logo" width="150" contain class="mr-4" />
      </NuxtLink>
    </div>

    <v-spacer />

    <v-toolbar-items class="hidden-sm-and-down">
      <v-btn :to="localePath('/')" :text="t('navigation.home')" :active="false">
        {{ t("navigation.home") }}
      </v-btn>

      <v-menu open-on-hover>
        <template #activator="{ props }">
          <v-btn v-bind="props" :text="t('navigation.services')">
            {{ t("navigation.services") }}
            <v-icon end>mdi-chevron-down</v-icon>
          </v-btn>
        </template>
        <v-list>
          <v-list-item
            v-for="service in serviceItems"
            :key="service.title"
            :to="service.to">
            <v-list-item-title>{{ service.title }}</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>

      <v-btn
        :to="localePath('/about')"
        :text="t('navigation.about')"
        :active="false">
        {{ t("navigation.about") }}
      </v-btn>

      <v-btn
        :to="localePath('/contact')"
        :text="t('navigation.contact')"
        :active="false">
        {{ t("navigation.contact") }}
      </v-btn>
    </v-toolbar-items>
    <!--
    <v-spacer />

    <div class="d-flex align-center pr-7">
      <v-btn
        :to="localePath('/track')"
        color="black"
        class="hidden-sm-and-down mr-4 bg-primary">
        {{ t("navigation.tracking") }}
      </v-btn>

      <common-language-switcher class="hidden-sm-and-down mr-2" color="black" />
      <v-app-bar-nav-icon class="hidden-md-and-up" @click="drawer = !drawer" />
    </div>
    -->
  </v-app-bar>

  <v-navigation-drawer
    v-model="drawer"
    temporary
    location="right"
    width="280"
    :style="{ zIndex: 1060 }">
    <v-list>
      <v-list-item
        v-for="item in navigationItems"
        :key="item.title"
        :to="item.to"
        @click="drawer = false">
        <v-list-item-title>{{ item.title }}</v-list-item-title>
      </v-list-item>

      <v-list-group>
        <template #activator="{ props }">
          <v-list-item v-bind="props">
            <v-list-item-title>{{
              t("navigation.services")
            }}</v-list-item-title>
          </v-list-item>
        </template>
        <v-list-item
          v-for="service in serviceItems"
          :key="service.title"
          :to="service.to"
          @click="drawer = false">
          <v-list-item-title>{{ service.title }}</v-list-item-title>
        </v-list-item>
      </v-list-group>

      <v-divider class="my-2" />

      <v-list-item :to="localePath('/tracking')" @click="drawer = false">
        <v-list-item-title>{{ t("navigation.tracking") }}</v-list-item-title>
      </v-list-item>

      <v-list-item :to="localePath('/login')" @click="drawer = false">
        <v-btn color="primary" variant="elevated" block class="mt-2">
          {{ t("navigation.login") }}
        </v-btn>
      </v-list-item>

      <v-divider class="my-2" />

      <v-list-item>
        <common-language-switcher />
      </v-list-item>
    </v-list>
  </v-navigation-drawer>
</template>

<script setup lang="ts">
const drawer = ref(false);

const { t } = useI18n();
const localePath = useLocalePath();

const navigationItems = computed(() => [
  { title: t("navigation.home"), to: localePath("/"), icon: "mdi-ferry" },
  { title: t("navigation.about"), to: localePath("/about") },
  { title: t("navigation.contact"), to: localePath("/contact") },
]);

const serviceItems = computed(() => [
  { title: t("services.maritime.title"), to: localePath("/services/maritime") },
  {
    title: t("services.logistical.title"),
    to: localePath("/services/logistical"),
  },
  {
    title: t("services.commercial.title"),
    to: localePath("/services/commercial"),
  },
]);
</script>

<style scoped>
.v-btn {
  text-transform: none;
  font-weight: 500;
}

.drawer-overlay {
  background: rgba(255, 255, 255, 0.1) !important;
  backdrop-filter: blur(10px) !important;
  -webkit-backdrop-filter: blur(10px) !important;
}

.drawer-overlay :deep(.v-list-item-title) {
  color: white !important;
}
</style>
