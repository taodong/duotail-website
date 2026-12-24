<template>
    <article class="duotail-info-block-faq">
        <slot/>
    </article>
</template>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

article.duotail-info-block-faq {
    max-width: 860px;
    margin: 0 auto;
    border-top: 1px solid $surface-border;
}
</style>
