<template>
    <!-- Home page section, while on the home page -->
    <a v-if="props.item.section && isHomePage"
       :href="hash"
       @click.exact.prevent="_onSectionClicked">
        <slot>{{ props.item.label }}</slot>
    </a>

    <!-- Home page section, from another page -->
    <router-link v-else-if="props.item.section"
                 :to="{path: '/', hash}">
        <slot>{{ props.item.label }}</slot>
    </router-link>

    <!-- External link -->
    <a v-else
       :href="props.item.url"
       target="_blank"
       rel="noopener">
        <slot>{{ props.item.label }}</slot>
    </a>
</template>

<script setup>
import {computed} from "vue"
import {useRoute, useRouter} from "vue-router"

const route = useRoute()
const router = useRouter()

const props = defineProps({
    /** An item from navigation.json: {label, section} or {label, url} **/
    item: {
        type: Object,
        required: true
    }
})

const isHomePage = computed(() => route.path === "/")
const hash = computed(() => `#${props.item.section}`)

const _onSectionClicked = () => {
    router.push({path: "/", hash: hash.value})
    // Native scrolling honours the navbar offset (scroll-padding-top in _layout.scss)
    document.querySelector(hash.value)?.scrollIntoView({behavior: "smooth"})
}
</script>
