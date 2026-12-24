<template>
    <div class="duotail-navbar-brand"
         :class="{
             'duotail-navbar-brand-expand': props.expand
         }">

        <!-- Logo -->
        <img :src="props.logo"
             alt=""
             class="img img-fluid duotail-navbar-brand-img"/>

        <!-- Label -->
        <span v-html="parsedLabel"
              class="duotail-navbar-brand-text"/>
    </div>
</template>

<script setup>
import {computed} from "vue"
import {useUtils} from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    logo: String,
    label: String,
    expand: Boolean
})

const parsedLabel = computed(() => {
    return utils.parseCustomText(props.label)
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-navbar-brand {
    @include generate-dynamic-styles-with-hash((
        xxxl: (font-size: 1.4rem),
        lg:   (font-size: 1.25rem)
    ));

    img.duotail-navbar-brand-img {
        height: 2.4rem;
        width: 2.4rem;
    }

    display: inline-flex;
    align-items: center;
    letter-spacing: -0.02em;
    font-family: $headings-font-family;
    font-weight: $headings-font-weight;
    color: $text-normal-contrast;
    transition: font-size 0.3s ease-in-out;
    padding: 5px 0 5px;

    @include media-breakpoint-down(lg) {
        min-height: $navbar-height;
        padding: 0;
        transition: none;
    }

    @media (max-height: 400px) {
        font-size: 1.2rem;
        min-height: calc($navbar-height - 20px);
    }
}

img.duotail-navbar-brand-img {
    @include generate-dynamic-styles-with-hash((
        xxxl: (height: 2.6rem, width: 2.6rem),
        lg:   (height: 2.4rem, width: 2.4rem)
    ));

    position: relative;
    margin-right: 0.5rem;
    transition: height 0.3s ease-in-out, width 0.3s ease-in-out;
    @include media-breakpoint-down(lg) {
        transition: none;
    }

    @media (max-height: 400px) {
        height: 2.2rem!important;
        width: 2.2rem!important;
    }
}

div.duotail-navbar-brand-expand {
    font-size: 1.5rem;
    img.duotail-navbar-brand-img {
        width: 2.6rem;
        height: 2.6rem;
    }

    @include media-breakpoint-down(xl) {
        font-size: 1.45rem;
        img.duotail-navbar-brand-img {
            width: 2.5rem;
            height: 2.5rem;
        }
    }
}
</style>