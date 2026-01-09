<template>
  <v-form ref="formRef" v-model="valid" @submit.prevent="submitForm">
    <v-container>
      <!-- Route Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.shippingQuote.routeInformation") }}</h3>
        </v-col>
        <v-col cols="12" md="6">
          <FormsUnifiedPortSearch
            v-model="formData.routeFrom"
            :label="$t('forms.shippingQuote.from')"
            :placeholder="$t('forms.shippingQuote.fromPlaceholder')"
            required
            @port-selected="onFromPortSelected" />
        </v-col>
        <v-col cols="12" md="6">
          <FormsUnifiedPortSearch
            v-model="formData.routeTo"
            :label="$t('forms.shippingQuote.to')"
            :placeholder="$t('forms.shippingQuote.toPlaceholder')"
            required
            @port-selected="onToPortSelected" />
        </v-col>
      </v-row>

      <!-- Commodity Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.booking.commodity") }}</h3>
        </v-col>
        <v-col cols="12">
          <v-select
            v-model="formData.commodity"
            :items="commodityOptions"
            :label="$t('forms.booking.selectCommodity')"
            variant="outlined"
            required />
        </v-col>
      </v-row>

      <!-- Container Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.booking.containerDetails") }}</h3>
        </v-col>
        <v-col cols="12">
          <v-select
            v-model="formData.containerType"
            :items="containerOptions"
            :label="$t('forms.booking.containerType')"
            variant="outlined"
            required />
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model.number="formData.numberOfContainers"
            :label="$t('forms.booking.numberOfContainers')"
            type="number"
            variant="outlined"
            required />
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model.number="formData.weightPerContainer"
            :label="$t('forms.booking.weightPerContainer')"
            type="number"
            variant="outlined"
            required />
        </v-col>
      </v-row>

      <!-- Dates Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.shippingQuote.dates") }}</h3>
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.effectiveDate"
            :label="$t('forms.shippingQuote.effectiveDate')"
            type="date"
            variant="outlined"
            :min="today"
            required />
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.expiryDate"
            :label="$t('forms.shippingQuote.expiryDate')"
            type="date"
            variant="outlined"
            required />
        </v-col>
      </v-row>

      <!-- Company Details Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.booking.companyDetails") }}</h3>
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.companyName"
            :label="$t('forms.booking.companyName')"
            variant="outlined"
            required />
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.country"
            :label="$t('forms.booking.country')"
            variant="outlined"
            required />
        </v-col>
        <v-col cols="12">
          <v-text-field
            v-model="formData.companyEmail"
            :label="$t('forms.booking.companyEmail')"
            type="email"
            variant="outlined"
            required />
        </v-col>
      </v-row>

      <!-- Submit Message -->
      <v-row v-if="submitMessage">
        <v-col cols="12">
          <v-alert
            :type="submitSuccess ? 'success' : 'error'"
            :text="submitMessage"
            variant="tonal"
            closable
            @click:close="submitMessage = ''" />
        </v-col>
      </v-row>

      <!-- Submit Button -->
      <v-row>
        <v-col cols="12" class="text-center">
          <v-btn
            type="submit"
            color="primary"
            size="large"
            :disabled="!valid || isSubmitting"
            :loading="isSubmitting">
            {{ isSubmitting ? $t("forms.shippingQuote.submitting") : $t("forms.shippingQuote.submit") }}
          </v-btn>
        </v-col>
      </v-row>
    </v-container>
  </v-form>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from "vue";
import type { QuoteForm } from "@/src/types";
import type { PortOption } from "~/src/types/ports.types";
import commoditiesData from "~/src/constants/commodities.json";
import containersData from "~/src/constants/containers.json";

const { submitShippingQuote, loading, error, successMessage } = useRequests();

const formRef = ref();
const valid = ref(false);
const isSubmitting = computed(() => loading.value);
const submitMessage = computed(() => error.value || successMessage.value || "");
const submitSuccess = computed(() => !!successMessage.value);

const commodityOptions = commoditiesData;
const containerOptions = containersData;

// Get today's date in YYYY-MM-DD format for min date validation
const today = computed(() => {
  const date = new Date();
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${year}-${month}-${day}`;
});

const formData = reactive<QuoteForm>({
  routeFrom: "",
  routeTo: "",
  commodity: "",
  containerType: "",
  numberOfContainers: 1,
  weightPerContainer: 1000,
  effectiveDate: "",
  expiryDate: "",
  companyName: "",
  country: "",
  companyEmail: "",
});

const onFromPortSelected = (port: PortOption | null) => {
  formData.routeFrom = port ? port.value : "";
};

const onToPortSelected = (port: PortOption | null) => {
  formData.routeTo = port ? port.value : "";
};

const submitForm = async () => {
  const { valid: isValid } = await formRef.value.validate();

  if (!isValid) {
    return;
  }

  try {
    const result = await submitShippingQuote(formData);

    if (result.success) {
      console.log("Quote created successfully with ID:", result.id);
      formRef.value.reset();
      Object.assign(formData, {
        routeFrom: "",
        routeTo: "",
        commodity: "",
        containerType: "",
        numberOfContainers: 1,
        weightPerContainer: 1000,
        effectiveDate: "",
        expiryDate: "",
        companyName: "",
        country: "",
        companyEmail: "",
      });
    }
  } catch (error) {
    console.error("Error submitting form:", error);
  }
};
</script>
