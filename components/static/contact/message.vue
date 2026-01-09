<template>
  <v-container class="pa-8 bg-white rounded-xl">
    <v-row>
      <v-col cols="12">
        <h2 class="text-h5 font-weight-bold mb-8 text-center">
          {{ $t("forms.message.title") }}
        </h2>

        <v-form ref="form" @submit.prevent="handleSubmit">
          <v-row>
            <v-col cols="12">
              <label class="form-label">{{ $t("forms.message.name") }}</label>
              <v-text-field
                v-model="formData.name"
                variant="outlined"
                density="comfortable"
                :rules="[rules.required]"
                required
                hide-details="auto" />
            </v-col>

            <v-col cols="12">
              <label class="form-label">{{ $t("forms.message.email") }}</label>
              <v-text-field
                v-model="formData.email"
                type="email"
                variant="outlined"
                density="comfortable"
                :rules="[rules.required, rules.email]"
                required
                hide-details="auto" />
            </v-col>

            <v-col cols="12">
              <label class="form-label">{{ $t("forms.message.subject") }}</label>
              <v-text-field
                v-model="formData.subject"
                variant="outlined"
                density="comfortable"
                :rules="[rules.required]"
                required
                hide-details="auto" />
            </v-col>

            <v-col cols="12">
              <label class="form-label">{{ $t("forms.message.message") }}</label>
              <v-textarea
                v-model="formData.message"
                variant="outlined"
                rows="6"
                :rules="[rules.required]"
                required
                hide-details="auto" />
            </v-col>

            <v-col cols="12" class="text-center">
              <v-btn
                type="submit"
                color="primary"
                size="large"
                class="px-8"
                :loading="loading">
                {{ $t("forms.message.submit") }}
              </v-btn>
            </v-col>
          </v-row>
        </v-form>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();
const form = ref();
const loading = ref(false);

const formData = reactive({
  name: "",
  email: "",
  subject: "",
  message: "",
});

const rules = {
  required: (value: string) => !!value || t("forms.validation.required"),
  email: (value: string) => {
    const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return pattern.test(value) || t("forms.validation.emailValid");
  },
};

const handleSubmit = async () => {
  const { valid } = await form.value.validate();

  if (valid) {
    loading.value = true;
    // Aqu� ir�a la l�gica para enviar el formulario
    console.log("Form submitted:", formData);

    // Simular env�o
    setTimeout(() => {
      loading.value = false;
      // Limpiar formulario
      form.value.reset();
    }, 1500);
  }
};
</script>

<style scoped lang="scss">
.v-form {
  max-width: 100%;
}

.form-label {
  display: block;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: rgb(var(--v-theme-on-surface));
}
</style>
