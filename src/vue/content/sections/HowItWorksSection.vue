<template>
    <PageSection variant="primary"
                 :id="props.id">
        <PageSectionHeader title="Three steps. No new mailbox."
                           subtitle="Set up in minutes and keep the email app you already love"/>

        <PageSectionContent>
            <article class="duotail-how-it-works">
                <div class="row row-cols-1 row-cols-lg-3 g-4">
                    <div v-for="step in steps"
                         :key="step.title"
                         class="col">
                        <ItemSystemFeature :title="step.title"
                                           :icon="step.icon"
                                           :badge="step.badge"
                                           :detail="step.detail"/>
                    </div>
                </div>

                <div v-if="callout"
                     class="duotail-how-it-works-callout">
                    <i :class="callout.icon"
                       aria-hidden="true"/>
                    <div>
                        <p class="duotail-how-it-works-callout-title mb-1">{{ callout.title }}</p>
                        <p class="mb-0" v-html="callout.detail"/>
                    </div>
                </div>

                <div class="duotail-how-it-works-app">
                    <div>
                        <h3 class="duotail-how-it-works-app-title">{{ app.title }}</h3>
                        <p class="duotail-how-it-works-app-detail">{{ app.detail }}</p>
                        <a class="duotail-how-it-works-app-button btn btn-outline-dark"
                           :href="app.url"
                           target="_blank"
                           rel="noopener">
                            <i class="fa-brands fa-google-play me-2"
                               aria-hidden="true"/>{{ app.button }}
                        </a>
                    </div>

                    <!-- Hidden on phones, where the button does the same job -->
                    <figure class="duotail-how-it-works-app-qr">
                        <img :src="androidQrCode"
                             alt="QR code for Duotail Mail on Google Play"
                             width="160"
                             height="160"
                             loading="lazy"/>
                        <figcaption>{{ app.qrCaption }}</figcaption>
                    </figure>
                </div>
            </article>
        </PageSectionContent>
    </PageSection>
</template>

<script setup>
import PageSection from "/src/vue/components/layout/PageSection.vue"
import PageSectionHeader from "/src/vue/components/layout/PageSectionHeader.vue"
import PageSectionContent from "/src/vue/components/layout/PageSectionContent.vue"
import ItemSystemFeature from "/src/vue/components/articles/items/ItemSystemFeature.vue"
import howItWorksData from "/src/data/how-it-works.json"
import androidQrCode from "/src/assets/mail-android-qr.png"

const props = defineProps({
    id: String
})

// "1. Get your inbox" becomes the badge "1" and the title "Get your inbox"
const steps = (howItWorksData.steps ?? []).map(step => {
    const [, badge, title] = step.title.match(/^(\d+)\.\s*(.+)$/) ?? [null, undefined, step.title]
    return {...step, badge, title}
})
const callout = howItWorksData.callout
const app = howItWorksData.app
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-how-it-works-callout {
    display: flex;
    align-items: flex-start;
    gap: 1rem;
    max-width: 860px;
    margin: 1.5rem auto 0;
    padding: 1.5rem 1.75rem;
    border: 1px solid $surface-border;
    border-radius: $surface-radius;
    background-color: $white;
    color: $light-7;

    i {
        color: $primary;
        font-size: 1.5rem;
        margin-top: 0.15rem;
    }
}

p.duotail-how-it-works-callout-title {
    font-weight: 700;
    color: $dark;
}

div.duotail-how-it-works-callout p {
    line-height: 1.65;

    &:not(.duotail-how-it-works-callout-title) {
        color: $light-7;
    }
}

div.duotail-how-it-works-app {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 2.5rem;
    max-width: 860px;
    margin: 1.5rem auto 0;
    padding: 1.5rem 1.75rem;
    border: 1px solid $surface-border;
    border-radius: $surface-radius;
    background-color: $white;
}

h3.duotail-how-it-works-app-title {
    margin-bottom: 0.6rem;
    font-size: 1.2rem;
    line-height: 1.3;
}

p.duotail-how-it-works-app-detail {
    margin-bottom: 1.25rem;
    color: $light-7;
    line-height: 1.65;
}

a.duotail-how-it-works-app-button {
    padding: 0.75rem 1.5rem;
    border-radius: $control-radius;
    font-weight: 600;
}

figure.duotail-how-it-works-app-qr {
    flex-shrink: 0;
    margin: 0;
    text-align: center;
    font-size: 0.9rem;
    color: $light-7;

    @include media-breakpoint-down(md) {
        display: none;
    }
}
</style>
