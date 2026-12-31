<template>
    <div class="duotail-hero-app">
        <!-- Hidden on phones, where the link does the same job -->
        <img class="duotail-hero-app-qr"
             :src="qrCode"
             alt="QR code for Duotail Mail on Google Play"
             width="120"
             height="120"/>

        <div>
            <p class="duotail-hero-app-title">{{ app.title }}</p>
            <p class="duotail-hero-app-detail">{{ app.detail }}</p>
            <a class="duotail-hero-app-link"
               :href="app.url"
               target="_blank"
               rel="noopener">
                <i class="fa-brands fa-google-play me-2"
                   aria-hidden="true"/>{{ app.link }}
            </a>
        </div>
    </div>
</template>

<script setup>
import app from "/src/data/android-app.json"
import qrCode from "/src/assets/mail-android-qr.png"
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-hero-app {
    display: flex;
    align-items: center;
    gap: 1.25rem;
    margin-top: 2rem;
}

img.duotail-hero-app-qr {
    flex-shrink: 0;
    border-radius: $control-radius;

    @include media-breakpoint-down(md) {
        display: none;
    }
}

p.duotail-hero-app-title {
    margin-bottom: 0.15rem;
    font-weight: 600;
    color: $white;
}

p.duotail-hero-app-detail {
    margin-bottom: 0.25rem;
    color: $light-4;
}

a.duotail-hero-app-link {
    display: inline-block;
    padding: 0.35rem 0;
    font-weight: 600;
    color: $white;
    text-decoration: underline;
    text-underline-offset: 0.25em;

    &:hover {
        color: $light-4;
    }
}
</style>
