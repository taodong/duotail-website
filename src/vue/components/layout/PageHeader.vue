<template>
    <header :id="id"
            class="duotail-header">
        <div class="container-xxl">
            <div class="duotail-hero">
                <div class="duotail-hero-content">
                    <h1 class="duotail-hero-title"
                        v-html="parsedTitle"/>
                    <p class="duotail-hero-subtitle"
                       v-html="parsedSubtitle"/>

                    <!-- Buttons -->
                    <div v-if="showButton && Array.isArray(buttons) && buttons.length"
                         class="duotail-hero-buttons">
                        <Link v-for="(button, idx) in buttons"
                              :key="`${button.label}-${idx}`"
                              :url="button.url"
                              @click="emit('click', $event)">
                            <XLButton :label="button.label"
                                      :icon="button.icon"
                                      :class="idx > 0 ? 'btn-outline-light' : ''"/>
                        </Link>
                    </div>

                    <slot name="below-buttons"/>
                </div>

                <!-- Illustration -->
                <div class="duotail-hero-aside">
                    <slot/>
                </div>
            </div>
        </div>
    </header>
</template>

<script setup>
import {useUtils} from "/src/composables/utils.js"
import {computed} from "vue"
import Link from "/src/vue/components/generic/Link.vue"
import XLButton from "/src/vue/components/widgets/XLButton.vue"

const utils = useUtils()

const props = defineProps({
    id: String,
    title: String,
    subtitle: String,
    showButton: Boolean,
    buttons: Array
})

const emit = defineEmits(['click'])

const parsedTitle = computed(() => {
    return utils.parseCustomText(props.title)
})

const parsedSubtitle = computed(() => {
    return utils.parseCustomText(props.subtitle)
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

header.duotail-header {
    background-color: $dark;
    padding: calc(#{$navbar-height} + 5.5rem) 0 6rem;

    @include media-breakpoint-down(lg) {
        padding: calc(#{$navbar-height} + 3rem) 0 3.5rem;
    }
}

div.duotail-hero {
    display: grid;
    grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
    align-items: center;
    gap: 4rem;

    @include media-breakpoint-down(lg) {
        grid-template-columns: minmax(0, 1fr);
        gap: 2.5rem;
    }
}

h1.duotail-hero-title {
    margin-bottom: 1.25rem;
    color: $white;
    font-size: clamp(2rem, 1rem + 3.2vw, 3.5rem);
    line-height: 1.1;
    letter-spacing: -0.035em;
    text-wrap: balance;
}

p.duotail-hero-subtitle {
    max-width: 34rem;
    margin-bottom: 2rem;
    color: $light-4;
    font-size: clamp(1.05rem, 1rem + 0.3vw, 1.2rem);
    line-height: 1.6;
}

div.duotail-hero-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}
</style>
