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
          :title="landTransportationData.title"
          :products="landTransportationData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="valueAddedServicesData.title"
          :products="valueAddedServicesData.products" />
      </v-col>
    </v-row>

    <v-row>
      <v-col>
        <static-services-products
          :title="specializedServicesData.title"
          :products="specializedServicesData.products" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const bannerData = {
  title: "Logistical Services",
  description:
    "End-to-end logistics services optimizing your supply chain through integrated multimodal transport solutions. We provide comprehensive land transportation and value-added services to streamline your operations.",
  imageSrc: "/layout/banner_one.webp",
  imageAlt: "Logistical Services",
  buttonText: "Contact Us",
  buttonColor: "secondary",
  imagePosition: "right" as const,
};

const landTransportationData = {
  title: "Land Transportation Services",
  products: [
    {
      id: 1,
      icon: "mdi-truck-fast",
      title: "Direct CLM (Factory to Port)",
      description:
        "We connect your production center to the port of shipment efficiently and securely. We manage direct pickup at your factory and transport to the dock, guaranteeing optimized transit times and the integrity of your goods from the origin of the logistics chain.",
    },
    {
      id: 2,
      icon: "mdi-warehouse",
      title: "Comprehensive CLM (Port to Door)",
      description:
        "We offer a complete solution from the arrival of your goods at the destination port to final delivery at your facilities. We handle all port management, deconsolidation, customs clearance, and inland transport, simplifying the process into a single integrated service.",
    },
    {
      id: 3,
      icon: "mdi-earth",
      title: "International CLM (Country to Country)",
      description:
        "We manage cross-border land transportation between countries in the region, coordinating all logistical, legal, and customs aspects. We guarantee a smooth operation compliant with international regulations, optimizing crossing times and reducing operational complexity for your company.",
    },
  ],
};

const valueAddedServicesData = {
  title: "Value-Added Services (Key Differentiators)",
  products: [
    {
      id: 4,
      icon: "mdi-package-variant-closed",
      title: "CLM Consolidation",
      description:
        "For small and medium-sized enterprises (SMEs) with lower volumes. We consolidate shipments to optimize costs and improve efficiency.",
    },
    {
      id: 5,
      icon: "mdi-map-marker-path",
      title: "CLM TechTrack",
      description:
        "For all clients, especially those with critical supply chains. The client knows where their merchandise is at every stage, not just when it's on the ship. Real-time tracking and visibility throughout the entire journey.",
    },
    {
      id: 6,
      icon: "mdi-file-document-check",
      title: "CLM Customs Care",
      description:
        "For clients unfamiliar with local regulations or those wishing to avoid risks and incidents. Local expertise in each country, expediting procedures and preventing costly fines or detentions.",
    },
  ],
};

const specializedServicesData = {
  title: "Specialized Services",
  products: [
    {
      id: 7,
      icon: "mdi-shield-check",
      title: "CLM Secure",
      description:
        "Management of comprehensive cargo insurance with broad coverage and customizable options, managed directly by us to simplify claims. A simplified contracting and claims process, without cumbersome procedures for the client.",
    },
  ],
};
</script>
