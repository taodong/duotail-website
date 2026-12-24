<template>
    <!-- Services Section -->
    <PageSection variant="primary"
                 :id="props.id">
        <!-- Title -->
        <PageSectionHeader title="Price plans"
                           subtitle="Tailored for your needs"/>

        <!-- Content -->
        <PageSectionContent>
            <div class="duotail-price-grid">
                <PriceItem v-for="price in prices"
                           :key="price.title"
                           :title="price.title"
                           :description="price.description"
                           :visual="price.visual"
                           :highlight="price.highlight"
                           :features="price.features"
                           :price="price.price"
                           :buttonUrl="price.button.link"
                           :buttonText="price.button.text"
                           :buttonType="price.button.type"
                           :buttonNotice="price.button.notice"
                           @notify="onNotify"/>
            </div>

            <p class="duotail-price-note">{{ pricesData.note }}</p>
        </PageSectionContent>

        <!-- Notification Modal (single instance) -->
        <NotificationPopup :notification="notification" @close="notification = null" />
    </PageSection>
</template>

<script setup>
import PageSection from "/src/vue/components/layout/PageSection.vue"
import PageSectionHeader from "/src/vue/components/layout/PageSectionHeader.vue"
import PageSectionContent from "/src/vue/components/layout/PageSectionContent.vue"
import PriceItem from "/src/vue/components/articles/items/PriceItem.vue"
import pricesData from "/src/data/price.json"
import { ref } from 'vue'
import NotificationPopup from "/src/vue/components/widgets/NotificationPopup.vue"

const props = defineProps({
    id: String
})

const prices = pricesData.prices

// Notification state managed at section level
const notification = ref(null)

const onNotify = (payload) => {
    // Expecting payload: { message: string, level: 'info' | 'warning' | 'error' }
    notification.value = payload
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

// Each card spans the same six rows, so prices, lists and buttons line up across cards
div.duotail-price-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    grid-template-rows: repeat(4, auto) 1fr auto;
    column-gap: 1.5rem;

    @include media-breakpoint-down(lg) {
        grid-template-columns: minmax(0, 560px);
        grid-template-rows: none;
        justify-content: center;
        row-gap: 1.5rem;
    }
}

p.duotail-price-note {
    margin: 1.5rem 0 0;
    text-align: center;
    text-wrap: balance;
    color: $light-7;
}
</style>
