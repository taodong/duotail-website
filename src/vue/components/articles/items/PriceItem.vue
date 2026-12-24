<template>
    <article class="duotail-price-item"
             :class="{'duotail-price-item-highlight': props.highlight}">
        <h3 class="duotail-price-item-title"
            v-html="parsedTitle"/>

        <p class="duotail-price-item-price"
           v-html="parsedPrice"/>

        <p class="duotail-price-item-description"
           v-html="utils.parseCustomText(props.description)"/>

        <PlanVisual v-if="props.visual"
                    :caption="props.visual.caption"
                    :tiles="props.visual.tiles"/>

        <ul class="duotail-price-item-features">
            <li v-for="feature in props.features"
                :key="feature"
                v-html="utils.parseCustomText(feature)"/>
        </ul>

        <!-- Button -->
        <Link v-if="props.buttonType !== 'notification'"
              :url="props.buttonUrl">
            <XLButton :label="props.buttonText"
                      :class="buttonClass"/>
        </Link>
        <XLButton v-else
                  :label="props.buttonText"
                  :class="buttonClass"
                  @click="triggerNotification"/>
    </article>
</template>

<script setup>
import {computed} from "vue"
import {useUtils} from "/src/composables/utils.js"
import Link from "/src/vue/components/generic/Link.vue"
import PlanVisual from "/src/vue/components/articles/items/PlanVisual.vue"
import XLButton from "/src/vue/components/widgets/XLButton.vue"

const utils = useUtils()

const props = defineProps({
    title: String,
    description: String,
    /** {caption, tiles}, see PlanVisual **/
    visual: Object,
    highlight: Boolean,
    features: {
        type: Array,
        default: () => []
    },
    price: String,
    buttonUrl: { type: String, default: "" },
    buttonText: String,
    buttonType: {
        type: String,
        default: "url"
    },
    buttonNotice: { type: String, default: "" }
})

const emit = defineEmits(['notify'])

const parsedTitle = computed(() => {
    return utils.parseCustomText(props.title)
})

const parsedPrice = computed(() => {
    return utils.parseCustomText(props.price)
})

const buttonClass = computed(() => {
    return props.highlight ? 'w-100 px-2' : 'w-100 px-2 btn-outline-dark'
})

const triggerNotification = () => {
    // Emit up to parent section to show the Notification modal
    emit('notify', { message: props.buttonNotice, level: 'info' })
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

article.duotail-price-item {
    display: grid;
    grid-row: span 6;
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: subgrid;
    align-items: start;
    row-gap: 1.1rem;
    padding: 2rem;
    border: 1px solid $surface-border;
    border-radius: $surface-radius;
    background-color: $white;

    @include media-breakpoint-down(lg) {
        grid-row: auto;
        grid-template-rows: none;
    }

    @include media-breakpoint-down(sm) {
        padding: 1.5rem;
    }
}

article.duotail-price-item-highlight {
    border-color: $primary;
    box-shadow: 0 0 0 1px $primary;
}

h3.duotail-price-item-title {
    margin: 0;
    font-size: 1.25rem;
}

p.duotail-price-item-price {
    margin: 0;
    color: $dark;
    line-height: 1.2;

    :deep(.fs-1) {
        font-weight: 700;
        letter-spacing: -0.03em;
    }

    :deep(.fs-3), :deep(.fs-6) {
        font-size: 1rem !important;
        color: $light-7;
    }
}

p.duotail-price-item-description {
    margin: 0;
    color: $light-7;
    line-height: 1.6;
}

ul.duotail-price-item-features {
    list-style: none;
    margin: 0;
    padding: 0;
    font-size: 0.95rem;

    li {
        display: flex;
        justify-content: space-between;
        gap: 1rem;
        padding: 0.65rem 0;
        border-bottom: 1px solid $surface-border;

        &:last-child {
            border-bottom: 0;
        }
    }

    :deep(b) {
        font-weight: 400;
        color: $light-7;
    }

    :deep(span) {
        flex-shrink: 0;
        max-width: 60%;
        text-align: right;
        font-weight: 600;
        color: $dark !important;
    }
}
</style>
