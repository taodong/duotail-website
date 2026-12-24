<template>
    <article class="duotail-system-feature-card h-100">
        <div class="duotail-system-feature-card-body">
            <div class="duotail-system-feature-card-heading">
                <span class="duotail-system-feature-card-icon"
                      aria-hidden="true">
                    <template v-if="props.badge">{{ props.badge }}</template>
                    <i v-else :class="props.icon"/>
                </span>

                <h3 class="duotail-system-feature-card-title mb-0"
                    v-html="parsedTitle"/>
            </div>

            <p class="duotail-system-feature-card-detail mb-0"
               v-html="parsedDetail"/>
        </div>
    </article>
</template>

<script setup>
import { computed } from "vue"
import { useUtils } from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    title: String,
    icon: String,
    /** Short text shown in place of the icon, such as a step number **/
    badge: String,
    detail: String
})

const parsedTitle = computed(() => {
    return utils.parseCustomText(props.title)
})

const parsedDetail = computed(() => {
    return utils.parseCustomText(props.detail)
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

article.duotail-system-feature-card {
    padding: 1.75rem;
    border: 1px solid $surface-border;
    border-radius: $surface-radius;
    background-color: $white;

    @include media-breakpoint-down(md) {
        padding: 1.35rem;
    }
}

div.duotail-system-feature-card-heading {
    display: flex;
    align-items: center;
    gap: 0.85rem;
    margin-bottom: 1rem;
}

span.duotail-system-feature-card-icon {
    flex: 0 0 auto;
    width: 2.5rem;
    height: 2.5rem;
    border-radius: $control-radius;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background-color: rgba($primary, 0.12);
    color: $primary-text;
    font-weight: 700;
}

h3.duotail-system-feature-card-title {
    font-size: 1.2rem;
    line-height: 1.3;
}

p.duotail-system-feature-card-detail {
    color: $light-7;
    line-height: 1.65;
    overflow-wrap: break-word;
}
</style>
