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
          :title="specializedBrokerData.title"
          :products="specializedBrokerData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const bannerData = {
  title: "Commercial Services",
  description:
    "Strategic commercial services facilitating international trade operations and business development. We offer specialized international brokerage for strategic commodities with expertise in quality assurance and compliance.",
  imageSrc: "/layout/banner_one.webp",
  imageAlt: "Commercial Services",
  buttonText: "Contact Us",
  buttonColor: "secondary",
  imagePosition: "right" as const,
};

const specializedBrokerData = {
  title: "Specialized International Broker",
  products: [
    {
      id: 1,
      icon: "mdi-cube-outline",
      title: "Icumsa Sugar 45 / 150 / 600-1200",
      description:
        "Specialized intermediation in all Icumsa grades, guaranteeing certified quality and compliance with technical specifications for demanding markets.",
    },
    {
      id: 2,
      icon: "mdi-gold",
      title: "Metals: Iron, Aluminum, Copper",
      description:
        "Expert brokerage in industrial metals, with knowledge of grades, international standards, and direct connection with producers and end consumers.",
    },
    {
      id: 3,
      icon: "mdi-pine-tree",
      title: "Timber: Sawn, Logs",
      description:
        "Commercial management of wood products with origin traceability and compliance with international forestry regulations.",
    },
    {
      id: 4,
      icon: "mdi-cube",
      title: "Construction Materials: Stone, Sand, Granite",
      description:
        "Intermediation in high-demand construction materials, with specialized logistics for high-volume and high-weight products.",
    },
    {
      id: 5,
      icon: "mdi-fire",
      title: "Coal",
      description:
        "Brokerage in thermal and metallurgical coal, with quality analysis and coordination of the comprehensive supply chain.",
    },
    {
      id: 6,
      icon: "mdi-leaf",
      title: "Agricultural: Urea, Methionine",
      description:
        "We connect producers with global markets for essential agricultural inputs, ensuring quality and timely delivery.",
    },
  ],
};
</script>
