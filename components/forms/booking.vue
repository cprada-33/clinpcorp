<template>
  <v-form ref="formRef" v-model="valid" @submit.prevent="submitForm">
    <v-container>
      <!-- Port Information Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.booking.portInformation") }}</h3>
        </v-col>
        <v-col cols="12" md="6">
          <FormsUnifiedPortSearch
            v-model="formData.portOfLoading"
            :label="$t('forms.booking.portOfLoading')"
            :placeholder="$t('forms.booking.portOfLoadingPlaceholder')"
            required
            @port-selected="onLoadingPortSelected" />
        </v-col>
        <v-col cols="12" md="6">
          <FormsUnifiedPortSearch
            v-model="formData.portOfDischarge"
            :label="$t('forms.booking.portOfDischarge')"
            :placeholder="$t('forms.booking.portOfDischargePlaceholder')"
            required
            @port-selected="onDischargePortSelected" />
        </v-col>
      </v-row>

      <!-- Booking Details Section -->
      <v-row>
        <v-col cols="12">
          <h3>{{ $t("forms.booking.bookingDetails") }}</h3>
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.vesselDeparture"
            :label="$t('forms.booking.vesselDeparture')"
            type="date"
            variant="outlined"
            required />
        </v-col>
        <v-col cols="12" md="6">
          <v-text-field
            v-model="formData.quotationContractNumber"
            :label="$t('forms.booking.quotationContractNumber')"
            variant="outlined"
            required />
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
            {{ isSubmitting ? $t("forms.booking.submitting") : $t("forms.booking.submit") }}
          </v-btn>
        </v-col>
      </v-row>
    </v-container>
  </v-form>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from "vue";
import type { BookingForm } from "@/src/types/index";
import type { PortOption } from "~/src/types/ports.types";
import commoditiesData from "~/src/constants/commodities.json";
import containersData from "~/src/constants/containers.json";

const { submitBooking, loading, error, successMessage } = useRequests();

const formRef = ref();
const valid = ref(false);
const isSubmitting = computed(() => loading.value);
const submitMessage = computed(() => error.value || successMessage.value || "");
const submitSuccess = computed(() => !!successMessage.value);

const commodityOptions = commoditiesData;
const containerOptions = containersData;

const formData = reactive<BookingForm>({
  portOfLoading: "",
  portOfDischarge: "",
  vesselDeparture: "",
  quotationContractNumber: "",
  commodity: "",
  containerType: "",
  numberOfContainers: 1,
  weightPerContainer: 1000,
  companyName: "",
  country: "",
  companyEmail: "",
});

const onLoadingPortSelected = (port: PortOption | null) => {
  formData.portOfLoading = port ? port.value : "";
};

const onDischargePortSelected = (port: PortOption | null) => {
  formData.portOfDischarge = port ? port.value : "";
};

const submitForm = async () => {
  const { valid: isValid } = await formRef.value.validate();

  if (!isValid) {
    return;
  }

  try {
    const result = await submitBooking(formData);

    if (result.success) {
      console.log("Booking created successfully with ID:", result.id);
      formRef.value.reset();
      Object.assign(formData, {
        portOfLoading: "",
        portOfDischarge: "",
        vesselDeparture: "",
        quotationContractNumber: "",
        commodity: "",
        containerType: "",
        numberOfContainers: 1,
        weightPerContainer: 1000,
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
