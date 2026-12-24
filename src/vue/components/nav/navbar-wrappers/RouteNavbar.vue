<template>
    <Navbar :brand-logo="logo"
            :brand-label="label"
            brand-url="/"
            :expandable="false"/>
</template>

<script setup>
import Navbar from "/src/vue/components/nav/navbar/Navbar.vue"

defineProps({
    logo: String,
    label: String
})
</script>
