<template>
    <!-- Decorative: the same message is in the hero text -->
    <div class="duotail-hero-inbox"
         aria-hidden="true">
        <div class="duotail-hero-inbox-header">
            <i class="fa-solid fa-at"/>
            <div>
                <span class="duotail-hero-inbox-label">Your shopping address</span>
                <span class="duotail-hero-inbox-address">a_happy.rhino_shopping@duotail.com</span>
            </div>
        </div>

        <div v-for="email in emails"
             :key="email.sender"
             class="duotail-hero-inbox-row"
             :class="{blocked: !email.allowed}">
            <div class="duotail-hero-inbox-text">
                <span class="duotail-hero-inbox-sender">{{ email.sender }}</span>
                <span class="duotail-hero-inbox-subject">{{ email.subject }}</span>
            </div>
            <span class="duotail-hero-inbox-status">
                <i :class="email.allowed ? 'fa-solid fa-check' : 'fa-solid fa-xmark'"/>
                {{ email.allowed ? "Allowed" : "Turned away" }}
            </span>
        </div>
    </div>
</template>

<script setup>
const emails = [
    {sender: "Online store", subject: "Your order has shipped", allowed: true},
    {sender: "Unknown sender", subject: "You have won a prize", allowed: false},
    {sender: "Delivery service", subject: "Your parcel arrives Thursday", allowed: true},
    {sender: "Unknown mailing list", subject: "Last chance to save 70%", allowed: false}
]
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-hero-inbox {
    max-width: 520px;
    margin-left: auto;
    overflow: hidden;
    border-radius: $surface-radius;
    background-color: $white;
    color: $dark;
    font-size: 0.95rem;

    @include media-breakpoint-down(lg) {
        margin-left: 0;
    }

    @include media-breakpoint-down(sm) {
        font-size: 0.85rem;
    }
}

div.duotail-hero-inbox-header {
    display: flex;
    align-items: center;
    gap: 0.85rem;
    padding: 1.1rem 1.25rem;
    background-color: lighten($primary, 38%);

    > i {
        color: $primary;
        font-size: 1.35rem;
    }

    > div {
        min-width: 0;
    }
}

.duotail-hero-inbox-label, .duotail-hero-inbox-sender {
    display: block;
}

.duotail-hero-inbox-label {
    color: $light-7;
    font-size: 0.85em;
}

.duotail-hero-inbox-address {
    font-weight: 600;
    overflow-wrap: anywhere;
}

div.duotail-hero-inbox-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 0.95rem 1.25rem;
    border-top: 1px solid $surface-border;
}

div.duotail-hero-inbox-text {
    min-width: 0;
}

.duotail-hero-inbox-sender {
    font-weight: 600;
}

.duotail-hero-inbox-subject {
    color: $light-7;
}

.duotail-hero-inbox-status {
    flex-shrink: 0;
    font-size: 0.9em;
    font-weight: 600;
    color: $primary-text;
}

div.duotail-hero-inbox-row.blocked {
    background-color: $light-1;

    .duotail-hero-inbox-sender, .duotail-hero-inbox-subject, .duotail-hero-inbox-status {
        color: $light-6;
    }

    .duotail-hero-inbox-subject {
        text-decoration: line-through;
    }
}
</style>
