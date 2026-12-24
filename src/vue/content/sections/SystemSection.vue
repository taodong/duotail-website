<template>
    <PageSection :id="props.id">
        <PageSectionHeader title="What you gain"
                           subtitle="An address you can publish, an inbox only you control"/>

        <PageSectionContent>
            <div class="duotail-system-grid">
                <ItemSystemFeature v-for="feature in features"
                                   :key="feature.title"
                                   :title="feature.title"
                                   :icon="feature.icon"
                                   :detail="feature.detail"/>
            </div>
        </PageSectionContent>
    </PageSection>
</template>

<script setup>
import PageSection from "/src/vue/components/layout/PageSection.vue"
import PageSectionHeader from "/src/vue/components/layout/PageSectionHeader.vue"
import PageSectionContent from "/src/vue/components/layout/PageSectionContent.vue"
import ItemSystemFeature from "/src/vue/components/articles/items/ItemSystemFeature.vue"
import featureData from "/src/data/feature.json"

const props = defineProps({
    id: String
})

const features = featureData.features ?? []
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

// Five cards: three, then two wider ones
div.duotail-system-grid {
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    gap: 1.5rem;

    > * {
        grid-column: span 2;
    }

    > :nth-child(n + 4) {
        grid-column: span 3;
    }

    @include media-breakpoint-down(lg) {
        grid-template-columns: minmax(0, 1fr);

        > *, > :nth-child(n + 4) {
            grid-column: auto;
        }
    }
}
</style>
