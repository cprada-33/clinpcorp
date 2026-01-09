<template>
  <v-container class="py-15">
    <v-row>
      <v-col cols="12" class="text-center">
        <h2 class="text-h3 font-weight-bold">{{ $t("staticContent.contactMain.title") }}</h2>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" class="text-center mb-8">
        <p class="text-h6 font-weight-regular text-grey-darken-1">
          {{ $t("staticContent.contactMain.subtitle") }}
        </p>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="7" class="d-flex flex-column">
        <static-contact-message />
      </v-col>

      <v-col cols="12" md="5" class="d-flex flex-column">
        <static-contact-channels />
        <div class="mt-6 rounded-xl">
          <iframe
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3151.835434509374!2d144.95373631531654!3d-37.81720997975195!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6ad65d43f1f3b7a1%3A0x5045675218ce7e0!2sMelbourne%20VIC%2C%20Australia!5e0!3m2!1sen!2sus!4v1234567890123!5m2!1sen!2sus"
            width="100%"
            height="300"
            style="border: 0; border-radius: 16px"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade" />
        </div>
      </v-col>
    </v-row>
  </v-container>
</template>
