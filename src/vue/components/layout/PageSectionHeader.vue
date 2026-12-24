<template>
    <div class="duotail-section-header">
        <component :is="props.tag"
                   class="duotail-section-header-title"
                   v-html="parsedTitle"/>
        <p class="duotail-section-header-subtitle"
           v-html="parsedSubtitle"/>
    </div>
</template>

<script setup>
import {computed} from "vue"
import {useUtils} from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    title: String,
    subtitle: String,
    contrast: Boolean,
    /** Use h1 on pages that have no hero **/
    tag: {
        type: String,
        default: "h2"
    }
})

const parsedTitle = computed(() => {
    return utils.parseCustomText(props.title, props.contrast)
})

const parsedSubtitle = computed(() => {
    return utils.parseCustomText(props.subtitle)
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-section-header {
    max-width: 720px;
    margin: 0 auto 3rem;
    text-align: center;

    @include media-breakpoint-down(md) {
        margin-bottom: 2rem;
    }
}

.duotail-section-header-title {
    margin-bottom: 0.75rem;
    font-size: clamp(1.65rem, 1.2rem + 1.6vw, 2.4rem);
    line-height: 1.2;
    letter-spacing: -0.025em;
    color: inherit;
    text-wrap: balance;
}

p.duotail-section-header-subtitle {
    margin-bottom: 0;
    font-size: 1.1rem;
    color: $light-7;
    text-wrap: balance;
}
</style>
