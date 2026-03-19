<template>
  <div>
    <!-- HEADER -->
    <v-app-bar
      :class="['brasa-header', { 'header-scrolled': isScrolled }]"
      :elevation="0"
      height="72"
    >
      <!-- Logo -->
      <div class="logo ml-6" @click="scrollToTop">
        <svg class="logo-icon" fill="none" viewBox="0 0 28 28" xmlns="http://www.w3.org/2000/svg">
          <path d="M14 3C14 3 7 9.5 7 16C7 19.866 10.134 23 14 23C17.866 23 21 19.866 21 16C21 9.5 14 3Z" stroke="#e8a04a" stroke-width="1.2" />
          <path d="M14 10C14 10 10.5 13.5 10.5 16.5C10.5 18.433 12.067 20 14 20C15.933 20 17.5 18.433 17.5 16.5C17.5 13.5 14 10 14 10Z" fill="#e8a04a" opacity="0.35" />
        </svg>
        <span class="logo-text">Brasa</span>
      </div>

      <v-spacer />

      <!-- Desktop Nav -->
      <nav class="desktop-nav mr-4">
        <a v-for="link in navLinks" :key="link.label" :href="link.href" class="nav-link">
          {{ link.label }}
        </a>
      </nav>

      <!-- Desktop Actions -->
      <div class="desktop-actions mr-6">
        <button class="btn-delivery mr-3">Pedir agora</button>
        <button class="btn-reserve">Reservar mesa</button>
      </div>

      <!-- Hamburger -->
      <v-app-bar-nav-icon
        class="hamburger mr-4"
        color="#f5ede0"
        @click="drawer = !drawer"
      />
    </v-app-bar>

    <!-- Mobile Drawer -->
    <Transition name="slide-down">
      <div v-if="drawer" class="mobile-menu">
        <nav class="drawer-nav">
          <a
            v-for="link in navLinks"
            :key="link.label"
            :href="link.href"
            class="drawer-link"
            @click="drawer = false"
          >
            {{ link.label }}
          </a>
        </nav>
        <div class="drawer-actions">
          <button class="btn-delivery w-full">Pedir agora</button>
          <button class="btn-reserve w-full">Reservar mesa</button>
        </div>
      </div>
    </Transition>

    <NossaHistoria />
    <Cardapio />
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import NossaHistoria from './NossaHistoria.vue'
import Cardapio from './Cardapio.vue'

const isScrolled = ref(false)
const drawer     = ref(false)

const navLinks = [
  { label: 'Cardápio',       href: '#menu' },
  { label: 'Nossa História', href: '#sobre' },
  { label: 'Delivery',       href: '#delivery' },
  { label: 'Contato',        href: '#contato' },
]

function scrollToTop () {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function onScroll () {
  isScrolled.value = window.scrollY > 20
}

onMounted  (() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;1,9..144,300&family=Outfit:wght@300;400;500&display=swap');

$amber:     #e8a04a;
$cream:     #f5ede0;
$cream-dim: rgba(245, 237, 224, 0.55);
$bg:        #0e0b08;
$border:    rgba(255, 200, 100, 0.12);

// ── HEADER ──
.brasa-header {
  background: transparent !important;
  transition: background 0.4s ease, border-color 0.4s ease, backdrop-filter 0.4s ease !important;

  &.header-scrolled {
    background: rgba(14, 11, 8, 0.96) !important;
    backdrop-filter: blur(16px);
    border-bottom: 1px solid $border !important;
  }
}

// ── LOGO ──
.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.logo-icon {
  width: 28px;
  height: 28px;
  flex-shrink: 0;
}

.logo-text {
  font-family: 'Fraunces', Georgia, serif;
  font-size: 1.45rem;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: $amber;
}

// ── DESKTOP NAV ──
.desktop-nav {
  display: flex;
  align-items: center;
  gap: 2.5rem;

  @media (max-width: 960px) { display: none; }
}

.nav-link {
  font-family: 'Outfit', sans-serif;
  font-size: 0.72rem;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: $cream-dim;
  text-decoration: none;
  position: relative;
  transition: color 0.3s;

  &::after {
    content: '';
    position: absolute;
    bottom: -3px; left: 0;
    width: 0; height: 1px;
    background: $amber;
    transition: width 0.3s ease;
  }

  &:hover { color: $cream; &::after { width: 100%; } }
}

// ── BUTTONS ──
.desktop-actions {
  display: flex;
  align-items: center;

  @media (max-width: 960px) { display: none; }
}

.btn-delivery {
  font-family: 'Outfit', sans-serif;
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 0.55rem 1.4rem;
  background: transparent;
  color: $amber;
  border: 1px solid rgba(232, 160, 74, 0.45);
  border-radius: 2px;
  cursor: pointer;
  transition: background 0.3s, border-color 0.3s;

  &:hover {
    background: rgba(232, 160, 74, 0.08);
    border-color: $amber;
  }
}

.btn-reserve {
  font-family: 'Outfit', sans-serif;
  font-size: 0.7rem;
  font-weight: 500;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 0.6rem 1.6rem;
  background: $amber;
  color: $bg;
  border: none;
  border-radius: 2px;
  cursor: pointer;
  transition: opacity 0.3s;

  &:hover { opacity: 0.85; }
}

.w-full { width: 100%; }

// ── HAMBURGER ──
.hamburger {
  display: none !important;

  @media (max-width: 960px) { display: flex !important; }
}

// ── MOBILE MENU ──
.mobile-menu {
  position: fixed;
  top: 72px;
  left: 0; right: 0;
  z-index: 99;
  background: rgba(14, 11, 8, 0.98);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid $border;
  padding: 1.5rem 2rem 2rem;
}

// ── NAV DO DRAWER ──
.drawer-nav {
  display: flex;
  flex-direction: column;

  a {
    font-family: 'Outfit', sans-serif;
    font-size: 0.8rem;
    font-weight: 400;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: $cream-dim;
    text-decoration: none;
    padding: 1rem 0;
    border-bottom: 1px solid $border;
    transition: color 0.3s;

    &:last-child { border-bottom: none; }
    &:hover { color: $cream; }
  }
}

.drawer-actions {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-top: 1.5rem;

  button { padding: 0.85rem; text-align: center; }
}
// ── TRANSIÇÃO ──
.slide-down-enter-active,
.slide-down-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>

<style>
html {
  scroll-behavior: smooth;
}</style>