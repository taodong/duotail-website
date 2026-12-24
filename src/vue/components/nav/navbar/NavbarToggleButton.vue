<template>
    <button class="duotail-navbar-toggle"
            :class="collapsed ? `closed` : `open`"
            type="button"
            :aria-expanded="!collapsed"
            :aria-label="collapsed ? 'Open menu' : 'Close menu'">
        <i :class="icon"
           aria-hidden="true"/>
    </button>
</template>

<script setup>
import {computed} from "vue"

const props = defineProps({
    collapsed: Boolean
})

const icon = computed(() => {
    return props.collapsed ?
        `fas fa-bars` :
        `fas fa-xmark`
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

button.duotail-navbar-toggle {
    $button-size: 40px;

    position: absolute;
    top:calc($navbar-height/2 - $button-size/2);
    right: 25px;

    width: $button-size;
    height: $button-size;
    background-color: $nav-background-color;

    font-size: 1rem;
    font-family: $headings-font-family;
    font-weight: $font-weight-bold;

    border: 2px solid lighten($nav-background-color, 5%);
    border-radius: $control-radius;
    color: $light-4;

    display: flex;
    align-items: center;
    justify-content: center;

    @include media-breakpoint-up(lg) {
        display: none;
    }

    @media (max-height: 400px) {
        top:calc($navbar-height/2 - $button-size/2 - 5px);
    }
}

button.duotail-navbar-toggle.open {
    background-color: lighten($nav-background-color, 5%);
    border-color: lighten($nav-background-color, 10%);
    color:$white;
}
</style>