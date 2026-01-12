<template>
  <v-container fluid class="bg-grey-lighten-4 py-12">
    <v-row class="justify-center mb-8">
      <v-col cols="auto">
        <v-btn
          size="large"
          elevation="0"
          :color="selectedOption === 'quote' ? 'primary' : 'grey-lighten-2'"
          @click="selectOption('quote')">
          Request a Quote
        </v-btn>
        <v-btn
          size="large"
          elevation="0"
          :color="selectedOption === 'booking' ? 'primary' : 'grey-lighten-2'"
          @click="selectOption('booking')">
          Make a Booking
        </v-btn>
      </v-col>
    </v-row>

    <Transition name="form-slide">
      <v-row v-if="selectedOption" class="justify-center">
        <v-col cols="12" md="8" lg="6">
          <div ref="formContainer" class="form-container text-black">
            <forms-shipping-quote v-if="selectedOption === 'quote'" />
            <forms-booking v-else-if="selectedOption === 'booking'" />
          </div>
        </v-col>
      </v-row>
    </Transition>
  </v-container>
</template>

<script setup lang="ts">
import { ref, watch, nextTick } from "vue";

const selectedOption = ref<string>("");
const formContainer = ref<HTMLElement | null>(null);

const selectOption = (optionId: string) => {
  selectedOption.value = selectedOption.value === optionId ? "" : optionId;
};

// const getSelectedOptionTitle = () => {
//   if (selectedOption.value === "quote") return "Request a Quote";
//   if (selectedOption.value === "booking") return "Make a Booking";
//   return "";
// };

watch(selectedOption, (newValue) => {
  if (newValue) {
    nextTick(() => {
      if (formContainer.value) {
        const offset = 100;
        const elementPosition = formContainer.value.getBoundingClientRect().top;
        const offsetPosition = elementPosition + window.pageYOffset - offset;

        window.scrollTo({
          top: offsetPosition,
          behavior: "smooth",
        });
      }
    });
  }
});
</script>

<style scoped lang="scss">
.form-container {
  margin-top: 2rem;
  padding: 1.5rem;
  border-radius: 12px;
  background-color: white;
}

.form-title {
  font-size: clamp(1.5rem, 3vw, 2.5rem);
  font-weight: 600;
  text-align: center;
  color: rgb(var(--v-theme-primary));
}

.form-slide-enter-active,
.form-slide-leave-active {
  transition: all 0.5s ease-in-out;
}

.form-slide-enter-from,
.form-slide-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}

.form-slide-enter-to,
.form-slide-leave-from {
  opacity: 1;
  transform: translateY(0);
}

.banner-title {
  font-size: clamp(2rem, 5vw, 4rem);
  margin-bottom: 1rem;
  line-height: 1.2;
}
</style>
