<template>
    <div ref="root"
         class="duotail-navbar-menu"
         :class="{collapsed: props.collapsed}"
         @keydown.esc="_onEscape"
         @focusout="_onFocusOut">
        <!-- Menu -->
        <ul class="duotail-navbar-links">
            <li v-for="entry in props.menu"
                :key="entry.id"
                class="duotail-navbar-entry">
                <template v-if="entry.children">
                    <!-- Desktop: opens a dropdown. Mobile: replaced by a plain group title -->
                    <button type="button"
                            class="duotail-nav-link duotail-nav-link-toggle"
                            :class="{active: _isActive(entry)}"
                            :data-menu="entry.id"
                            :aria-expanded="openMenu === entry.id"
                            :aria-controls="`duotail-nav-panel-${entry.id}`"
                            @click="_onToggle(entry.id)">
                        {{ entry.label }}
                        <i class="fa-solid fa-chevron-down"
                           aria-hidden="true"/>
                    </button>

                    <p class="duotail-nav-group-title">{{ entry.label }}</p>

                    <ul :id="`duotail-nav-panel-${entry.id}`"
                        class="duotail-nav-panel"
                        :class="{open: openMenu === entry.id}">
                        <li v-for="child in entry.children"
                            :key="child.label">
                            <NavItemLink :item="child"
                                         class="duotail-nav-panel-link"
                                         :class="{active: _isActive(child)}"
                                         @click="_onLinkClicked">
                                {{ child.label }}
                                <i v-if="child.url"
                                   class="fa-solid fa-arrow-up-right-from-square"
                                   aria-hidden="true"/>
                            </NavItemLink>
                        </li>
                    </ul>
                </template>

                <NavItemLink v-else
                             :item="entry"
                             class="duotail-nav-link"
                             :class="{active: _isActive(entry)}"
                             @click="_onLinkClicked"/>
            </li>
        </ul>

        <!-- Account actions -->
        <div class="duotail-navbar-actions">
            <NavItemLink v-for="action in props.actions"
                         :key="action.label"
                         :item="action"
                         :class="action.primary ? 'btn btn-primary duotail-nav-button' : 'duotail-nav-link'"
                         @click="_onLinkClicked"/>
        </div>
    </div>
</template>

<script setup>
import {onMounted, onUnmounted, ref} from "vue"
import NavItemLink from "/src/vue/components/nav/NavItemLink.vue"

const props = defineProps({
    menu: Array,
    actions: Array,
    activeSection: String,
    collapsed: Boolean
})
const emit = defineEmits(['linkClicked'])

const root = ref(null)
const openMenu = ref(null)

onMounted(() => {
    document.addEventListener('pointerdown', _onDocumentPointerDown)
})

onUnmounted(() => {
    document.removeEventListener('pointerdown', _onDocumentPointerDown)
})

const _isActive = (item) => {
    if(!props.activeSection)
        return false

    return item.children ?
        item.children.some(_isActive) :
        item.section === props.activeSection
}

const _onToggle = (id) => {
    openMenu.value = openMenu.value === id ? null : id
}

const _onLinkClicked = () => {
    openMenu.value = null
    emit('linkClicked')
}

const _onEscape = () => {
    if(!openMenu.value)
        return

    root.value.querySelector(`[data-menu="${openMenu.value}"]`)?.focus()
    openMenu.value = null
}

const _onFocusOut = (event) => {
    // relatedTarget is null when focus leaves the page or a non-focusable area is clicked
    const entry = event.target.closest('.duotail-navbar-entry')
    if(event.relatedTarget && !entry?.contains(event.relatedTarget))
        openMenu.value = null
}

const _onDocumentPointerDown = (event) => {
    if(!event.target.closest?.('.duotail-navbar-entry'))
        openMenu.value = null
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

div.duotail-navbar-menu {
    display: flex;
    align-items: center;
    flex-grow: 1;
    justify-content: space-between;
    margin-left: 2.5rem;

    @include media-breakpoint-down(lg) {
        flex-direction: column;
        align-items: stretch;
        justify-content: flex-start;
        width: 100%;
        margin: 0;
        padding: 0.5rem 0 1.5rem;
        max-height: calc(100vh - #{$navbar-height});
        max-height: calc(100dvh - #{$navbar-height});
        overflow-y: auto;

        &.collapsed {
            display: none;
        }
    }
}

ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

ul.duotail-navbar-links {
    display: flex;
    gap: 0.25rem;

    @include media-breakpoint-down(lg) {
        flex-direction: column;
    }
}

li.duotail-navbar-entry {
    position: relative;
}

.duotail-nav-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 0.85rem;
    border: 0;
    border-radius: $control-radius;
    background: transparent;
    color: $light-3;
    font-size: 0.95rem;
    font-weight: 500;
    line-height: 1.5;
    text-decoration: none;

    i {
        font-size: 0.65rem;
        transition: transform 0.2s;
    }

    &[aria-expanded="true"] i {
        transform: rotate(180deg);
    }

    &:hover, &[aria-expanded="true"] {
        color: $white;
        background-color: rgba($white, 0.08);
    }

    &.active {
        color: lighten($primary, 8%);
    }

    @include media-breakpoint-down(lg) {
        padding: 0.6rem 0;
    }
}

.duotail-nav-link-toggle {
    @include media-breakpoint-down(lg) {
        display: none;
    }
}

p.duotail-nav-group-title {
    display: none;
    margin: 0.75rem 0 0;
    font-size: 0.8rem;
    font-weight: 600;
    color: $light-5;

    @include media-breakpoint-down(lg) {
        display: block;
    }
}

ul.duotail-nav-panel {
    @include media-breakpoint-up(lg) {
        display: none;
        position: absolute;
        top: calc(100% + 0.5rem);
        left: 0;
        min-width: 230px;
        padding: 0.5rem;
        background-color: $white;
        border: 1px solid $surface-border;
        border-radius: $surface-radius;
        box-shadow: 0 12px 28px rgba($dark, 0.18);

        &.open {
            display: block;
        }
    }

    @include media-breakpoint-down(lg) {
        border-bottom: 1px solid rgba($white, 0.1);
        padding-bottom: 0.5rem;
    }
}

.duotail-nav-panel-link {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 0.55rem 0.75rem;
    border-radius: $control-radius;
    color: $dark;
    font-size: 0.95rem;
    font-weight: 500;
    text-decoration: none;

    i {
        font-size: 0.7rem;
        color: $light-6;
    }

    &:hover {
        color: $dark;
        background-color: $light-2;
    }

    &.active {
        color: $primary-text;
    }

    @include media-breakpoint-down(lg) {
        justify-content: flex-start;
        gap: 0.6rem;
        padding: 0.6rem 0;
        color: $light-2;

        &:hover {
            color: $white;
            background-color: transparent;
        }

        &.active {
            color: lighten($primary, 8%);
        }
    }
}

div.duotail-navbar-actions {
    display: flex;
    align-items: center;
    gap: 0.75rem;

    @include media-breakpoint-down(lg) {
        flex-direction: column;
        align-items: stretch;
        margin-top: 0.75rem;
    }
}

.duotail-nav-button {
    padding: 0.5rem 1.1rem;
    border-radius: $control-radius;
    font-size: 0.95rem;
    font-weight: 600;
    text-decoration: none;
}
</style>
