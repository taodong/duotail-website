<template>
    <div class="duotail-footer-block" :class="className">
        <div class="container-xxl">
            <div v-if="row" class="row gy-5 duotail-footer-row">
                <slot/>
            </div>

            <slot v-else/>
        </div>
    </div>
</template>

<script setup>
import {computed} from "vue"

const props = defineProps({
    darken: Boolean,
    row: Boolean,
})

const className = computed(() => {
    return props.darken ?
        "duotail-footer-block-darken" :
        ""
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-footer-block {
    min-height: 40px;
    background-color: $footer-bg-color;
    padding: 1.25rem 0;
    &-darken {
        background-color: $footer-bg-highlight-color;
    }
}

div.duotail-footer-row {
    padding: 2.5rem 0;
}
</style>