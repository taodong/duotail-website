<template>
    <!-- Navigation -->
    <Navigation logo="/images/logo/logo-small.png"
                label="Duotail"/>

    <!-- Content Display -->
    <router-view/>

    <!-- Footer -->
    <Footer>
        <FooterBlock :darken="false"
                     :row="true">
            <FooterColumn title="Product"
                          :lgSize="4"
                          :links="productLinks"/>

            <FooterColumn title="Resources"
                          :lgSize="4"
                          :links="resourceLinks"/>

            <FooterColumn title="Contact us"
                          :lgSize="4"
                          :description="[
                              `For any support or suggestions, reach out to us at:`,
                              `Support:&nbsp;<a href='mailto:support@duotail.com'>support@duotail.com</a>`,
                              `Suggestions:&nbsp;<a href='mailto:contact@duotail.com'>contact@duotail.com</a>`
                          ]"/>
        </FooterBlock>

        <FooterBlock :darken="true"
                     :row="false">
            <div class="duotail-footer-legal">
                <FooterCopyright holder="Duotail, Inc."
                                 url="https://www.duotail.com"/>
                <router-link to="/terms-of-service">Terms of Service</router-link>
                <p class="duotail-footer-credits">
                    Based on Ryan Balieiro's
                    <a href="https://github.com/ryanbalieiro/vue-agency-landing-page-template/"
                       target="_blank"
                       rel="noopener">Foxy - Vue Agency Landing Page</a> template.
                    Logo designed by
                    <a href="https://www.artstation.com/massivewei"
                       target="_blank"
                       rel="noopener">Wei Chen</a>.
                </p>
            </div>
        </FooterBlock>
    </Footer>
</template>

<script setup>
import Navigation from "/src/vue/components/nav/Navigation.vue"
import Footer from "/src/vue/components/footer/Footer.vue"
import FooterBlock from "/src/vue/components/footer/FooterBlock.vue"
import FooterCopyright from "/src/vue/components/footer/FooterCopyright.vue"
import FooterColumn from "/src/vue/components/footer/FooterColumn.vue"
import navigation from "/src/data/navigation.json"

const _entry = (id) => navigation.menu.find(entry => entry.id === id)

const productLinks = [..._entry("product").children, _entry("pricing")]
const resourceLinks = _entry("resources").children
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-footer-legal {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem 1.5rem;
    font-size: 0.85rem;
}

p.duotail-footer-credits {
    margin: 0 0 0 auto;
    color: $light-5;

    @include media-breakpoint-down(lg) {
        margin-left: 0;
    }
}
</style>
