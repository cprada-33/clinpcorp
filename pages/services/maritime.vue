<template>
  <v-container fluid>
    <v-row>
      <v-col>
        <static-services-banner
          :title="bannerData.title"
          :description="bannerData.description"
          :image-src="bannerData.imageSrc"
          :image-alt="bannerData.imageAlt"
          :button-text="bannerData.buttonText"
          :button-color="bannerData.buttonColor"
          :image-position="bannerData.imagePosition" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="baseFreightData.title"
          :products="baseFreightData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="specializedCapacityData.title"
          :products="specializedCapacityData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="freightManagementData.title"
          :products="freightManagementData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const bannerData = {
  title: "Maritime Services",
  description:
    "Comprehensive maritime transportation solutions including vessel chartering, port operations, and cargo management. We provide end-to-end maritime services to ensure your cargo reaches its destination safely and efficiently.",
  imageSrc: "/layout/banner_one.webp",
  imageAlt: "Maritime Services",
  buttonText: "Contact Us",
  buttonColor: "secondary",
  imagePosition: "right" as const,
};

const baseFreightData = {
  title: "Base Freight for Strategic Routes",
  products: [
    {
      id: 1,
      icon: "mdi-ferry",
      title: "Asia-Pacific Express (APX)",
      description:
        "Dedicated sea freight from Shanghai, Ningbo, and Guangzhou to destination ports without cargo transshipment.",
    },
    {
      id: 2,
      icon: "mdi-ferry",
      title: "Americas Short Sea (ASS)",
      description:
        "Rapid cargo mobilization service from Miami and Los Angeles to key ports in Central America and the Caribbean, with high frequencies.",
    },
    {
      id: 3,
      icon: "mdi-ferry",
      title: "Med-Europe Connect (MEC)",
      description:
        "Freight from Turkish and Spanish ports (e.g., Mersin and Valencia) to Central America and the Caribbean, efficiently connecting with the European and Mediterranean markets.",
    },
  ],
};

const specializedCapacityData = {
  title: "Specialized Capacity Products",
  products: [
    {
      id: 4,
      icon: "mdi-calendar-check",
      title: "Guaranteed Slot Charter",
      description:
        "Guaranteed space reservation (slots) for clients with high and recurring volumes, ensuring capacity even during peak season.",
    },
    {
      id: 5,
      icon: "mdi-ship-wheel",
      title: "Dedicated Vessel Service (Bareboat Charter)",
      description:
        "Full charter of a vessel for a single client, ideal for large-scale projects or specialized cargo requiring exclusive routing and scheduling.",
    },
    {
      id: 6,
      icon: "mdi-clock-fast",
      title: "Priority Loading Window (VEP)",
      description:
        "Loading and unloading priority for clients with time-sensitive goods, guaranteeing compliance with departure and arrival dates.",
    },
  ],
};

const freightManagementData = {
  title: "Freight Management Products",
  products: [
    {
      id: 7,
      icon: "mdi-file-document-outline",
      title: "Flat Rate Contract",
      description:
        "Long-term agreement that freezes the base freight rate for a determined volume, protecting the client from market volatility, for established short periods.",
    },
    {
      id: 8,
      icon: "mdi-package-variant",
      title: "Integrated Multimodal Freight",
      description:
        '"All-in" rate that integrates the maritime cost with subsequent land transport, in a single quote and invoice, simplifying management and total cost.',
    },
  ],
};
</script>
