<template>
    <PageWrapper id="duotail-home-page"
                 :no-padding="true"
                 :sections="sections"/>
</template>

<script setup>
import PageWrapper from "/src/vue/components/layout/PageWrapper.vue"
import SectionInfo from "/src/models/SectionInfo.js"
import FaqSection from "/src/vue/content/sections/FaqSection.vue"
import HeroSection from "/src/vue/content/sections/HeroSection.vue"
import LeanInboxSection from "/src/vue/content/sections/LeanInboxSection.vue"
import FounderSection from "/src/vue/content/sections/FounderSection.vue"
import HowItWorksSection from "/src/vue/content/sections/HowItWorksSection.vue"
import SystemSection from "/src/vue/content/sections/SystemSection.vue"
import PriceSection from "/src/vue/content/sections/PriceSection.vue"

// Menu labels for these sections live in /src/data/navigation.json
const sections = [
    new SectionInfo('hero',         HeroSection),
    new SectionInfo('lean',         LeanInboxSection),
    new SectionInfo('how',          HowItWorksSection),
    new SectionInfo('benefits',     SystemSection),
    new SectionInfo('price',        PriceSection),
    new SectionInfo('faq',          FaqSection),
    new SectionInfo('founder',      FounderSection),
]
</script>
