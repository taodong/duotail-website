<template>
    <figure class="duotail-plan-visual">
        <div class="duotail-plan-visual-tiles"
             aria-hidden="true">
            <span v-for="(tile, index) in tiles"
                  :key="index"
                  class="duotail-plan-visual-tile"
                  :class="`duotail-plan-visual-tile-${tile.type}`">
                <i :class="tile.icon"/>
            </span>
        </div>
        <figcaption>{{ props.caption }}</figcaption>
    </figure>
</template>

<script setup>
import {computed} from "vue"

const props = defineProps({
    caption: String,
    /** [{type: "identity" | "alias" | "addon", icon, count}] **/
    tiles: {
        type: Array,
        default: () => []
    }
})

const tiles = computed(() => {
    return props.tiles.flatMap(tile => Array(tile.count).fill(tile))
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

figure.duotail-plan-visual {
    margin: 0;
    padding: 1.25rem;
    border-radius: $control-radius;
    background-color: $light-1;
}

div.duotail-plan-visual-tiles {
    display: flex;
    gap: 0.6rem;
}

span.duotail-plan-visual-tile {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex: 0 1 3rem;
    min-width: 0;
    aspect-ratio: 1;
    border: 2px solid transparent;
    border-radius: $control-radius;
    font-size: 1.25rem;

    &.duotail-plan-visual-tile-identity {
        background-color: $primary;
        color: $white;
    }

    &.duotail-plan-visual-tile-alias {
        border-color: $primary;
        background-color: $white;
        color: $primary;
    }

    &.duotail-plan-visual-tile-addon {
        background-color: $light-2;
        color: $light-6;
    }
}

figcaption {
    margin-top: 0.75rem;
    font-size: 0.9rem;
    font-weight: 600;
    color: $dark;
}
</style>
