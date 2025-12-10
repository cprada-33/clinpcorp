<template>
  <v-container class="py-15">
    <v-row>
      <v-col cols="12" class="text-center mb-8">
        <h2 class="text-h3 font-weight-bold">Our Core Values</h2>
        <p class="text-h6 font-weight-regular text-grey-darken-1 mt-4">
          The principles that guide our commitment to excellence
        </p>
      </v-col>
    </v-row>

    <v-row>
      <v-col
        v-for="value in values"
        :key="value.id"
        cols="12"
        md="4"
        class="d-flex justify-center mb-8">
        <static-about-values-card
          :image="value.image"
          :title="value.title"
          :description="value.description" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const values = [
  {
    id: 1,
    image: "/layout/value-uno.png",
    title: "Integrity and Trust",
    description: "We act with honesty and transparency in all our operations.",
  },
  {
    id: 2,
    image: "/layout/value-dos.png",
    title: "Synergy and Innovation",
    description:
      "We enhance value through internal collaboration and the constant pursuit of better solutions.",
  },
  {
    id: 3,
    image: "/layout/value-tres.png",
    title: "Commitment and Excellence",
    description:
      "We are dedicated to exceeding expectations with impeccable and secure execution.",
  },
];
</script>
