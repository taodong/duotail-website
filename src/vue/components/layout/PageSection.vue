<template>
    <!-- Site Section -->
    <section class="duotail-section"
             :id="id"
             :class="classList">

        <!-- Container -->
        <div class="container-xxl">
            <slot/>
        </div>
    </section>
</template>

<script setup>
import {computed} from "vue"

const props = defineProps({
    id: String,
    variant: String, // default, primary or dark.
    name: String,
    faIcon: String
})

const classList = computed(() => {
    return props.variant ?
        `duotail-section-${props.variant}` :
        ``
})
</script>

<style lang="scss">
@import "/src/scss/_theming.scss";

section.duotail-section {
    @include generate-dynamic-styles-with-hash((
        xxxl: (padding: 5.5rem 0em),
        xxl:  (padding: 5rem 0rem),
        lg:   (padding: 4rem 0rem),
        md:   (padding: 3.5rem 0rem),
        sm:   (padding: 3rem 0rem),
    ));

    background-color: $background-color;
    position: relative;
}

section.duotail-section-primary {
    background-color: lighten($primary, 38%);
}

section.duotail-section-dark {
    background-color: lighten($dark, 10%);
    color: $text-normal-contrast;

    .duotail-section-header-subtitle {
        color: $light-5;
    }
}
</style>