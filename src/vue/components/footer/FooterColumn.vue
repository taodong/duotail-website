<template>
    <div class="duotail-footer-col col-12 col-sm-6"
         :class="`col-lg-${props.lgSize}`">
        <h2 class="duotail-footer-col-title">{{ props.title }}</h2>

        <p v-for="(descriptionItem, index) in props.description"
           :key="index"
           v-html="descriptionItem"/>

        <ul v-if="props.links.length > 0">
            <li v-for="link in props.links"
                :key="link.label">
                <NavItemLink :item="link"/>
            </li>
        </ul>
    </div>
</template>

<script setup>
import NavItemLink from "/src/vue/components/nav/NavItemLink.vue"

const props = defineProps({
    title: String,
    description: {
        type: Array,
        default: () => []
    },
    /** Items from navigation.json **/
    links: {
        type: Array,
        default: () => []
    },
    lgSize: {
        type: Number,
        default: 6
    }
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-footer-col {
    font-size: 0.95rem;
}

h2.duotail-footer-col-title {
    margin-bottom: 0.9rem;
    font-size: 1rem;
    font-weight: 600;
    letter-spacing: 0;
    color: $white;
}

p {
    margin-bottom: 0.5rem;
    color: $light-5;
}

ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

li {
    margin-bottom: 0.5rem;
}

li a {
    color: $light-5;

    &:hover {
        color: $white;
    }
}
</style>
