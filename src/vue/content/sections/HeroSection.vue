<template>
    <!-- Heading Section -->
    <PageHeader :id="props.id"
                title="A purpose for every address.<br>Sense for your inbox."
                subtitle="Give every sign-up its own address. Only the senders *you allow* reach your inbox.<br>Keep using Gmail, Outlook or any inbox you already have."
                :show-button="true"
                :buttons="[
                    { label: 'Get started free', icon: 'fa-solid fa-arrow-right', url: 'https://my.duotail.com/register' },
                    { label: 'How it works', icon: 'fa-solid fa-book-open', url: 'https://docs.duotail.com/welcome' }
                ]"
                @click="_onHeaderClick">
        <HeroIllustration/>

        <template #below-buttons>
            <HeroAppDownload/>
        </template>
    </PageHeader>

    <NotificationPopup :notification="notification"
                       @close="_onPopupClose"/>
</template>

<script setup>
import { ref } from "vue"
import PageHeader from "/src/vue/components/layout/PageHeader.vue"
import HeroIllustration from "/src/vue/components/layout/HeroIllustration.vue"
import HeroAppDownload from "/src/vue/components/layout/HeroAppDownload.vue"
import NotificationPopup from "/src/vue/components/widgets/NotificationPopup.vue"

const props = defineProps({
    id: String,
    extra: Object
})

const notification = ref(null)

const _onHeaderClick = (url) => {
    if (url === 'get-started') {
        notification.value = {
            message: 'Thank you for your interest! The Get Started page is coming soon.',
            level: 'info'
        }
    } else {
        window.open(url, '_blank')
    }
}

const _onPopupClose = () => {
    notification.value = null
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";
</style>