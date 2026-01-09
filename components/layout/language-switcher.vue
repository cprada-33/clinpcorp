<template>
  <v-menu location="top" :offset="10">
    <template v-slot:activator="{ props }">
      <v-btn
        v-bind="props"
        class="language-switcher"
        color="primary"
        icon
        size="large"
        elevation="4">
        <v-icon size="28">mdi-translate</v-icon>
      </v-btn>
    </template>

    <v-list class="pa-0" density="compact">
      <v-list-item
        v-for="lang in languages"
        :key="lang.code"
        :active="currentLocale === lang.code"
        @click="changeLanguage(lang.code)">
        <template v-slot:prepend>
          <v-icon :icon="lang.icon" size="20" class="me-2" />
        </template>
        <v-list-item-title>{{ lang.name }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </v-menu>
</template>

<script setup lang="ts">
const switchLocalePath = useSwitchLocalePath();
const { locale } = useI18n();
const router = useRouter();

const languages = [
  { code: "en", name: "English", icon: "mdi-flag-variant" },
  { code: "es", name: "Español", icon: "mdi-flag-variant" },
];

const currentLocale = computed(() => locale.value);

const changeLanguage = async (lang: string) => {
  const newPath = switchLocalePath(lang);
  localStorage.setItem("user-locale", lang);
  await router.push(newPath);
};
</script>

<style scoped lang="scss">
.language-switcher {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 1000;
  transition: transform 0.2s ease, box-shadow 0.2s ease;

  &:hover {
    transform: scale(1.1);
  }
}

@media (max-width: 768px) {
  .language-switcher {
    bottom: 16px;
    right: 16px;
  }
}
</style>
