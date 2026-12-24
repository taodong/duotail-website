<template>
    <footer class="duotail-footer">
        <slot/>
    </footer>
</template>

<script setup>
</script>

<style lang="scss">
@import "/src/scss/_theming.scss";

.duotail-footer {
    background-color: $footer-bg-color;

    // Links sit on a dark background here
    :is(p, .duotail-footer-legal) a {
        color: $light-3;

        &:hover {
            color: $white;
        }
    }
}
</style>