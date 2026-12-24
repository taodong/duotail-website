<template>
    <details class="duotail-item-faq-question"
             :open="props.open">
        <summary>
            <h3 class="duotail-item-faq-question-title"
                v-html="parsedQuestion"/>
            <i class="fa-solid fa-chevron-down"
               aria-hidden="true"/>
        </summary>

        <p class="duotail-item-faq-question-answer"
           v-html="parsedAnswer"/>
    </details>
</template>

<script setup>
import {computed} from "vue"
import {useUtils} from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    question: String,
    answer: String,
    /** Whether the answer is shown at first **/
    open: Boolean
})

const parsedQuestion = computed(() => {
    return utils.parseCustomText(props.question)
})

const parsedAnswer = computed(() => {
    return utils.parseCustomText(props.answer)
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

details.duotail-item-faq-question {
    border-bottom: 1px solid $surface-border;

    &[open] summary i {
        transform: rotate(180deg);
    }
}

summary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 1.15rem 0;
    cursor: pointer;
    list-style: none;

    &::-webkit-details-marker {
        display: none;
    }

    i {
        color: $primary;
        font-size: 0.85rem;
        transition: transform 0.2s;
    }

    &:hover h3 {
        color: $primary-text;
    }
}

h3.duotail-item-faq-question-title {
    margin: 0;
    font-size: 1.1rem;
    font-weight: 600;
    line-height: 1.4;
}

p.duotail-item-faq-question-answer {
    margin: 0;
    padding: 0 2.5rem 1.4rem 0;
    color: $light-7;
    line-height: 1.7;

    @include media-breakpoint-down(sm) {
        padding-right: 0;
    }
}
</style>
