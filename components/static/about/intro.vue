<template>
  <v-container class="py-15">
    <v-row align="center">
      <v-col cols="12" md="6">
        <h2 class="text-h3 font-weight-bold mb-6">About Us</h2>
        <p class="text-body-1">
          With 5 years of market presence, Clinpcorp Corporation emerged from the
          vision of a group of professionals with extensive experience in the
          sector. Our foundation was based on a clear principle: to combine the
          agility of a new enterprise with the deep knowledge that only experience
          provides. Our founding team possesses a background of over 15 years in
          shipping lines, freight agencies, and international trading, enabling us
          to offer mature and effective solutions.
        </p>
        <p class="text-body-1 mt-4">
          We are a company where youth is synonymous with innovation, and
          experience is our guarantee of solidity.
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
