<template>
  <div>
  <section class="cardapio" id="menu">

    <!-- Eyebrow -->
    <div class="cardapio-eyebrow reveal" ref="eyebrow">
      <span class="linha" />
      <span class="eyebrow-text">Cardápio</span>
      <span class="linha" />
    </div>

    <!-- Título -->
    <div class="cardapio-header reveal" ref="headerRef">
      <h2 class="cardapio-title">
        Cada prato,<br>
        <em>uma experiência.</em>
      </h2>
      <p class="cardapio-subtitle">
        Selecionamos os melhores cortes e ingredientes para compor<br>
        um menu que respeita a tradição e surpreende o paladar.
      </p>
    </div>

    <!-- Tabs de categoria -->
    <div class="tabs-wrap reveal" ref="tabsRef">
      <div class="tabs">
        <button
          v-for="cat in categorias"
          :key="cat.key"
          :class="['tab-btn', { 'tab-btn--active': activeTab === cat.key }]"
          @click="activeTab = cat.key"
        >
          <span class="tab-icon">{{ cat.icon }}</span>
          {{ cat.label }}
        </button>
      </div>
    </div>

    <!-- Grid de pratos -->
    <v-container class="pa-0 grid-container" fluid>
      <v-row class="pratos-row" no-gutters>
        <v-col
          v-for="(prato, i) in pratosFiltrados"
          :key="prato.id"
          class="pa-0"
          cols="12"
          sm="6"
          md="4"
        >
          <div
            class="prato-card"
            :class="{ 'prato-card--destaque': prato.destaque }"
            :style="{ transitionDelay: `${i * 0.08}s` }"
          >
            <div class="prato-img-wrap">
              <div class="prato-img" :style="{ backgroundImage: `url(${prato.img})` }" />
              <div class="prato-img-overlay" />
              <span v-if="prato.badge" class="prato-badge">{{ prato.badge }}</span>
            </div>
            <div class="prato-info">
              <div class="prato-top">
                <span class="prato-categoria">{{ prato.categoria }}</span>
                <span class="prato-preco">R$ {{ prato.preco }}</span>
              </div>
              <h3 class="prato-nome">{{ prato.nome }}</h3>
              <p class="prato-desc">{{ prato.desc }}</p>
              <div class="prato-bottom">
                <div class="prato-tags">
                  <span v-for="tag in prato.tags" :key="tag" class="tag">{{ tag }}</span>
                </div>
                <button class="btn-adicionar" aria-label="Adicionar ao pedido">
                  <svg fill="none" height="14" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="14">
                    <line x1="12" x2="12" y1="5" y2="19" /><line x1="5" x2="19" y1="12" y2="12" />
                  </svg>
                </button>
              </div>
            </div>
          </div>
        </v-col>
      </v-row>
    </v-container>

    <!-- CTA -->
    <div class="cardapio-cta reveal" ref="ctaRef">
      <p class="cta-hint">Prefere no conforto da sua casa?</p>
      <button class="btn-delivery-cta">
        <svg fill="none" height="15" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="15">
          <rect height="13" rx="2" width="20" x="2" y="7" /><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16" />
        </svg>
        Pedir via delivery
      </button>
      <button class="btn-cardapio-full">Ver cardápio completo →</button>
    </div>

  </section>

  <!-- ════════════════════════════════════════════
       SEÇÃO DELIVERY
  ════════════════════════════════════════════ -->
  <section class="delivery" id="delivery">

    <div class="cardapio-eyebrow reveal" ref="deliveryEyebrow">
      <span class="linha" />
      <span class="eyebrow-text">Delivery</span>
      <span class="linha" />
    </div>

    <v-container class="pa-0" fluid>
      <v-row class="delivery-row" no-gutters align="center">

        <v-col class="pa-0" cols="12" md="5">
          <div class="delivery-content reveal" ref="deliveryContent">
            <h2 class="delivery-title">
              O Brasa na sua<br>
              <em>mesa em casa.</em>
            </h2>
            <div class="delivery-divider" />
            <p class="delivery-lead">
              Cada prato sai da nossa cozinha e chega até você
              com o mesmo cuidado de quando servimos no salão.
            </p>
            <p class="delivery-body">
              Embalagens que preservam temperatura, tempo de entrega
              monitorado e rastreamento em tempo real. Porque a experiência
              Brasa não termina na porta do restaurante.
            </p>

            <ul class="delivery-beneficios">
              <li v-for="b in beneficios" :key="b.label" class="beneficio-item">
                <div class="beneficio-text">
                  <span class="beneficio-label">{{ b.label }}</span>
                  <span class="beneficio-desc">{{ b.desc }}</span>
                </div>
              </li>
            </ul>

            <p class="apps-hint">Disponível em</p>
            <div class="apps-row">
              <button v-for="app in apps" :key="app.name" class="app-btn">
                <div class="app-logo-wrap" :style="{ background: app.bg }">
                  <img :src="app.logo" :alt="app.name" class="app-logo" />
                </div>
                <div class="app-info">
                  <span class="app-sub">Disponível no</span>
                  <span class="app-name">{{ app.name }}</span>
                </div>
              </button>
            </div>
          </div>
        </v-col>

        <v-col class="pa-0" cols="12" md="7">
          <div class="delivery-img-wrap reveal" ref="deliveryImg">
            <div class="delivery-img" />
            <div class="delivery-img-overlay" />
            <div class="float-card float-card--top">
              <div>
                <span class="float-label">Tempo médio</span>
                <span class="float-value">38 min</span>
              </div>
            </div>
            <div class="float-card float-card--bottom">
              <div>
                <span class="float-label">Rastreamento</span>
                <span class="float-value">Tempo real</span>
              </div>
            </div>
          </div>
        </v-col>

      </v-row>
    </v-container>

  </section>

  <!-- ════════════════════════════════════════════
       FOOTER
  ════════════════════════════════════════════ -->
  <footer class="footer" id="contato">
    <div class="footer-top">
      <v-container class="pa-0" fluid>
        <v-row class="footer-row" no-gutters>

          <!-- Brand -->
          <v-col class="pa-0" cols="12" md="4">
            <div class="footer-brand">
              <div class="footer-logo">
                <svg fill="none" height="28" viewBox="0 0 28 28" width="28" xmlns="http://www.w3.org/2000/svg">
                  <path d="M14 3C14 3 7 9.5 7 16C7 19.866 10.134 23 14 23C17.866 23 21 19.866 21 16C21 9.5 14 3Z" stroke="#e8a04a" stroke-width="1.2" />
                  <path d="M14 10C14 10 10.5 13.5 10.5 16.5C10.5 18.433 12.067 20 14 20C15.933 20 17.5 18.433 17.5 16.5C17.5 13.5 14 10 14 10Z" fill="#e8a04a" opacity="0.35" />
                </svg>
                <span class="footer-logo-text">Brasa</span>
              </div>
              <p class="footer-tagline">
                Fogo, técnica e paixão.<br>
                <em>Desde 2009.</em>
              </p>
              <div class="footer-social">
                <a v-for="s in socials" :key="s.label" :aria-label="s.label" class="social-btn" href="#">
                  <span v-html="s.svg" />
                </a>
              </div>
            </div>
          </v-col>

          <!-- Navegação -->
          <v-col class="pa-0" cols="6" md="2">
            <div class="footer-col">
              <span class="footer-col-title">Navegação</span>
              <a v-for="link in footerNavLinks" :key="link.label" :href="link.href" class="footer-link">
                {{ link.label }}
              </a>
            </div>
          </v-col>

          <!-- Horários -->
          <v-col class="pa-0" cols="6" md="3">
            <div class="footer-col">
              <span class="footer-col-title">Horários</span>
              <div v-for="h in horarios" :key="h.dias" class="horario-item">
                <span class="horario-dias">{{ h.dias }}</span>
                <span class="horario-horas">{{ h.horas }}</span>
              </div>
            </div>
          </v-col>

          <!-- Contato -->
          <v-col class="pa-0" cols="12" md="3">
            <div class="footer-col">
              <span class="footer-col-title">Contato</span>
              <div v-for="c in contatos" :key="c.label" class="contato-item">
                <span class="contato-icon" v-html="c.svg" />
                <div class="contato-text">
                  <span class="contato-label">{{ c.label }}</span>
                  <a :href="c.href" class="contato-valor">{{ c.valor }}</a>
                </div>
              </div>
            </div>
          </v-col>

        </v-row>
      </v-container>
    </div>

    <div class="footer-bottom">
      <span class="footer-copy">2026 Brasa Restaurante.</span>
      <div class="footer-bottom-links">
        <a href="#" class="footer-bottom-link">Privacidade</a>
        <span class="footer-sep">·</span>
        <a href="#" class="footer-bottom-link">Termos</a>
      </div>
    </div>
  </footer>

  </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

// ── Refs de animação ──
const eyebrow         = ref(null)
const headerRef       = ref(null)
const tabsRef         = ref(null)
const ctaRef          = ref(null)
const deliveryEyebrow = ref(null)
const deliveryContent = ref(null)
const deliveryImg     = ref(null)

// ── Dados Delivery ──
const beneficios = [
  { label: 'Embalagem térmica', desc: 'Mantém a temperatura ideal até a sua porta.' },
  { label: 'Entrega expressa',  desc: 'Tempo médio de 38 minutos para sua região.' },
  { label: 'Rastreamento',      desc: 'Acompanhe seu pedido em tempo real.' },
]

const apps = [
  { name: 'iFood',     bg: '#ea1d2c', logo: 'https://cdn.simpleicons.org/ifood/white' },
  { name: 'Uber Eats', bg: '#06c167', logo: 'https://cdn.simpleicons.org/ubereats/white' },
]

// ── Dados Footer ──
const footerNavLinks = [
  { label: 'Cardápio',       href: '#menu' },
  { label: 'Nossa História', href: '#sobre' },
  { label: 'Delivery',       href: '#delivery' },
  { label: 'Contato',        href: '#contato' },
]

const horarios = [
  { dias: 'Seg — Sex', horas: '12h às 15h · 19h às 23h' },
  { dias: 'Sábado',    horas: '12h às 16h · 19h às 00h' },
  { dias: 'Domingo',   horas: '12h às 17h' },
]

const contatos = [
  {
    label: 'Telefone', valor: '(11) 99999-9999', href: 'tel:+5511999999999',
    svg: `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.41 2 2 0 0 1 3.6 1h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.6a16 16 0 0 0 6 6l.96-.96a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>`,
  },
  {
    label: 'E-mail', valor: 'contato@brasa.com.br', href: 'mailto:contato@brasa.com.br',
    svg: `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>`,
  },
  {
    label: 'Endereço', valor: 'R. Augusta, 1500 — São Paulo', href: 'https://maps.google.com',
    svg: `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>`,
  },
]

const socials = [
  {
    label: 'Instagram',
    svg: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>`,
  },
  {
    label: 'Facebook',
    svg: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>`,
  },
  {
    label: 'WhatsApp',
    svg: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>`,
  },
]

// ── Estado ──
const activeTab = ref('carnes')

// ── Categorias ──
const categorias = [
  { key: 'carnes',     label: 'Carnes',     icon: '🥩' },
  { key: 'entradas',   label: 'Entradas',   icon: '🫙' },
  { key: 'massas',     label: 'Massas',     icon: '🍝' },
  { key: 'sobremesas', label: 'Sobremesas', icon: '🍮' },
]

// ── Pratos ──
const pratos = [
  {
    id: 1, categoria: 'Carnes', key: 'carnes',
    nome: 'Picanha na Brasa',
    desc: 'Corte nobre grelhado na lenha, acompanhado de farofa artesanal e vinagrete da casa.',
    preco: '128,00', badge: 'Mais pedido', tags: ['Lenha', 'Para 2'], destaque: true,
    img: 'https://images.unsplash.com/photo-1558030006-450675393462?w=800&q=80',
  },
  {
    id: 2, categoria: 'Carnes', key: 'carnes',
    nome: 'Costela 12h',
    desc: 'Assada lentamente por 12 horas em baixa temperatura. Carne que se desfaz no garfo.',
    preco: '145,00', badge: 'Chef recomenda', tags: ['Slow cook', 'Sem glúten'], destaque: false,
    img: 'https://images.unsplash.com/photo-1544025162-d76694265947?w=800&q=80',
  },
  {
    id: 3, categoria: 'Carnes', key: 'carnes',
    nome: 'Medalhão Angus',
    desc: 'Medalhões de filé mignon Angus ao molho de vinho tinto com purê de batata trufado.',
    preco: '112,00', badge: null, tags: ['Angus', 'Vinho tinto'], destaque: false,
    img: 'https://images.unsplash.com/photo-1529692236671-f1f6cf9683ba?w=800&q=80',
  },
  {
    id: 4, categoria: 'Entradas', key: 'entradas',
    nome: 'Burrata da Casa',
    desc: 'Burrata fresca com tomate cereja confitado, azeite de ervas e focaccia artesanal.',
    preco: '52,00', badge: 'Novo', tags: ['Vegetariano', 'Sem carne'], destaque: true,
    img: 'https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=800&q=80',
  },
  {
    id: 5, categoria: 'Entradas', key: 'entradas',
    nome: 'Carpaccio de Wagyu',
    desc: 'Finas fatias de wagyu com alcaparras, parmesão curado e molho de mostarda Dijon.',
    preco: '78,00', badge: null, tags: ['Wagyu', 'Frio'], destaque: false,
    img: 'https://images.unsplash.com/photo-1565299585323-38d6b0865b47?w=800&q=80',
  },
  {
    id: 6, categoria: 'Entradas', key: 'entradas',
    nome: 'Caldo de Tutano',
    desc: 'Tutano assado na brasa com torradas rústicas, flor de sal e chimichurri defumado.',
    preco: '48,00', badge: null, tags: ['Brasa', 'Clássico'], destaque: false,
    img: 'https://images.unsplash.com/photo-1547592180-85f173990554?w=800&q=80',
  },
  {
    id: 7, categoria: 'Massas', key: 'massas',
    nome: 'Tagliatelle ao Ragù',
    desc: 'Massa fresca artesanal com ragù de costela bovina cozido por 6h em vinho Malbec.',
    preco: '72,00', badge: 'Favorito', tags: ['Massa fresca', 'Vinho'], destaque: false,
img:'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIAYsCSgMBEQACEQEDEQH/xAAcAAABBQEBAQAAAAAAAAAAAAAFAAECBAYDBwj/xAA/EAACAQMDAgUCBAQFAwMEAwABAgMABBEFEiExQQYTIlFhFHEjMoGRFUKhsQdSwdHwJDPhFmJyNEOC8SVEU//EABoBAAIDAQEAAAAAAAAAAAAAAAABAgMEBQb/xAA0EQACAgEEAQMDAgYCAgIDAAAAAQIDEQQSITFBEyJRBTJhFIEjQnGRobHB8NHxM1IVQ+H/2gAMAwEAAhEDEQA/APcaAFQAqAFQAqAFQAqAFQAjQBXmkySqkfNQk/A0QRQBikkM64qYmI9KAGpDFQAu1ACoAegBUANQAsUtqDIqkIVADUDQxpANigBYowAqAGJoAgWpZAg0gHcUshg5tLRke05mbilkkonJp6i5E1A4Pc/NQcyarOTXnzUXYSVRza8/9xqt2k/RRA3vzVcr/gmqUML75qP6jA/QRIXpqP6oP05Nbw01qwenOi3vyKktURenOi3nuasWqRB6c6C7X4qxXxZB0Mmtyp6EVYrEyt1NHQS571NSRBxZMOMcimLBIMCODTEIrSERIoGINigCQbNAiYOaYCoAY0APSAlmmAqAHpoCQ6UARPWkAgaeQHHWmIlmmImj7TmkBYByM1IB6AFQAqAFQAqAFQAqAFQAqAFQAqAFQAqAFQAqAEelAHCeXHoU8nr8VFvA0co17Y4qK5GdgtTEx+1AETSGMKAHoAVAD0AKgBUwGoAegQ1ADGkMVACxQAqAImgRBmA71HIzi8tBLBxaY5x3qOQUTg82c5PSk2TUSu9zjqaTZYoleW9VPzOBWW3URh2zRXS5dI5Nc7uQc/rUFemWOnBVkuPvSdg1Apy3Z71XKZNQOBuifj9arcyxVocTn5NUSmWKtEllLdMiqZWFirOyM5HU1V6v5HsSJiRvc/tR6n5FtRMzMKkpsWxC+qIqSsYemiDX+0fm5qateBeghhqmwjJzmrI3yXYpadY6LK6opIwTWhXvwZ3p/kuw6h6Rnp71ohqMcMzy06yXIrtW6NWmNyZnlTgsJNnHPWp7itwOocHipKRBrBLGakRIkEUAOGxQBJWzQBMHNMBqBCoAfNCAkKYDg00A/WkBE8UALNAiQNSyIkMUAdY3wcGlnAHepAKgBUAKgBUAKgBUAKgBUAKgBUAKgBUAKgBUAc5ZAi/J6Ck2BWUEnJ5J6mq+yR3UVNIQ54pgMTQMWKQCoAVAhGmMagBUBkQoEPQA1Axs0gHx70AKgBjQMgzYpNgcneotjSOEknzSHgqyS4/bNQc0uyxQYLkvwZmRd3orlz12bnDHRvjpVsyNcXa8Fht49+K6LmlHdLgzKtuW2IA1DWGD+VECD3bH5RWG7WpRe18m6nRybTaOYnSa2URPuLHJY8EVx5yc37jpRr9N4LcG9IPWWwfyn3NX0OcX+Cm5J9Fea5+a3ZyUbcFKWdiT14qEpElEiju3RSQOvFUTmiyMMl/T0NznDcDqMVkvt2InOOzsIkeSMAIBXO3uT7ILkgk8e5i8gX4o9NvwPa/BJbu1A5lI/Wj0Z/AnXMkt5C3COh+4oddsfAnXJEy6n/IRUfcvLFhleQoOTbI4+BU4Snn7iaT+TliwkO2SF4iepzitO+1L5JfxF08kDp0bnbaXxHsHGacdZKPDRFzf8yOken38OA8qyqOwNXfrM4I76n4Jzy3NuuTujHvir3e3HhijXCXRbtNUzs5B46itNWrkmsFFulXkLW96rjrXRhqFLs586Wi4kwI61pjJMzyhg6BgankgORQIjyDQBNWxQB1BBp5AVAhqAHoAkDTyA+aeRCPNIeSNIMiFMRMU0ImKeAOsT87T1pJgdqkAqAFQAqAFQAqAFQAqAFQAqAFQAqAFQBF3CKWboKWQKvMjbm/Qe1Q7JdHVVqSQskj0pgNQMakA4NAD4oDI1AhUwFQNiFAhGgBqAwKkMbB7cUAS57mgCJNGQObNUGySRydqhuJKJXlkxUJWJFsYMpySA7vV0ql25zyWqt/AIurq4Sf0pmPHB3VzLpahzylwbq4VqPPYHudTSO5JCYzwRVe2bu3NFyUdmEwNrOtNKojUkEnOB/vW+1769rK9NBK1MR1VZYGkj8tnK4ZPbjrXJ9KSnyuDrxhk42moxInlquWRQQOmalOqS5ZbKpy5CllqTXChxHsjLgke2PiiXHtM1lEYdPk73XkTyPIzbE/yg1GWpceEjOqZN8g4XDrckW0P4I4Jc9TSy5LdJ8mtUxjDkKw2lxdsdmzyyOm7gGq5WRg+SiU4wCdrpklumNw6c81z7rfUZmnfGZKeykdCVGSfmo1vaKNsUCLnTbzJxCxz7c10oXQwaoXV+WBbu01Fc/8ASS4+BWiNsH5NsLaf/sisP4hF/wD1J8f/ABNWZg/JY5VPyWoLi6XAaOQZOOlVSUGVyhW+i3HqN5FJtaKXA7gZquVNb7KXTW/JK8lv5lMnllo15zjBqdca4BCNceMnfT7hHUCdWD/5uhqnURl3Ertjh+0IHcgP0123HRWrNFRb9yM+M/ciMF9dKCLpFlUnpmrLKYtZgxypg/teCz9JaXYBsm8mbHK9iaVOplB7ZIocpx5nyiqs01tKYZvS6nkV0IW+RuCmtyClnqCngnn71tp1GOGYraQpFcBgMGunCxNGCVbRZR6sRSdeDTAiRQA6NjrQgOoOaeRYHxTAVIBA0hkwaeRYHqWRCxmlgCJHNJgODg0J4DBMGpiJA+1GALEbZHNCY2idMQqAFQAqAFQAqAFQAqAFQAqAFQA1AFSV/MfYPyg/uark+cEkdEXFNIWSfQVIBiaAQqQxUAKgB6BCxQAwpjHxQhCoAY0ANikMlQAxIFLIDEjFDYzmTmoZJJFaWTkgdqzWWc8F0YnAynB4B+1VbmW7Sq7luvFEYOXLZLroqyjapOOvfFQc6K03JoacpPANvVlkjKRug9j1xWG/6pRHEY8miup5zICJYvb3fmXjpPkcrisb1W55ib4RTiBb7w3dTzySRzxpGz8LzlRV8NfFLlckq4xiytJo95p9rKLcx8KcEnljUo6qE5LJrhNJYR20uKOGxDR7VuFA8zeQftULZNz/AATy+mXPIEdvJPb3Kf53GSST/pS7eWRUvdtaHZG8tDICUcZLDk1FpNjysvAntCsoCT7o8dSMYpx56GrMrlB/T42tGUOBhuA+eCaovp9Tvg59k1PoNQTbmAYkH2IrmTonXLMujHKPBbVcE89aguyp8iIGQe4p4WREJWQKS5App7iUU88GH1nV7p9QaCGULArbTtrpUURUM+Ts0UQjDMlyKdo5LV3MkxkQ+jB9OfmroPgkk1PbxgJaVZSzQSyyZCqMKPdqjbJKDkZb7VGSiuwpBEYRgjAPY1xp2y3dlEnuOkpQr64YyvuRUo22ZIJPwytLZ6fOnpDxk/5TWiGpxw0Wxsth+StHomyVWivAcf5hWhaqDJvVZXMQtFpxMkcnmoJB1IHWqWt3cuDLO/jGOCl4otpZJIJbdN2z0zEHkiroTj9qZZopqOVL9gVPILZl25wR3rYntZocNyLlnqAOMGtddriYbaQ3bXisBk10qrtyOfZVgIRSg4rSmZmdwQakIYrmgBKxBoA6hhTTFglQwGxSGOOKYiQNMMDg0ZEKgZE9aQElammJnQGpCJKSCKiMsKcj5qSESpgKgBUAKgBUAKgBUAKgBUAKgCvdSFcIv5m/pUWxohGvAqKXkZ1FTEImgBjSGQHm+ccqPLx171UvV9XGPaSaWPydR096tIiwKAFQIVACxTAVACNAIbvSGPQA2aQESc0sjRA4ApMkcpHwARzUJdcE0ijcNn1Fv/xrHaljdJ4NEH4SKt1cRxRZX0cdCa5eq+pVUx21LLL66pSlyBLnXobcEFgzD2rl+rqruJSwjfXo3IB33iiRoSyjCVfVo3nl5NtWiUXyApPEkocbZSF781sjoV3g0+jWuzl/F1wGWSQyZySzZH6VJad9E1CLE3iCWMA5znjrQtGmRlXWiSavJegZYEDBIz/SovSRr5KFjOIlOTWxBP5bodhUlsVatLujklvUHywhoUsNysybWCSIyllOM81Xd/CmsslbNyScR72eXS76C0kkjmhdQVYDaw7EMPf/AHqyVMXDch1NXKTaw0GYlGAG6EZrFnBTJhOGX6a1guFCsY5GG09McEipwbSjJ/JjlHfNx/B2trgTSzSmTaInyFx+ZeTxVd1btjJ5/oRlFwio4znyXl1a0bBMwx7ZrmOiTfRS9PNeDsuoWxHEq4+TUFVJdkfQn8FDVbqKSIhZlH/5VNQ54NFFck+UYLVZhEJigDs56g9K7emrcks+DqR6wF9K1CCSNEZN6kDcCe/vVUoShJ56Kram+UbTTgE05RndmUnkfFY9VZirj5OPcs3P+g99PFAhZjkAdqzKtOQ6oykDVAu4ndJDweF3YyPb71rqoi8pdl8m630IXStDsVSCpIwV9SY9/errKIvgW1xllsaATvxIVA9l5NZbKoxSJylFdBSwtLk7mK7R7scVR+ncuUv3Mttta4OssHkwylTuk2k8+9JKMJpEFPe0YgtPNHNFccyct7YrqtrJ2pRivtKNncOoFWPgzTi/IasdQIIBNX12YMllSaNBZ3wbGTXRpvzwc62nHQWhnDY9q2p5MjWC0GzUiImHFAEVJBoA7K1MCVMixjSGIUATFMQ9MBiKiMVAE1NSQmTBoA6Rtg80umB3qYhUAKgBUAKgBUAKgBUAKgCMjhFLMeAKTApoGd/Mfv8A2qvtkiwoqaEI02AxpDFQA9GAHHSgYqBCoAVMQj0oAagEIUhksUAKkBHIpNhgjSGVbiYIDnpVc5qKyy2MW+ge905LeUBtHc1xtR9SbyqV+5qjSl93YNuLku21Cc/zMT0rkJ3/AFCe2L/qa1FQWWVJbXefxXZ1b8o6ZrqU/R6ofc8i/UtfasFbUtHsry0aLy9jEYEi8EGt8dJVFe1YCvXXQlnOTJXHhOKEsZrmYoR6eMUtmw1//kJS6Rm9QsRC34RJwcZ96iptPkuWpTXJwgheUEKOnwabkkaK7lNcHC5LxEiQHHyKnHEuURslwXvDLwSXeSCQoIwKz6yMlANO1PoJXGix3qyzWs5jlK4EeM7ge2Kz16qUGotErql5Onh20uUtZIIJmUDczbegwPf71O7bZak0KKVUcsr+IbQ2Nxazi5Nyssau8oB2qew/bmtagtuEwp1DcnuWOQ3pV8L62R0bLflOPeuNfCVU+ei2W3PHQYu3eOOG1AJ2qWcphvUft8VZLiCiZKcSbsf/AFHRlaK1ic45IfA7jpVTykn8iTzJx+CMvh20voxc2krxF+isfT9gO1KVrgllDjrZ1S9OazgoSaNJbErMrDHAbPBqmd2GaVqYT5RSubIcg5+1W1XolvBslnHn1x/3rbG1+COS5ptpag8ylOf5jxWbUW2/BLc8YNbbTwwwY+rTGPcVyLFOb6MMoNyztBWqTreExtdbVTupwTWyrf24mimGxcI6aRp7LPDdW94LiBGG9ScFT2zmt8ccSwQ1Fy2uDjhmjjg/NcBgx3eoyDOfjPvwf2qU4PDkn/c5rs6gzvbybY8RgfFedttsjmLCUcvkuxln2mRs57GnGU5Yc5GeSS4idZF/DbgEhTjNaIxw0yCfJjLy8tLkBwwiJBU8f1roSsUsM7VVc48GbuoVtZQ8IZ4XXIPtWlpNF+3csjwybTnNQxgzyiFbG+KkDJ/erq7MGWyvJpNPvN6ZyeK6VF2Tn3U4DNtP5o4K7gMnmtufBjcWi2pyKkiAzChgMrYNAHYHNMCdMQxFIBwaYEqBD4zTYDEVEaEDQJkgakgJ0NAixE2RREGTqQhUAKgBUAKgBUAKgBUAUrtvMcRjkDk/eq5vwNHRB0zTSGdKkIjSGIUAORQAhQA9ACxQAqYhUgEaAGFAyQoARoEQLAdSKi2SRzaRRyj1W5LwTUc9lR71C5UA7x+Ye1ZJ6yMZNeS1UvGSldSpuZmYk/PSuVq7VN5m3/waa4PpAW/1lYn8iNRlv8vNYluu/hqOIm2GnWN0mU9Ndrpp5pXCxRMBk9zXTojsi1HhIL4LCXbZduL5bx18rHkrxGo7j3rdG6NiRkdMq28nN7t4B6oiyfHb5pTuUFyJV7gPqDO+0NJvTsMdKx26xR4TybKtK32sA4aIJm3mB3yeAeBXNnrLG/g0+nXDyWP/AEzdzLgNDAn+XPNR/VxjzIJXQi+CNx4AS4ANxeOCR0jWrI/UnH7UVy1MZcYAZ8OS+HpHe1PnKT/P1q79fHVrFnDNOljGPKD2i6Rb31jem9u0twqZQmQLhsf1q/TRqnJub6JarU2Vyiq45z3xky8NrJbw7EuSsTNl416UO3c8tcnQ2p8jXlg15ZyCIgqrBsnp07VOu9QltZksq3SI6bFNZWwmij53ckd2+aVzja9r6JxrUeArFq02x3LJCWGCeP1NZlSoSzEm6YyXKDK6lG1taW0SkDdgTOcDnr+lQW6eIPjBmenanKx/2JwxyhpEgmBB/lznP2qiSzw10JtYTaLkRjIxJcqpCZIlO3n2pwqrm+WkZ5NrpA6WSG4ZhCGZgPzKOKz7JQeV0a0pR+4HXWn3bW31MUTPH09PJrdS1ITnXuxnkzkt9sfaScjrW/0U0Nyx0cG1aQHIY4HbPWpKhEfWClrdwykSy4BCZPIxWeyqSWIl0eXlHXRru+Fx5MUbMr8R5HIHvUb6apcrslPY1mZqdCvrqQPaTybEVjuMvB3H4/T+tVYeFXnETFqa601ZFZYfsS1vD5crLvHbqRXL1lGxbzFYt7ygnDOjHJ6e9YYWx35kZpQeCvqmt2WnxhriZcEcDPNbIN3YjCOR06Wyx8IxsAsL0PImPMLlgg6AVuSdccS7O0/UhiINvYYo4FjaUszkekPjYfkVqi1jci2Dk2c/LNtAvmp5YzlWY/mHxVe7e+AlFTOiuvBQ5FPoySj4CNleNGcZGDxV1du0yWVZD9jdjduyN3c106bcnPuqDltOHHUVsTyY5Rwy8jbhip5IEWXvQA6N70JgdlOaYEqBDUASFMBwaBCPNA0RpAOpoTEdRUxE0O0j2pdDLAOakIegBUAKgBUAKgBUAcp5RHEz9+1JsCrApxluWPWq1ySLFWCHpANQMVAD0AKgBxQAqYhUAKkA9AxUAxqAQxNJjwcpnVVJboByark0llk4rLwjO3dwzrIquFjH83SvNav6lLc66TpVVJYyivc36QIJFcAtxu3fmrErZb9yTyXQocuGCNU8QvK7xwltpA7YFaLJ22ybb4+DXRooxSbMld6xcGRkjJ2jqdvStNMHCOcm2VFeMNF7QtZgMhilnlSDO5t4yCe9SVc0/c+CN1OY5iuQpBfw3MwmjmDAMVKHgHHf4FZ7PbPcyl1SjHDQVbbPCDGSFZeSTnH2rHfKUeU+GZoe1vJKCzt4kIPqPUk1mlfN5whSskzjPqDSTfT2aLknbliAB8k1oq0rvw5smqtsd0yzppaaXYIyZR+Yk4B+1Xx0Fdj2pdFNzUFnwd579badUnDiMts3Ad6pu0rrllPhEI1OccxLE0FndxDzAhDDjmqt1f8ARkI2W1vgo/8Ap3TXyrPkEcDdxUoWe7DmXfrbUBtT8HQLbvJaZyB0BzV9eps/m5NtH1OTklIEQmO1jihMfEangryGq15nJs2NObcky21lHf6fsgkCySE5BBDL/pUt6g92eSh2ShZ7uihJ4YnTasrYPseaP134LoauGMomNHlhdQXYgdB2FCvUuUif6mLXQUsrV45ASNwPvVFlsUjHZNNGhtLNXTM0an4IBrmxukp5T4MFtrT9rIT2trEWW3h8vPDFeAaslq89djhOb5kyE2gzPpkyQMZbZhlVBwytXUohN1erHlcf3F+rj6q38M8w1Lw9MjTM3mo6nmM9RW+vVriMkdBwU1mDMzNbzxSGN5Ym/Q10FOEllIxuNkXyy3ZzeW8fnpuCNnbnqBVdkdye0102eGem6VOJ4IisSAgEqv8Al+5Arz8o2KW3OQtjtefk6upv5J2nbyrhUzGowQcds1PO7O5keKklFZXksaas+oSqzzCKZh0xknFUTirOyFzjT0soPw6RLj8WZiprItJOXLRz56uPhFbWtGgnt2jEZ3FeCanGMqJKPP8AUs0+qkpcsxNlZTFJLaFwjq2SW6iujKam97OzKaWGwZPLJBfEXaZZfUpx1rQob4ewmpJ9Gl82y1bR3MsWx0X05Xp81n3KDXyjFKM4z4fDM3BIAMBs4rRJN8sXTwXI5MdDzVTWBNBKxuiDgmr6rcPky21Ggsbzgc10a7vBz7KQ7bTAqMmtkZJ8GSUMFwHIqwrIkYpASRqYHYc1IiPQMYGkBMUwHxQAiKAI9KiBIGpIR0qQjtC3Y0IZ1piFQAqAFQAqAGNAFG4cyzhR+VP71XJ5ZJI7IKaQEzUhDUhixQA/agBCgB6AFQA9MQ1ACpDwPQAiR3oYESaQI5SOFUknAHeoSeFknFZZmrzVxdvsgbMSnkjvXl/qH1KU36dfXn8nWp0mxZkuQFrd0DBIN4Xj8orBX93B0NNXz0Y66v5vNjRJtq54IHA/SurXWsNtHUUIpdFmwu5ZLlLe7dAkrhd2cYHvR6UZMrtjthuXaOOvw2FrqvkWl1I5EoBPBVsgYx+prTswmooz12zlHfNY4DWpaM3h9reS6+lWGYgGTcfwz8/+Kos09iaTkQo1UdTlQzlHIwQW/mXFvJtAywQ/zjuRVDhu9pcrHLEWXIdRT6aN5mMQ6ghe3vVE63LEWUSq5e3k4WviCK4d44FdwW9TkYJHyOlWOn0YOOCT02cSbOrtDd2rhfwmQkhyOCfY/HzSr5e1i98JZXIrfxOdOtBbmSNxKR6m5KDueK0UWXQThH+4rNAr578E11NdShE2yRXXI80jCv8A/Ee1LUSWMSEtO6ZYyVAuq+adspkg7BBgr8VinGiKXHJcnSlyDtXvtespwkLSIAOd65H7Vpp0+kf3rklGFVizEbSvG16koguliY9OODUrPpsIrdW8FL0tcnjyHkurLUpRl1SU/pWFxtq5QOE6447NJp2lxGXz1uPNYgEggdac5ev9sv2OZdqGo7XHBfu7NriPBCkgVms090uV4KK7lFmRuoJdOuTJLGzJngGtVM96x0zrwnG2HDCFrKk+Ai4fIBULkHNV3Uxs4XEvwZ5pw76DUcDRsyuQdvHpFZJad1TcZGJzUllEZ1XDYwelZbIeUSgy4kBtYQwm3I/TFdp6SekqUvUypf2RmdislhrkoahFa3cZW6jDDHXuKyvVLPJpq3wftZjvEHha3+mcwwrIuMqB1HzW6vUWRkm3wdGu9W8TMJHoqpc4kmQFQT5ZPPFdh3t15RbGqKs4PQ/DqHEQKNJGvLBevtXIgt92cZwLWPEXjsP29taT6jIWgKlQAu7riq7ubWlwjBKyyFaSYVFvZ2g891VdowD8VXXCMPdN5Mbsst9qZG3v1lO6NtyA8CqFq5Kb+Pgc6HHsLxpE68YKsMnvXp6aqJLh8NZMEnJM8z8QxXGlXr6jbIskDHGM/wB649UIWR4fGeD0+mtVkNkuzHav4gt78ZjjcTKfTkdK306WcHyy+MoxWEGNF1MS2P4yEv2DVj1FO2zgcsPDLdlokNxbSSRvtmB6HpVlc3PjJRbNKWAaQ0cnly+kin30GNp0ikZJPYVBr4JpJrDC9ldgYy4q6u5R+4yWaeT6QfsdRidgu/kdRWmGtq3rLMVmksUeg/BKGHXNdaE1JcHLlFx4ZYPIqwiQ/Kc0gOyNmmmBOmRHxSGOKAJZpgP2xQBEilgBLTQM6A1JESSnHNRYyyDmpIQ9MBUAKgBUAcbiXy4mb2ofCBFW3XjJ6nk1WiRZHFTEx6AwNSGOKAH60AICgB6AFTEKkAqAGoGPQByuEMibVcoc9RVN1bsjtTa/oSi8Mg7hV65qeRYM/wCKdV+m02RYzh5fQv61h19m2p4N2ir3WLJkvrfpLfYoxxzXkY1ucsnoPS3vLMlq+rGedokc4zya7Wn0qgstGlYgsIpuJXw7D0+44NaU49A5tk5raeS3Mlvh1HDup/bI7UQcV2OU/DKMvnRIJJeNowvvVq2v2oz2NvsIzeMjqcem22pQO30o2s5fPmdgSMe1F1EpLKM2mlCuclHjJrbvVLe4tPXGZkjXACYGSemK5KjNtRl34LVU4NvJwF8tmw84IHJAWPZk/t1NEYTb9vgslFSXAVntLaQqIZYJBKN63CrjDf5Wx0q+Vf8AEVblnJkhbLG5p8eCpBcq9rI7AJJCSsiOcd8cDFVbXGbi10XzS3peGDJdHt7th5UC4B3MUQ7zgcrnPQ/ara757diWWXO1weZP+5o9Ls7eJHk1JH3xSKEAbAjX/wCPf/apU114zYuTBqLZze2rphPw/Et215eTMMyy7Vxxx9qwXw9WTk2Z9VN17YLwjMeIteEl3PBBbIYo32Fu5xxmpV6VL3ZOpo9G1WpSfZXTRLK+sbmRIUU7VLyqwDDHIx7464rVVO5ZlnhEbZqFqz2CZ7a40qaOK9dXikGYbheA3x9xxVsoK2O6K/Y003qeUw3put3VkAVJcD3NcuzTqTyuH+CF2lhYa/R/E1rd7UlYLJ7d6hG6yh/xFlfPk42o+nzhzEMzQQXq84bNXzrq1Pug+f8AJihZOpnOztEsEZIIo8n+arqbLdNHbFJv58/uFljueZMqT2tz55lSXGeq44rmXxtlZmS7+C+FkNu1olGkW3N2rgdDtGQaVFGnfN2UsilKS+wcTCBCIjvjK4G45qXr/p3KEPdFr9g9Pe90uwTcT75fLzjPH61mrrVkjdCO1ZYCn1KSF39Y9PFaoUs1xqjjJntVEd7P9REoEij846gHrxXT0+6qO2fRpqishDR9R8qJUaJzMvpYYPPzVVkHGe9dMjdRv5ZstFD3L+bLFtckdD0FY5y9axVR7ORqUq1hMjrWtGPUWtoI/NSBcvyODz/pV19bnP2vCQ9Jpd1W6XDZ0sb62vQGjXypewHH9KxW1NPFn7P/AMhbTOvvo0FjKqwBJBgjgn4rt6HUQrqVdq5+V8eDmWwbllALUoYYUmMxEkcmVRSvQ++a5+mUaq5ZeeeDfTKUpxxweMXGlTtqMqqhCCQjLHANd2Ooiq05M6sYZeTWQ6Ldw2EPoXgZyG7VzbLU57vAOcH7S3pV00Ec4EbPhcMuOh7VFNxnx5CdPWWVb/ydQ09rqHcl5EcunYirIz2z58inCaePHgpIXWCKSdSvmDI3danKOeipZJr6vyMQarcV5Lo2uIW06FFYMzMT96nGmE+yi7UzfRsLC4BQDt2rt6dpRwcO+L3ZCsb5FasmVk2FAhlODQB3U5pkSVMBUhkhQA4p5AcmgMnM8UgJqc1JMidAabGjtE3GKSYjrUgFQAqAIlqYihdMXlWMdByarm/BJHeNQBiiKGdDUhDUsjFQA5oAQoAegBxTEKgBUAKkPAqAEaBnJz1zUWAOvJRHGTzUH7UTjyzznxRqXnalbQbuFJOK5GtbnFo7GigkwPrV0Y7ZmDclcCubpKsz5OyuImb0yIiUPIN7NyTXVulxhEIppZYXZ0fMSjJI61kSx7mDZQtb64sHm0+5mKW8p37QPzHjv1xx0rXPE4JxKotKWWUtQvrcQzxtIS4B2AVOquWUF98VBoz8O5mIB9R6D71vm0kciptywb3T4m0+2SFXYnPq3DqOOP8AnNcWdmZ7zrqGVhmivDpl5LbQwRfS3KnKyRLyMc8du3TFVwsnJpwWPn8iVNkISlLlFPSDN/EZ7O0ud9v5JlLqQCATg5Hvk1KdbklNd+Syxx9NOcec4SLGovPbzX0pX6mC5Kq6r/K2ABj3pWy3zz00GnUXCC6azj+gg09jYxnzTHI+AyqeRjpWdSabSJtRus5WSvHdy3MgQF5efUd5yPnNSUWuZFsqowjnoR1G80myZBIGAOHUHBHbOKj6KuljoXo1XTzgALeSyXQku+FnkG5/da2upKOI+EbIxwtq8Bu2lvtTvJI9NtvwIVChW469wO9VKj2Zb5MblVUv4j5ZoDdeHxZx6ffQW4njYBvPU5Eh9s1hsepSxCOPyc2Vd7m5xbw/gvtpGmX7KzRNE8gwrRnbuOP2NFSnJpSzz+Cv9TfSnzkGw+HYJL94zdMkaqcMOCG9qcLI7nCb/wC/BrnrZKtPbyX1XVtJRdu+7iHP/uxWKUa92U9r/HRnbov/AAwhoviuy1IvES6XEf54pFKsg/1rU5X0r+Mtyf8AMjBbpZRftQckdWi3oSVPtTtcZV7ovgzpNPDKT3ez1HcFPAJXiufGy1R3Y46/H/svVWWVLq4R0LA52/mKdqlGLvabRfXBxaAXnpJK8m/MeO46VP0dnRv2PbjBntVsLlFZ4phIF5O32roU2QT2s0RkpIMaNoDJpkb3PMs3rPx8Vk1upxbx0ZXqcSaQasdEhgfzCiknrmskrpTay+Cq3VyksIMB0srW4uWACRxk/ateji+ZpHPnmclHJktJjbUrG41O2GLaRiXbjLEcE+9bZaa1Qcp9I6ltsK5Rq8nGa3ksZFuImCK74Reefmqmk4cl0bFYnBoJajrMjXMFlITGkgVvNHG74qyS9qx1wZadIsSsXLXgsTAXMRh85vLkGF+DWe6NcK3KKIQ9j3JAXWfDeozRhrOWFwh3BcYJqOl1NSzldmuvWVqXuWCrbanfRGOyubRo5h0z71qcVj2PgvlRXNb0+CtcXd5p8pMqxrKwzk9RUlW8p+SajXYuClbvPO1xPFL06nHEhqc2lhPsszFcPov2kEV/ZgXORIe7HGPtVOXGeIsqs9r6B1xE1jP5ZcOD0YVdGW9Mz2RxyghYTJ5gEj4G0/vVlfDM1iyjQaddA7ea31z5MFsDSWkwdAa3xlk58kXQQamQGIx0oAnG1CYYOoqREekGRUDJKaAHpiGK5pDGXimmGDqpqXZEmhw2aiMsDpUkIemBFjihAcJHwCT0qXQirbDczSHuao7ZYXVFTQmI0xDUhkgOKAGoAegBUAxxTEKgBUAKkAqBkWNLIyvI2KQGf1658qBiTxVNrwi+qOWeQ6he79fjYnvtFc2cXKDOxp1honrAa4eKFT1PSs+mxGLkzrS6Jywm2t8Ip3Yx0pRmpy5ZBohYAqPOlU7m7GpWNPhCfPBV1m7tmjCP/wB0A4IGcVPT1zi8+CiSAU0EI2biMsOT7frW1Tlh4KZRjnLL1lpcb6jZvBM8lv1eSLgoQM45pSv21y3FXotzWODQWcN2LmNZpkZhLkuqdFB5JHTpXOlKrC8G9xmlhcsIW+o2VnqBaNx5cTeYGZQS2P5ce9KNcpNOLwWzjOdeH2w0sEAn+stbc25ZfMKOmwYPcY/eoSk1PEjKm3HZJ5x8FLWoYpEgufPP1IwZDjHU9cfrTlmHtfJdppNN4XBV1e4eeyBuJyYlAEkgXlcH2qvT82cl1VeyTUVycbDSLqztvqUlZfPj9OOSo+T9qtsvUukSldCT9OXgnPpg1OeWVJ1NzOPxvNAUbvcUlqOVlDjaqopNcLrBRj0OW5EdvGBHJuK5d8jI64+Kmr8S5LHfGKbLel/xzSb02g81SGDLJjKjHfd+tFk4/wDyQeGiqxae+tyf9jXzmyuPTeWMV2X/ADvMobcTWKGplCe6X/JylCxLEZYRdsrQRWC2xhV7RF3xoyEsp+5rdVbGUfc8/wCzNbPNm7z5OaWzWcqqi71PdR0zXD1laU+JZRd6inHngJiXeBvXjoARWffOS5X+DK4peSrd6Tp1wY5p0QTIch8cqa1UyjXF+79icb7FwUHu77TN306yXgLcIFOcfHvV9KUl7Xh9GlV13fd7QtaahFexgxfhyqfVE4xz8g1Z6kliuKxJf2f5Mk6HB57XyZrXpz50hTd6TgtGMAftSSy8s6ejitqX+wZDdeZCS7Agph/kCjlSwjXKtJ8HbR449QmhSIvkvh+4KjmlZHD5Kb5uEG2biSIx9Rtx0B4rm6mmxPMjiRmpMjjJG7j2rPteU5cEwZ4mubNtOOn3ryot1+EBEfWc/HtXc0Mdsd0l9vIUxlvzEyGlyLp9vPptjLIkROSAc5PvU7LLZrc3wztumLcZtchCwlNzaiK5jeVBk9MlT7/FRjlSwuiFyVct0Hg4eInlgWxzEJ4VfagwSx9PvV0FvzH8BpsZl8sJaRdi5uI1nHkGFgT5npJHsAaq9L+WZRqYbIZjzk6S3NzZ6lJEA7Ij44GQR2rM9PFpqPYowrsqTYR1m1W708XTxmOeMdWHbvRBTftawzNprPTs2ro841t3Ri34rhsbXdf+cV1KFF8JnYjLwE9J1KALAXIZR6ShA4/SqLISjJvHYWVOS9ocuow1mVgjjIcblbHIz2qCzGONpjrfu9zB+o2ss+nOY5LfcoBK7cHjrip1zw8MlNpsB2kwIBPWrpLkraDVhPtbrVtcsMzWRyarTLkHC5rpVTycy6GOQ5C+QK1IzNHbGaZEgBikB3Q5qaYmSzQIVIY4zmgCdDAegCJ4oAkpqSZE6DpTYHeI5WhATpgcmapYEUbt/QF/zGozfGBx7O0C4UYquJIsDpUxDGkNCFAD0ANQA9AD0AxUxCoAVIB6AGoA5uaiyRUuG9JpDRivGl0UtWxWXUS9ps06zI8ivZG+pEmdu1gc96zQ+1nQTw0aW3Cyata7sFHXj71zrcxplg6zfAR1rULGxG1wGl/y45rHpKLrXu8EE2ZG91ae5YiL8NO2OK7denjHvkTZTisrq8uPLtYnmmPUAdB8ntVkrYVxzJ4RTJGjtPDcUX4+pTR+ZxtiQ8A+xPeudPXym9tS4+SSry+ThPFfsQYbaZgvCKq4X96ujOr+Zk3JR6R206DUVSb6qRYd4xs3cL8nmoWyqaW1ZwSpct25ohdi3kguEztnjP4bHnIHUY/1q6G6PfkbcnLJe8O6sYrYW0inylQgnJ2jPb45rPqaXlzQ5VqXXYfk09L4Cf69fIhQCQScbl7Bf7VChqbe99FLulT7VDllMQx3ls2wi2iQZK8DcQSRk9+v9qj6snJ46LU3W03y2EdMneS3dYyXPlk7cg7cfzfb3qqEXnCRVqFtkm+Dhd2kl3aywi4jF3GhkjUJtD/5sHrx1/StVMYz4zyhwtVU1Pa8Phmf0q/u4UEUlvLJtOQSv5ffPwKV1EZPMWdG6uEnlMOyahKkSSSRgxD0qEPU/H7Vn9PPBiVMc4TLGlTzSSv9K65AyUYEEnnpTUGnw8MqvhGKW5GmguJEsy/UgY56g1y1O2EpZ5OdKuLngBQav5eo75m3gdQTw1baYKrEtuTdZpd1eIhGx1aZHKmRmUHAPSs98rliUWzNZpo4/Jcn1VYx5nU+5NUxstlLhlcdNngD2/iJGncSShWJwqg8Gt9alH3M1WaFqPCyVNbnmutTSS3kUNtG4oRn9astn6rzLku0tcK6mpIbTr2SN2huovWpDFeu4HqT2qKTTygurUkpQfDI6hDaBGb6dl3S7ljDY4AB25q2MXLpYZGFk+m/3CvhCzebzdUkCIZYwIkVSNo6jj3Iwf2qnVPLa+P9mHWWpJQRpmUMV3ysVBBI5/1rNZtnNb5trz3/AMmFZXSItb+cCIIyu3jLGrnp/wBTxVDjrLGp7PuZ594m87VvGmnQyW2yCxgeXeOd2cY57cit9l2NI3jHg6OngoLOSdhp9ruvLm5VyoHo2Ec9+fiqKpwlDEvBuuts9sYfuS8OX6WmqTed5wVo8BVXPJHGasqlCtuUxa2l21raUvGwllsrYQLIDEWmCg9B0zRpbE5vPTI0JJtv+hw8IrNOVuQWLk5kkl5AA4B/SjVRk7VGJddKMa8GgTUbQL5bed9Qr7VZSR5nOOajBxjHD7M3oWPlfaXdQ1VLPR2M6yM2PvgfB71RZF2ySzyUVadzt4YButSsdV0owWhYyk8qB0HzVm2VPaN0KrI2Zb4BQhiEjTeWsM4A9B9IFSlOTePBqi2v6Ghhuo5LOJblvLkjXHXJY9qMxkuOGjFOuUZvHTOdxeCRxGqK+FPmMwHIqDk5RJRpwssy80T217KpjMaMdyA9CPitUXmCZXJF23l2kUs4KpRyjS6ZcdK2UzMFsDT2cu5VrpQeUc2awwgvSrEVjMMUwHjbmkB2HSmIcUYBkgMGgBUgEDSzzgeB6kIdaaETFT8COkRw2PeorsbO9MRSlbPFWESoDvucDnFUTfJOK4CEQwtOIMn2qQIiaQxxQAqAHoAVAh6BsVAhUAPQAqAItQM4ucVEYOu3wDUWySR5948m/wCnx81i1HRv08eTzK4GTn2quJqkF9E1CINCspw8RIGfas+oqbTx5NmnuTW1lvVYI7uXeh3M3HHJqrTylXHDNmPaW9H8Is7iS+VkHURr1b7+1Uaj6lh7a1konNI08dnFaqIkRYVByVQf3Nc7MrXmTyRzlcF+SLS7SGKS3QPK/PqGSp/Wp3T9qVcuX3+DPB3WSe7pAC9lbMnmuxfcNpzxjvU6oR28rk6EVjGDP6iZJYWMDHcG/L8e9dKlKL5JbtoNtJpoJ2F0nEnQvwK0WRjJe0qjJ5yzceDfFmnW1idEv4Itm4gMduxs/wCf2+9aK7VCGJI5+r0c7LPUrlz/AN6L95PbPFbR2ir5akiQRx8bs8c9+K5dtkZYUfHfBdTCcXJz7/r+AdrltI8bmV4xHLlF8kbccccf860/Vw8l9DjjCB+hSXOkzTNqguvLkVVt5oYy3mNnHUduOtX+nCS3R4J6iXqYjHGfOS3PFNNIsnpSVS7FC/qHHTjuc/3rHCL5zwT3wisYyE4JIb7Tlgmtkt3hwSzIct78/Of61Y7cxUWjLOLqscoyzkq3GnbbU3NnkIijZz+T3O2hx8rouhf79k/JHThqEB8mJA7sMhiMe2f2yP3qGzMsxHfKmXMmazT45ZkaCTyUkb/7auG7DJyOM1knTOyxwys/9/ycm2cYvck8fJm/EVibWBpwFOD0HOKsohOK9x0tJqI2PArPUIAkcFyDtKjakPO2rdyeVLoc6J7nKBO6jjW0MltKZIupyOVrNJZeUhVye7E1yY++y7swcK2eMHvXQq4SWDo5wjjbaoYojFdDcuTlu5qdmmUnuiQz5NXZ6lZpYW93PPbsXQoqo+WQZxz7HrWaVM6vyY5QlObjFPH+wTretW0rPG8rT3CKESRejD7e9XQqnPEpF1VG38I9M0GFrTR7aKUkyhBvyc8/+Olc2dqacl23/g8/qZKdza6CGxW9Byp/NuqVenrl7JcPv9vJn3NA6/1Aafpl1dTO/wBOkbMWA54qOldnWfbJ4T8l0YKU0kuTzvwS11PBealdPJL5zlY1d/5ATx+5rR9RlCE4VRXC7Oqo4ikEbe2uXSRd58lyfSfas87oQ4NU5Q4+RoAtpcE7VMgbcA3Q+4pwsT5CSdkfwEL9l1LSjeBttwg6bRtOOx+a2tJr1PJjr/hW+n4Keh6gspitRCiSIMDIxz8ChZ7+TRqKNi3Zyidxp980MzO0cRicNFOzen5U/wBwanGC2bZcYIxvqUljnPaK02rrHphjvymTlcnnkD+tZVGcpbY8lvoRU8x6M9osszXk0trGEjccFuM4rVqUtiUnlmp4ceTQsIZLeVLoL9QFBOT1HasMZOLyujP7oyTj0DtNmkWSSIyopOV3k9F+DWmXt+3yX2JP3NF+ztknuFs2ysw5Zs8EVThrBTObjHcS1axW+cLuZTF6Y8c5/WrY2NNlEUsZfkoyWBtjtlfLj2qErXnDRP01JZiXLCXawAOQK1VTwYLImo0yb8tdSiZzboB6J8gYrajGdKYiOOaQHZOlNESeaYCFIZMUAPijACNMQ1ICQqaEdFOCKQ0WAeKYgXJLtBOegqb4ERslyCx6sao7ZZ0EU/LViIjmgaGpAOOlACoEKgB6YCoAVAD0AKkAqAINSJIrzHGc1FjwCrw8Gq5SSLoxyec+NTJKrBEZiD0AzWG6yLfZvpg1zg8+uFnRm3W0/wB/Kb/anFwf8y/uWNvwjjDHNPMscMUhkJwqhTk1ZKUYxy3wQW5vg9M8MeH4tNtkuL1vMuyATuPEfwP9683rddvk4x6X+TbFzS2hiS6G0LGwUDk4/tWBbslig12Rhjd284MNjEgfNTlOVcEOUkvaLUIhMvIw2O3aqoWvORVvaZ29jZSUUZH+ZjXUpkmjZuTQLiAE/lnBB61ufCIN5K1/dSmOe3SDgNsLOMjIq+rh5bJTimuDNGVre4EiZOwhs1u2qUcMwSm65B618TXNwyASrEsa5IJwHrFPRQimjRXqq5do0Ph/xShv7eLUAszq+xs84HQc9PaqnTslv/lCyuFkGq3hmxjeE6PLIrYJmZljxwvqJXBqmNqUJOL5b+DDJT9dL8A6wtp/4m63LHzLmLzQ6DjI7Y69KkqnZHk0XWwUPZ0mW5dqtdQQO8jryoC8gEcjnuBVFkY73FPkri20pS6KKah5OnqiRzCdm4JwU255yPkcf85ujOMal8l0qHO1vKwclWSeXck2YEwgEZAx77gapnJ5wkWLEFjHLCU8UVnFHPDcbnU/kRuP3qM61FJt5M0JSubg1wCtU8UbxNFNZtk8b26dO461ct0/c8cmmnQYxKMh9NmsTofmoyG4eTbtOCSB3PcVF17IZb5C/wBSWo2+C1penrfPIkbukLE5CvxWOy5xktvbI33ekk32Pe+FtInjeNWeOZQMFDwfvUoa7bBlMdTbw2soFXn+HKSSKbLWFSMjLLMnq/Qg4rox10EvGcEVrX/NElp3+GDGVXv9X/6ZlOEgjw275JJGKserjGuNjWNxXP6g08QX9yhqfhgad4osLUxkwSOpVich8HJOffjpVctS40zb7N1epVtLmnyj1hYysQQenAAyOtcmVTVag/HlHn3JOWSO5DcRq4284LZyGpxsqndBWLGPOex7ZbXgAeMtRt7SwW0EJmWdjGIxySD/ALda2px3bKuFHk2aGiVst0gPpUFtpujxWy8AdK5t9jtsc/J0HGTnx4Jx38e5YYcF2OAvcmqv09k30OVbXLAOvalDHA9ukcj3oysSKM4I65rq6LSyy3PwWRk1hrphLRNXiuore38maRmBMroeA3zxU5VtN7l18EL6Wveml8f0DsOlpII/I8hXkTd5j/mU/Aq2qpSituOfnwZJamSzuzhfBy1OWWad4tqlVIQqnfHf2zVV2ZzSX+CdEIxipGX8e6alzp8Mqq8dzB6PSOMe5FaNPaoT24Lacz3LIP8AD6C506ArIsUkA5Mn8xzzVOp9tjb8m5ScYLPOS3eTrJGSD+NkpIyrww7YqmqHPPRGUML8AS8juLNkB3LI67wpXqPet8FGfaJxuWPksaTfTGWK4NwsUkjEFSOVA4qu+uEU8Iaasi00GNWvZ7SK2SbgGTeCO4rNXByyiFUYZbRxkulnYMh4+TUPTafuJYUYne2cq3HerYvDObNcmh0yflRmt9MzBdE01nJuAx7V04PKObNYZdFWFYiKAHU0IDqKkIcUCZIUhj0wHoAakBIVNESXahgdQwxSGBrhs4A78VKTwhJZZftVwgFVJE2Wx0qwiMaQ0IdaAHoFgVACoAemAqAHFACoAVJgMTigDkzoOCwqDaXZNJszWq6lMsrKCAAcCvJfUNfqHY4xeEjr6bTxccsD3+qvBCXZ89+vSudVZbZPDkzbXp4yeMAnRdWlmufMSRWYk5VhW+1OtZ8mq/TxUdrQdXU9qnz40JxzuUVjU7P5Xkwfp03wyjNdRSHzfLjQ9tiAVCc5yeC+FO0FXt6IycvtVulW1UuXODXCBG3k3LtVs7jn3pzjh8jkkghZjZneTjtWe154M9nI15fRwKS7ZHQAcnNFWnlPGBRgZXVr6bazbcKw9PvXb01MVwW4QHsbnym2yBi7N1H9q3ThlZQZ+SE9zcQq4dTndkH++acYxeCO9oHPbXEsEkm9ED8c960KcYtIzWRlNMphfIXC+ohsg+9W7tzM2zYg1pv0d7q1rM8m0SkCXYMbGzj/AGrPPfGLRqhKP3JHrunRySWT2ZnjYRbmk8xcF8nIIx/zisEHOaeHjBmuahPdjv8AwAdPNxB4qW7u8rBGGWNmlPOeg9uOBTqtjHBruip07Imyt4ZZrm9nmSESshEbRZKsMdee/H2rWoqcpPHODkykoxhFN4z5Mrq1jDBEbrz3RGX0wRqC7N2HsBXOj6bxKXGTr0Wzl7Eufn8AvTklidrcW7ROTgRbt+M988ZJ98Uro5n8mqbi4KTYXlkhVwfIPlHH/c4PznFVNLPCM0Yt+eS48llqlg1m9soeVCBIMer5z1q79QowUHHkoUbKrd+7gBRaA9lPGTIAm4ZU8g1TK+WcS7Oh+rVkWjS2oAX/ALSwh16RHg1lvTttXGMnLl/XIMk1qxguoWu5JEt5PSpVfUj5xtYf1+1b6dDDcsv8lrrs2PauV/b9gilhcJeF9QeQ2oYBJIzw3JySMdOBUbtLGEt01lZ7SKfXjKvFX3fkO3MRiJSIM0apuz+9U6zRvfthnHZirmpfd2VWliuXiilQFgQyEjnPvWadqcPSxjOC5QcMyQbYBBke1dRx2x9vZhWWAL28xIVbGB7dq83OLtbkl+3wdKqr25MV4j1ZW1RiVaRYlCDYM4Jrs6fTSdKSeMnU00NtRk9U1rUpLgR25RQWwEHqY4rpUaOiKyyNlsnxBHCS01E3sMMl06TNslZkBPlE9j8gYrRmuEcpFS3zWGw3NIltPHNHN50sUpJkJwX4ORn9f6Vki5Ti0/JpjBN4ZtfCeo2stokzwIr3DMiMhA3sPcVKmGyXvWX4OdroScsJ9BVtOM5mM0kMM/m5y/XAPBAHbFSWm3Zc3hmdajbjCygS6yi9kKIkaRxBMHqx7kViskk1s4aNkdvppPnLLUjtf28MUoUkDaxP83tVWs1WYLjDIQj6MnJGd1Hw20L77NZBt5eJRnA9xUq73JYkuToUa2LWJ/3K2nobe4YLGWcDAz1U1Gdj7L7vfEp+MFbUH8/eAY1VQwOOPb5rdp78ywzPVTtWDvbQQrbxWsQjkklj3Nx0A5wD7ms7lNtvJZJ4fK6BfiaWVxFG5I3dAOgAq3R9NlWoajHESNhEQoqdsilZx2GYEIA4/WsqlyQkE7BysgGa1VyM1kTU6dJwOe1dSifBzbY+QwhzWsyjmgBh1oA7DpTESFADigCYpgLFMBmFIWB1NNMGiYpsRKoksgSL8SYDtmiwUQzAOKSG2dhUyIxpEkOKAHoDI1Ah6AFTAegQqBioAVICEhwuTSY0YjxPrb203lRPgngYria++SeInW0lKayytOjybGckts5zXmbbJKXJvg0uAff2TTxFc57Yp13bZZwaa7VFlfTrJNM8ye5l2oOnxWi253exLksutdvtiUtR1bzCHX0Rk7Yy3erqdK0sE661Bc9iuL5Yo1TP8tRro3SyRS5A1zqcYGJCGHfNdCvTtPKJNnPT9UJlCWwJXPQ9qldp045kLcpBy4uL11C26+UCPU45P6Vz66qov3ckfajjY6c0kgLFiScsc1O3UxgsIi5YQJ1uf/qWgQAhcDPcVu0sfYm+xJcBfw9olvfaYbxV/FGRk569Kp1N0o5SZROzE0gVq+mOshU8j7cVbp9QpLJcsMFiARRSwmNyxB2kNjHHOf6Vq35eRdIHi0SQIcrI6Akw9OKu3teODJOKbwytJFJGpKAxqeNpGRVimnwyvZJPg1+g3c8EsXlzzyegI8TZZiv83HtWC6G7Pg6UFFww1/7PR/qNKvbCSLTYhcxzRbXU8BO/PcH5zUJzrorfprPycr07ozXqvGGFbNGAhawXG1MSq3f4GajS5TcZafx2jNY+1Z+wCnijOpB5YI/p9+yXzTgqW9v71Tp61K1ykuPybtzVWE+fGAfqcM+m7rdI53EUSlZF67ScEgjv14q22qddmDRppQuW5vtnKK7j+mWYg+WeVG/lf/NZ05RmWyg87UdopY0g8xJlaFWH4jxqpIA+MVXfdlYS5IenLOH38eCjr2reaYLW2bEsjgAqM9T71KqtyW6S4RZRUq8thjXLuPRtKM0jSCMqRlTgrngEfOcVRpIqV0UvPJiivUk8eDy21ury5dZ7pnaLzPNzMpKu/cj3/tXfshGC/PRujKM8xj0epeEfEUuo3IyCBt/EUucAccisVTsquSk8r/vgwazSwVW5Gou70XNqxtp1B39SMAY7HNatRd6kG4S5z/rwcyupxn7kUNLc6hdSzIFXY/qXJJ5/tXJtqlqJKa8Pk1XL0IqL8oOXm76WQrkFVzwa13Vt1Sce0Ya/uSMdJLLJPcTS8KibioGCyjnNZKob1u8naSioqJxki0y5sXmvbOLyZGBBjJV2P3BzWmFihXlxX/IShcp7Yy5RjtQ0m+tNdhvrS18+BW9GTkgf+77e9XK+qVTjnBphiX3Bx4L6G5uI4TbmG7UFgU5D46569Kzu2MIKPYkoS9/lGS1aOPTbuON7YyzmTdvMpCyZ6f1zWypOabT4HKx9hHRPFAiit7LVLaF7W1nO/Ax5eSeS3sM1OdbeE+UVNJ7pweJHpTXWl3iQxWcreavpV1OVx1AYjt3xTtdMkkuH/wB7/BzIxui3J9DW6Lta7wu5U9cWPz9gwzzWeEe5+V4+SyUs+z58/wDBz0sREybywYHcoOBmuNfFSbz0W37lhIuX6OgWeIHcF4IPX/ehu2tqXhlNLjJ7WZ+HD3Tt9PHIZDl88E/7VYrNv38tnRkvbjOCrc2ZvN0NzbhY13CMIPUPuPmtUfGP8f8AJKNig8xZzsrAGRDBG6MB6Q3QcVTZNx7LJ2rHIJ8RaFdGX6zLOF4ZT2+1PSayCzBlcmp8o46dHvAGMVbfJroQVji9JHTFZYSyxMnENjDII9vmttbwUT5NBp0mMfaujTI59sQ/A2a6aeTBJYO9MRHvQB1WhCJUwJDrQBMU0BKnkCJpYAYdaQExVhElSwAH00b5C3aq5/cSj0GohgVNAydMiRJpEkSFACoEKgB6AHpgKgQqBipAI0AVb6QJCxY8AVBko9nkmrXUc+uxrM21A2Sc9a8/rMtyaO/pV7cBG58RRBljEfTjOa5D0s7eTZHTecnFtYdkZ1QAj8oz1NENMoy5ZYqE+AffXkupwHz3EbgEkKucnt963VwUZ7i1Vqn7TNSi9k2PdKoigfrnkYrevTXEeytzy8lfUtRlJ354PSp1VJcMi54QOtll1KbyYVaSXso/vV8mqll9FKlvNdomitbBUl/OBlsVyNVq1L7ei9YSNH5ISPgY4rkqx7ivOWTixDZyMeCoJx3pY3zSBvLPPVkN5dkR5LzSYUfJPFenwq4ZfhEmep2VtHYadDaRYJQDd259687dP1FnzkxZcptsGapApZtw5zgmiqUoywzVW+OAFNawLDMMgMFysmeM/Jrp0zbeCcnhGI09XN1JI4Y7gcHoP3rsWSW1JGWEW5ORrvD/AIbbVLbZdXKCNpCEiX85bHBz7c1jnclJKH3PwSnLby1x8muj0m28PPvEDJKiAM7ksW+etZrXZGW2xYwQhP11iL4O++O1jaS2KRuy52BelZpNY/LJbZT9s/BfW9NmY3uD6iMgqcA1OtQpcWih1epmKM9rN7dXs8txAXkhtXE7uw4j4+a0+62TklwaqYQqiovhvgV3rlxczQ+VcQnzEIWNXyVPXOfnIqu1yt9zCnTwrTWAfYwSXV6FkILAktlcDPsfes85YjwbZS2Q4NHL4chuLMSzy4MaZdB+UY5qzTQ3Q3p8nOWtcZ7cdmb0SwkGqCe4TdBkGILlQjf6io6i5Ohxj2bLpNJpGm8aSeXo7zJax3PlRF9jjI4+Ko0qzZDHHGDm6bjdlnkVt4ju44xbzOHseQkIUYiBOfSev716O2hTxntFtdqhLK8nTTdWurKcXNncOoDft9qhKvPHk15U4v4PRND8RLriXaRIyBkUMcYwR0OenPNc2+udakn0zM64w2y+GbTQIbS3sYZLcksQBJhsln7k04/p4xV0f6PBzNTKydjjIt3rgwOAxAPA96w6zUJ1trhMrqi9yMlrM8otPJSQIN/oI/NToubr2J8I7Gnrjv3NHKwtdOjtBHMJSIzuBDZyauU65Zc+/wADtldvzE7edYxtviWZnA/KWGP3Haop1ReVkh6d0lh4KkkMl99VKtwsMyxgoSOCTxUY4sbnNlrl6WI4ymYm80+/1oM97GPMtV2s0fB+TjPNdWnZXxXyh3KOOWZ+W2iWaeGCeSZR6t35VPtwev61rcnjJkisywajwx4jl0fTTbWgIk3sxPZwenXv2xWS6MnPfGWC9Uxs4mjbnxMs6+S7b8gATBdrZ/tWS/USkv8AuSEdDt9y/sd9MuZZvMkigwGYA56Dg5I+elUt2Tg8IV9cYPDYV0+9jJa1nwykd+oFc7TS2JxnHjz+P6GW+lpb4ge+j+hv5FUnbnKn3BqydXdeevJuql6taYQtil7h0m8q5X+Ydx7GjTTnGzEnh+DLbuq4ayiNpBcR3sEEkfUmQyewz0rddujFJrORzlB1uUX1xgM3dpE4JZFx06Vjlp4bvUaMVdslwjJazbGHUY9sarCVwm0Y5q+c89dHQqllFPGM561mTwzR2iTyGTy1bGxfatldmUkyqUfIRsSA2FOV7faujUzHYjRWb5FdWp8HNsLg6VYVjGhgTQ0IDoabEOKEBMdKAJUwGIpgR71ECYNTRElTAGaQmIlP71T2yXgLp0qxCJGmIhSJIkKAFTEKgB6AHoEKgBUDFSAZqQAnXmIsZSD0U1Cb4La/uPC9buC95IcmuT9zZ3K8qJQGoTJjkMB/mp+lFl8b3EO6fMpSNroOhmX0VhujnOzwba5vGSOpP5LQixdjIn5gxzyf7VZQt0fei3LxyA9Rku41Cy4OckkHjnnFa6owxwZpNmg07w5JrcMYgDJCQN8vb7D3NYrNX6LeeymycYLk1EejWGi2RisolVscyHlmPya4lmrs1NvvZCp5Y2mwjynlcfnPH2paifKii2b54LExVFxn7VTHLIRTYB8UX30ejloSPMbgZ+a6X0+n1LsvwTfHJnfAcBuNW84Mu2FcjfwNx+fiuv8AUX/C2rzggpZTN/8AXO9vG8oYxFc5yDk57d65k600o5IqpKXHZTu5pJFkMgdGUZBkXqfY+3FVQo9zcmXwhtxjkz12p1q5isIL0RqfxJJD2x0H3rqaaCg90iN7cYvBTubaCG7ks/O86UkKcLgn2qbk+/AReUjQ+FZ49FvbA3SO3LYQdSSTtx9s1CqcVd6mMpFWpjKypwjwaXVbw3c8z/UQKrAARHDbcexH+tV36hWSbl5M+mp2RSSb/IMgaC4kCXs05fHVBxz2z7VRDZJZecmyasgswXATaKNo3tJZceW2zbIcdD7/AOtXSrUXtkzIpy++K7KolumiurHStlwrA7xt7Hg4PSnCc4Nwr5RbKFeY2XcHDw74cV5vx2aGM8hByvzzVFbWpmot4/PglqtXsXsWQ9dWFlbTIseXO/GEGR261XdTCNiUXu5/YyQ1Fko5Z11+F7TTpkhR3V0ICKPg/vXRt0/oxynwUaaXqTWTHPPNbacHkQwzwjc2Qecf6VznCMpqHhnY4bfwaTTbu21rSxtlUOBgr1wSOnz96oadPsm8Y6OdNOqeccHmmrf4fPDNi0uxGrtgJIM7V5Oc13KfqnGLIk5UOz3QZVh8KaqqbT9NgZXcZMBh9sdKctdR3lmqCcIY8no0GZCsskcNqzIiOtuMBtvT/hrj6rVerN4fBTGCrjjth2zugIBsG0BsZJ6jtVUHtpz5yZbK258iur7ELRuACvJbNUWWysr9CS5QV0c7kZM6gh1xJbmBZIEO0K3Q5710NLXGqKydZ0N6dqD5LdqrX80kdkg2ZJVNwzj9aap9Sx7SmcvRgt75KFnLNqU8sTFrcQZQKcMcjqMj5qc4KDwy6ajVBS7yNDDeXPmBLdn8slGIHTHXNVOp54JynXHDb7Bms6jdRXE8GnxyTSxqBvTlQmBg8dMc10Ka1LlFMopQ3SPPjOsWoiW4jDHcC6nvXT2OVeEY9yrtyzaWjWMOoRXFvgwuQCSAdh6iuPYrHU0+0dGK3ZNlHLBfxm5kjjeVHTbKPSOO5rNCxtvcuTK4yq9qeFyXnEcd2qzFyXDF1U7VDA4BB71O5xokt/7/AIf/AIKIuUoPb4KRO3W4FQHaU6546nNYrVCcGl5NCf8AAbkd/Ecix3EasRwnNRqjJe1+COjWYsH2lzsm3o5H2qdle+OGaLIZWGa61nLWCSE5IbJ+BTr1GNNh9pnGsrxa0Tv7xVQKOc9ay6jUK3EAqpbeTO6pOJpIkXOA2Tk9KlVJcR8HQrrwmUJim/0ZxU7JR3cFkVxyRUZq6timX7I4NdOlmG1Ggsm4rr0s5tiCS9BWgoEwpgOlIDr1piQqQExTAnTAVAETSBjipoiyVMRU01cRiqYljCK9KsRBjGmNCpDHxQAqYh6AFQIegBUAKgYqQDPSYIA+ILu2FtLCZ037T6c1mtvqjw5I100WSeUjxLVrG48ue7CfhK+CTwce9cyNsN2z5OzGEtucAF2rUkVtmptoZ9a0yJIvTCh6kc8DFcydkNNY8nSrnGUEzjdWgsIQrSElenNW1W+q8rosTzwGPCXhX+JOt1qiSfRdQveQ/wC1Rt1VcHjn9jFqtRsWIdnokvl2ccaWdtH9OgwCDwvxWDUamuPuhDMfk50M2N75cmb1qVpJBFHwZGwAPmsFG1yc8cHToWI8lhVEUIi44GKzye6WSL55Bt7J+KqngZ5PtWqiHyXVrgoSQLeOMMu6I8iVMhVJ/NzXQo9vnBY0orlFC1hOmwSy2cabGkZyCuQ3OM49sVfOfqWKMn0OMYLwU31c3EE9vvCsR6Qo2hc/6A1etPtkmNuKeUiVt48uY7RLWS2N5csxXe/ULj279K1fp08tnNm696cePwAP41PZa159tEok3lvK27hyPbtVsKE4ZYW3+7Z/g0dqqSo2pzx7JZhwrnd5eT7/ADXPun7/AE49GquMnHLOdl5txfyxLNiSQ/hOG2kEEn0k1NRaS2hY4pcoM2+qW9tDCs9xEjRKEHmL685/MxHX/wAVVOvenhFXD76GutXisr97eCWK6gTP4gYYOR/L+/8ASoqhrJojH1o5lwwoksuuo0kmI5EX14AwT0Az396qscpN7vBW0tKsLkPeH7aeyEsa5KE9BVOlnf6ko1rjyYtZOFmJMr+ILm6itHFi7wuG5Dx9ffnpU5bYex5x4QaWEZT9yyX/AAVdx32mss4Y3CtmbIxuPYj9hxXY0ThKLiZfqNcqrE10WvFBuEtQtjlnUE4HO7HanroSklGJXo3FSzIwGoxXP1EizWrRSMBksTgjHb965brlD7uzs12Qf2vgz0GsXenILu0dWQEDaQfWtaJ6aq7iZZJKSwaG38UadqE4T8TcEBIK4APsM1z7dDbUsxIwhxwFVv4CpaLbwOMng1z5U2Z9w3W/JyF2HnUyHauP5Qc/erNiXjA9mFwXLa5jKnaS0oJ4zjjPWprTqXhtlFkXn4MzL4uFw7yFCtoshjXPJbHc1vf03HOfcTqUcYNLbNp2puBKqoRyQOorJKcoTzPpEZ+rUva8nafw/uaSWyuWjPcJxxTr1Dzvj0QWs422LJmbbbo97KVjkS2Y9h0YVrufrpOJ0Xm6tZfIUja6E4lRUti4JAlY5Y9QSP6ZpuDhFJvD8mVqprrOCcmo6iunvbvcZSQbWSGHli3b3x80V6meNkGkiD09Dlucef6nmGu6VcR3P/YdJp3LRxBcgLnjDZ59uldjT3R25TKbqt3MSpZrcpykjA/2PtinNwZZTC7HZovD/wDFp5jGbkso42uM9PasOpjT8cmmClH3SZsNEmnursKV2so2iNQcCuVbS3iMOwuUYV5DNkFS4YzRFnQEAk/l/SqfUjSts48mOzMora+ANrNzLfMZI412RkhcHk1bW1wpG7TVqvh+QdaSSqAWGee9XyimaJxRt9DlEkPktzuXkZrnRhJ3OCXDOHq44e5FbWpxZKTJhiOig5+1VR004WOLLKPcsgCFmlkaebnceg7VqnFRWPBrT4wWBsLcjC9qqW3dyDTEOtX19lci1anmujSzLYg/YnpXXoZzbQtF+WtiMjJGmAy9aiB2HSpIQqQElpgTpgPQBE0gEtNCZOpiONkuEX7VUibLgqxEGI0DQw60hslQIVMQqBioEPQAqAHFAEXbaM54pMYD1/WFs7NxE6iZhhQe1Y9Zc66249mzR0epYs9Hm91fySXS+a2WfjLfzV5xrfmcuz1cKYxj7R73S5JIRG0qtaufUx6Kcd6lBtYmiHqwlmLXJhNY042Ls0Uqyxltqnvmurp7t65Rhv00o8/J6Bo1qun6HBF6Q/lgt8mvN6qbt1EmW1ppKJDStDOqXv1d7xZwtkj/AP0PtW311TVx2Svv2LZDtmsh1XyzsiwoJ27R0C1iU7YQcovl/wCjBLS5+46Xqv8ATu69Ccj2FZW20pL7c+OhVY3YfZmom8yZ7qUkMrHH3rRY/wCVeTp4SioopNqgikdy2eoPHftV8NM2uix1rBRu9Uinm8q9uFj2J6cYG6tqpljdBZIKKi+yVvMBHJIskL/hkE5zuGOn3pOMlNcFs5xaBl7PM2mfT28gXy4xks3X7Vpqpj6u5lcnwHNA8PRJoiie2SS5nXLk9R3GPtWO3VznqNlfRnlLD5ZiNZ0aa0v5z9OybSNvlnOG+K7dV+VtZnnHL3InYxz2V3HdsiIyrn8deW+DmoSkmtqZJJPlhjTdbjmYq0CRNEAQoYbW9sf7Vknp9j3ZzkvU1KODQ6LpGm6jci+vLhUUBdwZSAJOoGf24q2hJPE3wZtRZOK2wXJsJrLTIbTGoQRFB6ZpWCnGB+Yj2P8ASuhtill9HMU7HLEXyCrnw/Y2lsqQiJ5+HdAvVvjPA+1c3URUV/Dlz/k6NGpslL3dFSCWHS9KV5njtxJJmPcT6uMqB3PTtXO9G22WEaLrFKxFzwfqjauhafzY5MF2XACfYVuhUlNrJn1lXpRTSWDSXNvA9nIkWCWGAchgT/w1N0QcMRf/ACYIWSU02Z1LaDwzezXdxcu7PGXiiTAUcc5J780qq40SW7l4N1lktXBRiuPk6W/i/TJUiW4njE0j5AnTO0e2enbNaYXvZul2ZrNLJSxHo6+KbqylhieOZPqzGXSIDcWGO1R1SjZDdHtC0u6MsPowWoeHEjgeTQ7xTOV/Ehcbcjp26dKqjZlr1DfCTMvFa3MtwisjRMwwFAIP3rS5xSyXqRHUo9b0+aKGCaUPIOm4H9OalV6M03JGS+dufYwjo8usC6SO6vCznIIABPTgDjk+1U2V6eTxGI4SuUfdI1x8J2cejGeK8L3cjjl2BYZPKsT16niocuO7P7IUNQ1Lbg4v/h9dSWqXBjWNJGzMY29QAOBhf61dGu1LL6FLW1bsIET6eI7O1vdClZ/KQrhEO4sOpPv7YxWdTU5OuaN0JYj7zTeDvGK3Mv0l0UaaTO1kX04x0P8AvXPu0n6dOda778/4M2o029bkGtTsYFuRcb9xm6Iy5APuKqacK04sVFsmtuOgWMTX7m5cyysCE55wMf8AMVXqJya3SNf2VrasIKXenJaRq8sgaRxuCr7d+ajdplRGO55b/wAGSq92SeFgy2oiC61y3jurZ5rdSFJDYCqT++MHtXQ009sd2ezZs/hNrss22jWVhLdaeYCQ77wcDK46D5FR1FsnZ7uCuMpOCmmdLe1tYLiRrbEcisCTjGD8596qdrxh9lstzXu8ge0vLiLW5QPxDI5yV5yc9RWi2Oa1LPKL9kXU89Gj8Q3y6Vpu3efqbngZOT8/8+awUVetdn4Mmlr9Wz8Iq+FFN9azK3QZH9OandV/FSX/AHBdrZenJMIfS281sHjIVlG3APtWNW2QswyjfNSwyxoshScIn/xFWWzlU1KPZVqY5jllvVtHlv5HlW4QFG/7ZHB/81crFFStnjd/syQvUEo44KT6Vcx7SIQem4A9qpnqK2+Vg0RuhjsH3EZglZGGCO1RcVnKNMZKSyiKhsBypwe9XwjLsjJ+C1b8GttRlsDlify/autQznWoNRflFb0YmdKYER+agDqOlAD0CJLQMmKkIegCJpAIU0DHqZAa1HoWqkTZaFWITEaBoiOtIGSoEKmAqBCoAegBUDF2oAoarcC3t2c9hUZvCySiss8e1TV59Q1+Ns5gjyp9XT5+a4mpm5wbZ39FVtawLUI2nhhATbsGVfdySfisNdvCidiDUW2RtprlPVOC8KkHZu4b7/NDS/lG9jXHZSu7e2e6tZBliJ8+XgYOelW12SUJLBGxN43Gqt4jeSpbDhceth2FcVJJubM1klCLYemAht/IgVRGq7Vx2qn9SnJprs58VmSkwdFZXRZVRA4J3DHetkZKedvZpnbWlywtdLNHpixAb2UZ496zZlJKEVx2ZK3GV25mN1G6a3jwWOW5b5Na6a/Vlk68I8ZM7NdLIxXJA3cnPSurGtxQTkwbNA1/fMs+GBO0bPzH9K0xl6cE0UP3dlH6S4spXXyn4PQjlRVvqRs5KUpRZqfDuhSMgubsEluQuf61ydbrUvZEvjLHZv8AQ9RTT5wrgPF06cisuh1f6e1SmuDHq9O7o8dlTxteWUMsF7aLl5JB5pKekN2Y8f8AOK6NtlN9u+l8+RaKFig67OjG+ItKudQMl3cSxxED0IinaD/7v/FTp1MN2MGl08YM0NPktpTIHYvDgh2TaCfj3/WtTsUuCCi0w9oWuzPGljcLvjLFiuMh+e4+Kz2V7Myi+GXKO7nz8l7W7+DVnt7C2+txGw80ui7eD+YANnjNS3NQ3ZFVTsbc0gq0F9ZXUtvHI04ljGJJQeOO3z81lnlS5LIyqsgpyWMfBY1GwMVuljqEDGRdsituwUb3Ug+xxR7tPN+XgoThe98Xwjv4ds30dmP1ClJucyk7d3Yn5pxukpp8IjqpRvio46+Oy4dRb67exQKWJAIyFbHBA+9Z4zUrnL/ufkr/AE/8P8krizk1uxWDUWdGjcS8qAXBHT4xW6rfZHNvayUymqJ5q/oZvStH0oa35TLIodpFjaJwxQ5xyPgd6nvT9r6LJb1FyXZoNQ0C3sofOv7wvCAW3KSpA9gOnfFVyolW8ynnIq9V6n2R5O0+l2xtVlhuQqiOMQQL/wBsEdMsOSM96vnCDSaZTG2xSaaKl9oEk1zPPBCBJjaxhYYAU9OfvmqZVWN4XRfXqYRilJnDxH4Mmk0xJbOUzTrls8ZH/wAR/wA61p9CUVuzkojq4yk4yWDE2sGrafb3TSokZWYebcOpyrcAKP2/c1GW19LhGmCTws9ml0PUriaKWdmSWW7lUmxjgBztJJOM9SMn9qqdkpT9NLhCnp4w564NlqGoNdWsawTTWe/cXcAHKgdhjrnH2q16pzguMGOvT7Jc8/8AkzmjQ3NpDcX6yRq8255Y/sOgGOn+1Y/Um36kXwdK5QbjXjoFeG9FaG7upmjYxTowjjQAMfUCcZ9uKnbJ2rDJ2zjGKUXyjSa9fG0t7W2kkVvMZmweSQuMj9yK59cbFXhNNGfTVxnNvGCvBbm9ktZdNaSeCFi0427ducd+/fir4UepDhtls7FXlWYTfQf0mzS6kM00LvHjaoc9vtV+i00ZSdk1ldHP1NrglGLwwfqCWVtqJuI5IVt3jBjQrliR2p2KqM8w6+DRTK2dW1rkFa3rVomtW12YpGhUkSIu1SVI6/offFKTqtnzE00aaz0JQT5IJpV5d2LXVpE0trcL+IxAVsZ5OMn+9ULT2PM4rgnLU1wl6c+Gi3Y6Xb2rxy7Ch/KN5yevFc3UXuxYSwRnfOSxnIE/xRgKLp0ikZVZM/0rpfS2svj4DQTeJBH/AA/iSPTZnDFmkbgnjjbS1NkFbjyLXSc9ufgm9lJLZXsVtIkdyz7kd84WsMLoxnFTXA5T90WEPBdvLcwfVTlFdMFkHPJrW9PG3Mk+I/5M+utUcRS7NZBaAlnB/MenuaVWid0t7f8AQ5U7ccE3tHaXBC7ccnNW2fTbZXOPGMEfWWDB+IplXUpQvReKwQrxJpfJ29On6aBi3LsoXccZ6Z4rQsrgnJeQhaPuPNaYIz2B2wP5a6dJz7Q7AcqK6ETC+zqKkRG70DOi9KAHob4AcVFPIYOgqaAemIiRSAQpoGPUyA9v/wBsVXEmWBU0JiNIERFA2SpiFQIVAx6BCoGKkAj0pgY//EG8NrpE20ncRtUD3rLqp7YGnSQc7DxWG+kg1WDcyqM7Gz89awOvdWzuws2TNFpWpFkktww81eOeeM1z7anB7l5OgnGwfUJfplWaZiqSA4Z8cnuKK65S6JJxXb6A9pqMFxqUMaAswkyMdK1WUyhU2yuV8J+2Pg9D02VYIfURuY815e5OXCM1scsImRWXjpWVJ5KFHDL2kSuY1YttVchT7jvXXohPcp5wsGTUJZwkC9U1eKW9+ls2IERG9/f4pziordVwvH/fg06fT4jmRmNch+rT8BWbBxwKt0T2SxI6MMpYZj3jLZViy+rBbH9q7SaXJCbLOgXz2t8jJCWOWBYj+tV6ivfDszxlzyFdb1KCZ4S6jcWyWB6j2rLp6JxTNPGDWQCGS0ja2cmORBtPvXEsUozakUJ+4HyQSqQFcjB9uKtjOLXKNKnF5yX47+GZTb3UYkUja4Axge9TpjKuSklwZ51Sj74vDKEsU8A228kV1A6sgEgKuPbkda2wsqTTwSbcl7uGjNajHLLsgu1likC7WKkbWPvW2LUHmILnkl4Q0xn1NggysSEue47VHXTfo5QSmoJZLV411pV889iyxsQY29OQQeuahpLsw5L3XC2KUgmuvfxnVY1lZg8jx7JD+WFicdB2zU5VznJNvszxpjp6morhZz+TQeKVu7fV40iJaM4bcRknPVc9xxmnrU67MPoy/T/SnS5PsrXNwzeZ+Gueh7jnoaxWvdyzRXWljkIaVYRalHk4VgMBwRkf+at0lMbOH2ZdTfKlhyS2c24S4g8yGKMoyuQxl9ua7G17fcujmbvdlPsyl99HYW5tLWOO2Utti87kBs7iM9R1OKxtxkmnwjoQ35Um8v8ABprPTItQs7eWd5bqLywEydoOP5iM8H4rRDTxuipPODHO+dUmlwwLpugajoWtQ2a3pm0yQ+ZGZB6lPQr9+ftRbRKucVB8GiWqrvqlOUfcaqfdaQ3LRhQmCyrt6tgntWppx3YOdFqckmzPeFBLPpCzpLFNulbYWTaYgcZ/XIrJVvdec+Tbq9itxjwZHXtXOka9NaWRaW2cYlX8yhurY/U1nlB5aUsHRoirK4ua5AmlapD/ABhrmFJI5iCqIi4II4544zzzRKqarxuwaLMNYayjZaZc3N9qcen3E0REQY/ht1X2+/IqiMLLJqCfBRdGuut2xXZYuNMFtfrHISob1BCchR7nHWoWVelPEn2QhqN9e7HRC0nitUeG8dfNR1WNt3GehI/53qlyTUovwSsg5tSh5KfjG2lgubdvOtPJlQASFSWUA5Kj7+/+1aY0xows54yQ0s98ZJJpmr89dItrb6e2jkNyxJ8obQoAyOO/fmulOaqinBZbOcoO+UtzxgHprBLu9o63PmeoRyHZ5T5z98Vkle4ZlHnPj4NK02UlJYx++UY3xLe6jr2qQSPFHDawHaYByCcnc36j+1FuqrlHns3abT+guHnJygtrSK4JurhY4c7cFslh81inbOXEF+5s3SjygyPFFvYD6OwMs8UQIUA4Q1FV6iL90/b8GZaJ3e+fDH0uW61Epf3EqjLemEE4ArPqIwgnHyTujGnNaX7nb/Ehc6TDGqgsx4YjJGPb71bof4dq/ojJoI7pSfwc/wDD5j/6dSRxyWfr96NXKK1Esronq8ymi+0hjaUhQWkyFU9q58kpvMukPGcfgPaVYJp9lujk3Oyhm46nvXU9OVVMroyy8HNvvdtmJeCzHfGMelgAa5FH1C2viLxkhKhSIyXj7JGRtzgZxVtGptum8SeRqlZWUec6jO0tw7MfUTk1uhHHZ2UlGKSOMDc1NrkjIL2UmGHpGAKvg0ZbOg/p/UfeujSYLQ9b/lroR6MMuzvipESPegDotAEjQAw61COU+STOi1NESVSEMaAGHWhAx6mQHg/IKriTO4qaIsRNJjQwoQyVAhUwHoEKkMVACoAZulMDz/8AxSjvBYRXFrF5kcbbpKx6uG+GDZorFXZlniGryx3F6WjXAbkD2qqiLjDk6N9ilLgL+G4m+pRgSOeSe+ay6uS2M3aTg4ePopYHtDLv8lixGWyC32qf0ucZxljvgzfVZvMPj/kG6HN5d9BIMlQ4ORWrUxzBoq0sz0eDV4Gn2F/LbjAbvXmJ6SSjlI6YTa4Z1ARsEH96yRgovLQKKyV9T1aewsXWKVw7AhFU4JNbNNF2zwuvIvSg3loFWbvZaePNdmcnczN3Jq62KtswlwaYwQQi1ttN02KR0V1nJUkDcyAnr+tShW3Jxj8Ga2pWS/oAdY1m3t9SAntdyGIELGAMnOe/bFbdLR7PcU3NpYQKvNZad/O0+GKyzgMkRyW75JPNanWvK4M+eO+SlcfxLUW+pluo8H0iMKFBH6VNOqCwkZ5ObfZpfB/iOx0HTp7bVNQk2yP6IvLLCHnu3sfisut0v6iDdff+x73CWZdG8thBdRwXULxzQSnKsjA7h3rgQ0llco+ov2L3duXtAOqZtbqR7aTgE7XHcfNaIKO9xXRtqm3FKQJufEyQmJZ5EHkx4RYk5Jz/AHrd+mdiWF0EtkM/kByaxLerJPl1BYhGY5J9+K0qhQeCMJqS9qwbf/C2CctezoUKNiPafzBgM5/Y0rFJtbEn2YtbJYWS1q1tDJeOhUqGJyzCuFCTUnhm2ib2GRe1+mv9/IUHnB4/autG3fAvk9yNLY67ezy/9JPiPOFD4kOeeOee9DnNP2/5Ms9PUl71/bgI7LqzW3+phLee2zLREsT2/WqfRsUU2uyG6uxva+vyafS9NFgylQAZOSAc881vp0fpTWezl3an1k/wHpIYzEQ4BBHNdbatvJztzzwea6npHm6vcXMW+4gVxN5JBJ44yf1FeenjdLZyejqtXpxjPjJr/DshS0jMBAhwD5IGSnvz75zxXU0cvb7Xx8HJ1i/iPcufkNMiO/5ju+D0ra9rf5MaySli3KQP0xxinKLwJPkz2vSz2Nn5dnalWlYYa3AUgg9/+dzWHUSnWsJdm3TQjZL3PozH0MurX94NRXy1jYfT3UUG3AIGUz3w2c/eubqrYwjGc+jows9NYhyyj4gvtD8LWgt1jT6mTnYigu/yxqqqi7UR7JRuk5b2Ya+8UaibwXWlRLahGyp2hjxgHr2+PY106NJXDDzlit1MnHY+iFl458QafJeOLqG5e7OWkuU8wpz/AC88D46VrdVUlyjJseeOilp99ez6rFeSzySS+aG9XI5PQDsPis9kK4w2pLB0aNzfLPQNdu/rdLjkciCTzASc4OeeP64z81zIS9z4Lq6/Tm0itbavdWBjaCdJJYQQPMdmDZ/lHPzU68qe5jsphPjB2stXe0ZGnVwuMuWIPr/mwR0Garn93tH+n3QwzO3t/dXlzPLbNKscrApErcDgD+uM/rWiNUONyWRqWxHTT9PlkjP1UTK4OfVyaqvuUXiJapZ5OvlfTyghfTUd7mjVCWUHfB05j1tbdjGFmB5cZx9vaoOMZL3dGX6jD+BuXaNH4vmtdsUE20ttxFz3+1U7VGW2PKSOb9PjPmSOFmq29gi+WIos+lR2FYNQ983jyXz90+C5o8JnaS4nKGMZ2bumKuqrz7WuEijU2bUow7ON14j2uyQS7YxwAO9RVl6WyDwiVehWE5LkHfxgM45Jqn9Mscmv9PwdZbuWWPcrlQOT809NSlZwVOuK4M3ctmVufvXTiiwe3VsbsHFPBBhm0RgqnBweMkVbCLxky2NJ4D9h1WuhSYLQ9bflroQ6MMuywOlSIjHrQBNKAJUCHFAElpQz5HLA9TEI0AMKAY9SIDwfkFQRNncVMTGNIaEKAJUxMVAhxQAhSGKgBUAMelMAfqVvHcwmNwDkEYNRksrA08M+evGWjx6ZrM6J6V271X9axP2vadSjE1l+Ctp2pR2k8UpBCcdKzW0uyLR06LIrAf8AEtlH4l0eFrZ182I5jPbp0Nc/R2vSX4muGS1WnV9fDMdb28lkqxSApIDziuvOas5XRTVS6o7WGr/1hD22jNZa+DRkt6Xrj2zRw3WXiHCv3A/1qi/RqxNx4ZJTww7YQ/xrVN7OVjgHp46/esc2tLS15ZZKexZSOWuQSCcQqfQeR8CjRTW3cXRn7Mg2y1OOFjDcxB7fJILDJ+xPtWydLfui+Sttp5LyaTBqcFuIZoknLYG0ZyG/lPxxUa75KWzBnt45ZlNVsl0q8uLUqiyxNtcE5KnOQa6K3PG4wylDuJRlXd5isGDE529gfcVYvaZ5vcsHFbO4kgaG4k8xUXjdVishFppFOyck1LlB3wz9ZpOkx3EDzQbsiZSCAwJ54P8AesWrlGyxwfJs0le2ro1eqx3F3bJLaZltpIVkLplsDODn9axxojS84N1VqfDfJkksfx5mLq4XPbNbN/CwOa8k/D8ltBqduZVW4USb2QkAZ/Xj96la3jJBLKaTPZ7G1iTF7CsTNK/qdAcAAAYIHxWH09uLOzn2WOfsZX1SKOdi0UQRQDyBwa42qnFyzXHC/wBmnTSlBYbAGpaeqWc1w4UhEL8Hpjmpae2TlFfJpVqT5B3hXX9HW2t7iYTC5tsmNY1LAA5/Njr967zq2P39ropulOz2wfD7Npe67pd/aWhW5eK6EyOkO0iQNz278Zq+yyNkE/Jz4U2VTeVxg0UN4hhDXKNHLt3bXHr29MkVq3pRzYuTFs5xF8FV9UtrywnkeZobeNtpkzg5B7Hv+lVesrYNvhFyplCaUVlmY1O5SCS3OmG4lE08bSzDIR1J4wTXOsqhH7c8s6dCck/UXS4X5NXHaNDf5t52SB0JdQe+fzfc10oVbJpwfDOVK1Sg1JchTYxuNwfgLjaR3+9asZkZs4Q08hCEhgpXu3ApSlwOK5M/qiSahexxxXci+TlmWMDGeOp+2eK5uot3y2ReZL+xupxXHc12K6cJBFZBiWC7R/7Tj+ornX4s26d8/wDf9E64vLs8GB1HRba/E0mpeYbpTtLSrlmGOB0wBUldKvrhLwdfhpJJYMpIkMd+kNxG0sLMQgjOScf19q31zbjuRRdWsnLWIrVWjkFqVSRt6rtUZB78VOMpS8kYQxwR0+yWWNbiNjGQx24/lxVdtrXDNajhZCtvYXNzcCa6eR8njef9KyW6iMY4iXxXlhXWdMmNmklujAR/n2+2PasukuzJ7iqdnhAQWF3eI0KylBjAUjClvYmtytrg8sjulLyA7+W+0q/tfqw1sr5wxwQQDgnHet9VcLYPbyY7rtsksHpfh2L+IaTFdzFGkkG7jjHxXntVFKcseDS7MNYOXiK2jjjjVFXIXcSKnCWGkjRpJtts4+CLU3mrNOwxHEuAxHVvap6mCklXnvn+xL6ldsqwvJLxhdiTxKJQV8u3iVF9gxqyO3Z7eMlf0+pqnnyEdI0271RYri6LpAMHacjdWKeIcIr1GorpzGPZ38daiNP0B4rb8N3IijK8fep6aEbb0scIyaSEpWbnyef20F3PaLJLdMrk8b2wAK6U3XGeEjsJyCVj58LRs34iZ9WazWKubawWPDiHnnZLVJJcZkyFROoA7mqaqfS978mJw3ScV4AN1cQK5MjgFgQuB3rQovBOFLk9oRsbpVaPlHXYVOR+1RU8PlEbdM8cBO0upWthCTiPcXVfbNXwnJxwc+2CTyHdPHK1upOfaHbb8tb49GKRYHSpEBj1oGTSgCVAhxQGDoOKYDUwEaAGHWgGPUiI9v8AkFQRJncVMTGNACFICVACFMB6QD0xCpAKgZE0ARZcggKOnU0AeQ/4w6P5sMF3CAZg2089RWa3EXlm3SJzeDzm20+A2wM7lh0wh7+9ZZWvdwdeqlOPIe8PWEUdtPNDcyRncF8tuePesOrtbklJGqitLhM5XNsk12/mrJcYX0rEec1bTLK4JahbSnLNHJBGyjGRxn9qmotNoozxklp0HmbpyCwU4XHc0rLMe0lWsvJ6D4bs006wzcECeT1Pn56CvN6653We3pBZmTwgd4kd7h43XAEfGR3rdoprGJF1KUEZ2RGuWSNPWQ49LcHFdFNRTZZJbh9fea1/GgiZY19DqrY2j3o0sd/DMt8tsTNWqvdzXMyBY0fhd2SAc8kn3roykoRUX2ctZk3JdGhtLKM28YZFLjBdW7f896wSm92S5RBWrWtwCYonjWQtg+rBUfFaaZxXMhSrnLiJrYbb/wDjEikO/EeCT1PFcl2L1tyN9ccYiy/4Xt3sNNMBumMbhmRQchFJ6CpamxztzH4IKvaUVI0m5dLO08xZ/SWb7+9W12N8tltkFJcgLVtFFpKXs1cgA+ce274/f+n3rVG9SWJFUO8o9PsdThtrFvJSVYpYFC7xlsjrn71zZauMZThDz/szy08pyTb5Rct7j660V8gRJhZRFjKj3A/rUMO6tOXS4aX+0Vzh6U2l34Lj6eyaXc+WyI2xmWVxkAY/2rdpdC4VvGM+M/BnlqU7E5dHkdnp66RCjxSZVj/Mcs3HYU52erhs3xW3gLaRHda5MzwqRGgG7AGSAenue3T3qCqx7Y9hKagss9DsfqNKs9sIluIjjYszYdpOm31dB0/auhUpwjxz/U5ljhZLnhnOXUoprQxapGVDFg2+MbUfHTuOPeqpaiKTjYThRJS3Vv8A8gvTIpLyCOCF0mRuHt2B2qPbd/X/APdYdOnu21vP9TdqJRi3Kaw/k0cUcml2jOxJjjIJVjnA9snrXTgrK4ts5kpRslgaz8QRSXKQgu0r9QEIC5Ge/UUK9qS/IS0/tZK71K3umls87Z1ydoBb4z6evUVKy1TzDyRrqcff4J6dp7QIL2WQmaVQZfR6TgHtiqqdM4RVknz5HdcpS2RXBkNd1i2/j9sv1McZCMNpHTuCR7Zrmp+tJ2R4SOvRS40OLXZoZ7qLUdLTy1R1dQrejgHHOK2XWKyrgwwrlXbyebSRxL4ha1tpXWF2G5Cv58HIBz0GScVQpyjS8HZwpwUpF7xHoNs2mPfGcQkN/wDeBy5/yjPfrUqN2NzKIWZsUcFHR7a2tIzmOJ3PIOckZFZtXZOSwjW4N9B63h87D8LiuXnHZCTUeCrq2v2ljqlvpN3HJKt0v4rQk7ogehx37/tXR+n6bdCV0ukZLMtpR7CWm6KNKLpb3YvrSX1gyL6l+9Gr1FEZLbLK+BQscobZJqSO93pmlT2x+pga6GzbseLOz2ohqaa45hJ5ZB+pOW14RZ0iG1SwVLWFY40JVVQ57VnubnFtrkLN0ZcsCa9IPIdNp39AuOlV0RkprJ0NMuU10GPDGlSW2nKFUhmGS3bPzRZGeos3dJdGLWahOZdFjp1g7XF4Y5ZscNgYp59Nbc5KPVuuSUFhEU1FrtiqZjto+r92PtWedjS2PySdGzl8sDatJpetXKwyyhktz+fdgfPHc10qY7FhPH5NVNdtEdyXZ594hkltbqeG3V3tF/7ZUdq6OlUbIqT7NUr3CPuRy0/WmjRN0knP82M7anZp1uyiyOphKK4L9pfMxUtG6BV9T1mnR+TStsonG/WKeVrhJXdi3sBuq2tyXDQlBJoP6dGYRBcyxny4179M1icvcyFr3ZiFIbhbm5aSNQFYkgDtWuEcps4962e002nr+WtlSOXYHLcemt0ejEzsOlSIjd6AOi0ASpgOKAJ0wFQAxoAYdaEBPFSIkbb8gqESTLAqaExGhiGpDHoAcUxD0DHFIBUCEaBkTQAxGQaAPM/8X7GWXS47uFiGt2yRngis18U/czVprdjPHG1MIkUUa4RTl071SqHltnR/U4SwaLw9qUVhceW0SyrIcgvyD8Gsd1bk93wb65vG35D2qE3KSXNjG0VvDDumkSIbc54GB81Gtucm14J42RxN5bMVfukMjRo5KdQTjjPatajl5M9kscBLw7rdtZr5VzGeW3Kw6Vk1ekssXtZKi5fazSLqyXEmRIGz2Fcz9E4LlG1bccCubgSjHBHvTqqcOhbSmLGa7LfRDMyIXznGAP8AWtkZc+4jOW3sG6noGtXMaIuJmI9UofGPcGraNXp4tyXBmurnL25C+h+FLhYlgkmhKuSREqkkfc96pnrI3SSh2V+mqo8hK60id8xCDmP0SPApYHB4zUN9jb46JL0orc32DJ9Ikh1GM3cDozn0u4I3AfFWSlOEMPgsi62sxYWeMxjy0CkKM7s1gec5CP5K+ky3VtO5+nkNo/qby1/5xWtRykydjjjCNTrmmS2Vnb3NmnmRyFUYDhk7g/PtWqemcEpp8HOr1Ksk4S7MZPHdGW6i1ORYJifNjORl098dR0+KhKGGmaYyXDRQufFcokS0SJlQcMW5yfcfGMVGvQRw5NlsZR3coO+E4b/UojJBefTMzbw2MgIuclvbnjB5wc1dCiO9YK9TdGPceDYW1y15Z3Udtf2988h/DhVhhQR0ySNw561at21xg8/g58obZJyi4mN1PS44dSghgDhWdVlMDB/UeOM/PJ/WqMZkos2rCrcvPg9B8NeGLXSsEs0ssfSTG0EnqfvW7T6WKsc2zlanVysjtwF5bNTdRzGNPQBsYE5HXPH7VqlH3JmWMsRwgVqlmFmkuzPJ5UIDGNkBXk89uc5xWC/Tpzc1ng2UXPGzHZHTfpLe6lkjt0hkkUbTyAVycEA9DUqXBNyx2F7tlFRcs4D2Y2hYrskI5wTwfaugsbcmFp5wyrLbWs+24eGPzox/KeR781TLY1ufZYpTXtzwWIJ4dhzsUg4PQUqrU1yKcXk46jOuBaRSRpPMD5e/kYHWi6ScfTi8N9f8kqoPO9rhHmXifSYvxb+5mMUMYJDrgF2HRR9zXFojJSku0egqvW1R8gW28RTW1rK0jMJJedrvkk46YHQVKVUnLCfBonCt8sB3mvXdxrDXUMjBnGxS2M4HTOPvWx0xUMMhHlbUaxLZr6OKe8kllcHG5QVTOOmP5RjNY5TfxwCxW8LslbaGkcRvpZn8nO3C8KD/AKVksnbKvMY8FjvzPYuwj5tqCRbzE4UcHkn3+BWecI4z0RUbP5kXIrOzM63phBnSPyw5GTjOf9ayWamzHpx4Rnba4C1qpiVwrbt4wcjoKy/qpxUkvKwZ7EpNN+CxaWwdvSpAHfHFXaaiy/nwVW2bSL2JYhrcmKdWHpHf5+a01wsbzHiafX/KBXeJ8o4tBaW8rXN8yvKTkhhxmpq2Sluny/gmp2TWyvhFW71u4ulaK2HloOhAx/Si3UzlHDeF+C6vRwh7pdlFbZmbfOzYPUnqaySta4NO9fykLy5KxizhYKzHA4qymtzkpS8jjDn1JAK70q5s7x/IHnrFJtbyz1PvXWfmL8cG2vUxsgm+MlWVLCWAx20brOCVkjwSCO5z2qxb4pc8i9Nt4fTBS6VB5MKRkbS27b3/AHqz9RLLJRqSCFxavDgRWblSu2Tc3I+1VRnl5kySeV2B7jS5VuXSNyuQHjRu4561t9VYTZTumnnJfY3iW9vaseZBklT7GqFXBy3+CFmo+OzR6VEQAMngVoSSRx5zcnlmw09eK01oxWhqEekVrXRkkdcUyJHvQB1XpQA9ADimBOmAqAGNIBh1poCVSIkLQ5QVXEky2KsQmM3SkIamMQoAlQIVAD0DHoEKkBE0DHWmIzvi7T/rdPng25Uoe9Uzy289FkD5s1i0FpqUkUnGw4FVwbxg2Yy8hLRIheX1rG82xixyAMngVj1EnXBySOnp2pySZqbiI6fbRxXSytayyFfzYGeo6Vz4TnYnKHB1NsOgf4psofp1htkhWXAKKp6irtFOxSzMz6ipSqeOzFCba5R+GB5z712HHPRxFZh4Z1ub+ZDGYpNrDuKjGmLzuLLNTYsbWanw9Pd6uwhWNwFALzH8orl6yENOt3+Dp6fUOawzXabaLZT7UnkJcfiSMcZ+PgVy3dKznoua9rb5ZqTpjQWheQRGJsmMK2TnHHPer7dM66XJvjxj5OctTunhd+SqcxJmOJgMeog5z74rnKbX2Iu4b9zD2jQ2scBSF2bzPUzfP/ivSaGFcIYg85OXq52SlmXgr6zaw3SjeVkdGbYVyD7VZqYRmvyR09s63x5MnqM9ukP/AEiiNdxWQZyVIrkWbXxE61UZ59xwismmQzwDzREm5wOcD/8Af9qKoTedvjscrEniRuNFjEmlpFK6zSQ4dkV/yE9q7dC/hpM410v4jaWMma8X6RHqHiCxk+kkkgdcXUkfZQfy8c56/sahZKLmn2atPOUaWkwLrmjWFjdxWMUJ3yqfKmlJ/D+Bgjse+TWeU4xbaRqrU7I7s9F3RNIOk2+JVE4kTy5YkYnaSePjH+9ZJ2buUie7PnGA/p+haTb2dzIltJO8SAmE4JyvJ2ZPGR054rdRXU021nHyY9RqdQ2o5wiv4f0OCcLqSo9vZtL5kdnINxkIUgOSeR1zge1Wxqg692OCN981LY3z8mzEkVrbodxRW9Kj/nxWhbYwz+xznmch5JCiB0y+FGFHLc96m+OUC7wwXqWrw6fBO10ypkcA+w61S7dqeUXQq3ywgd5EGtW8Vz9YkkwtifJWTKsOSDxgq3NR9P1Ipt8lnqSpbjjghrl1c6FZB4mJaZBGxWH0jC9evB6+/wBqrs3U15j8FtEI6mzDCui3I1gmfeoEaIHiBz1GeT7/AGq6hu33Mz6iHovajndaVNDM0813N9ODlEiwMnPTpWW+lVfxJ9FlV6ktsY8/kGXT3VxfwM4VBC/mITyxzjqf0rm26ycppYxjn/8AhtqhCFcsct9g7WbVb+F4ZEaQlydqNkJz1qquxyk5p9+DTTLZ/T8mO1XRmiYyKoMbx5Z3BG3HcH3xWuu9JY8ls/e20cvDGnx2818uoWW5bf1P5q4MZHI+/wBq0WzyspkXlJNHodpax6bpYZIzKHwZIxgkZI7+1EFtryuTDZN2WYbwY3xFfXTX09lbrJBbdZAvGTjp7YqtKKlufH4NtWNqb5YL0/U3a8ZWwobb6fbiq79OnDJvraksG10q7G0buc9veuBqK+cmW6HwaFJIyEODhqz7IZ+DnNSOgnNpv2uNh5rTRdPTtqDymQdfqf1B2peItmWicbhxkVpd19tm9PDNFOh4wwTptvcao8t5es+w5I3HoBUpqWcR/dmu6cKEoQO1isfmE7iVT18np7VTOHIrW8Z+ShqWspG4QSKZXPC5p06Zze5otqox2V9PuFF2skgLMHDYB61oxtlF+EXXVvY4o7XUjLPNc5MCOTuLj+lSipSm38srhFNKPeAbaWpXS7y6W5VnnDL5ZbBXjr06Vpck2nkttk96rx15M9oEpjuoRdHzGQ/9vPFbNQltzFcE690oSTfJsomhYzAM/nMuV9uvSudnBRNS4SJaPpsep6xcbnVURNxbbwc8H7Vroh6smslepu9GqOF2Xo00rdEZjBcS24MTeU+QVHSugo1qKUvBx5OxttcHc28Ucwa2x5TY2j4IqEsN8CTeOQ3YrV9ZmsC8IwtakZGdKYiPegDoOlAD0wHFAE6YCoAY0gGFNAx6kQOdi2Y1PxVcSbLgqxCYjQxEe9IZKgB6YhUAPQMcdKBCpAMaBjDg0CKeqECNjjORioWPBOCyfOvjO1+r1m5eHCbZSprFC7Enk68dMnWmmZyzuZbLUYp4z6kbNXTgrK2mRjKVdqwa3+JfXPtnTMf2P+tctU+l9rOzDUbn0F/oNLudKmEkcyXCZKSmXOQBwAO1VK7Ekl2SuVmc5yjzm+MLuWRCCW6nqa7dTljk4Wo27ng5TQYhMnYc1OM/dgrlHMcnqvg23itdDt0if/up5khA9+1eS+oWSnqHu66OxTDbWtvYTlELybbbeUz1cDJoltXMejRDeo5maLw9FctBLbkholy2GH5W9xV2kc7lKuPS5OZrHBSUvJ0iEUyjyn2PEfU33qnTUxsalW8NeSE5OPa4ZZi1fTbWyIiuYWMO7O9hknua9BVOEYKMeWjHOmyUstGVk8W2txJJbGZvO3th8elsE4x96zzm3Hk1fp1FlWXULK9SSO3ji3GMCRsch/v7VkteF0aaoy8sJ+BnQNeStby4VdqyAbgfjFadCoxbk1/Yr+pL7UmXLnWYYtUlt5IjHGFXh/SznOeB8Acj7VKy7EnhcFcNM5VqWeyF5r4t7VlHmyFuVYDaOe5+Ov7VlldPGPkvq0W6eeDPz3ctwonkQshPJGSq/wDP9KybZSzk6KhCtbV2PpuuR6fqTbLl7iyjO+QpGuZW9jn/AE+K3VP0uWZtRT60euTe2Tadq0LS6bKyliHcrkEjk4Of610oxrs5hwcObtqaU+Sd7qVnYW8rPMscW5Ujyu5UY9OnT2qyVkEnEhCuybXlkmlt9Yt4YSZNh/EC8pvwOhB6jnOKWVatjQlupe5GN1S4v9KvTZrcMh8nzQoYmVl3c/GBjj/Xmsk67IvKeDpVSpsj7ln/AEFrHQ7S+uDqP1zXkE6jytwVjEeCNp6EfcdyavSi2n8mWdsorbjDRTs9Kjt911BapEYw/kCI5kC5yMke+B9sfFRlFvoFPKWTFarrF5JdyWdzJKzebj6dAdiN0Gc9OPmsz9SUHnpHUp9KvDiuTa27x6LpFvrfky27MsVtPHvyuM/nP29/ar1/8W6Bz2vUtdcv7moi1KO5sfWxeN8EH2HuKy2fUKpVNS5WcMp/TuM+CCrapJ5pkEkWcGRiMLx3+aphXV6m7O5fPwTcrGsYwzG3WuXMGsXMEccZEUv4To3p27eP75qLgtP9vZ1qtPG2pSYYiMd0kYuGhmwcdMbu5/v/AFqrZKbUm0ZpezKimdr9LYpI/lpvYEMuR6/bJFQlZFd99YI1OaajkEafc2sN2ixLeu+zDDcCij2/Q9600Xx25jk0XUzlH3YM74ziuL6/tHsp3gjuZdkgIHpPAz15rXGVWHNohWpJY+DO6hpl9pd/IJE84qQTJEOD+lJXV2Lbk3VZxlGm0S9S7jUkFSrEHjpXI1dUq3wWzi2smqt7nzCsUIJ7bmrlqvL5ME4beWdJrOS5SSOXLLghsCpRcovK8EFZGOGCE8P75R9ZJKIX4jEfUkdR+3euxUl6e9rGemaZatriHgL6q4sNN8mJ1ZjgbjxgfNVSg92M5MlC9W3c0A9dvzbiP6REJlUb/L6EDP8ArVs6ozlzwjTRHluRibg3Et6XcZlds+kflArfHbGvCNsHzwa2wtrVooWZpiEwWTcAS339q50rEpEbJz3OKwdZyl7DeWMknlyZBjweCCOvNThKKW4qW6DjNGWm1c2NwkNyCIQRvZP8vcj9K1rTKzldls70k2wZY3to2tPLDuMTOfL3jGV+a03VS2bSum9NPIetry+vdTd1gESqpO1mwNorDZXCMOWXRmtu1oKWniFYHngVIityuxuuVx3ohvrrePJXbpoWYafROKSyhuES2gCGQ524wQPfFVVSnn8FdlS2tyNBaDhQewA44rpR5Rxph6yXpW2tGOxhSMcVeiglTEN3pCOg6U0AqYDigCdMBUAMaQDCmhMlipkStpxzClUwLGEBVqIsRpsRHvSGSFIB6YhUDHFIQ9MBUhioAYDmgDjexh4jSksji+Twv/ErQ57C+e9tgdk35x2z71hcFGXJ1Kr3twjzy3A89zOeg4xV0+Y4iRrfvzNhWzvLeVsMWBAxxWWyuSNtV8W+C9LfytCI23kKNoO3g+2apjTBPPk2q97cMB3arJIxG4gHvW6t4OVdhts629jL9KzybQpGVy3WoTtipcDhTLa89Gp/w9v2/F0uVvUPVFnqR7fvXK+sUZStijVpJyUfTl4/0bK/zo9v58qZJGRxmuUtPbNpeGao2K14AviDxzb/AMLWz0W4vI57kq07bQDDhTlAT+bJ5+K9FRpq6a8Q89nO9OyU82LhdGS0u0uL53LXlzJI7Y2eYdrn556YqU7Iw9sVgvVHG6RoYfCCzW8c0iykhCdiyZEhPIP7UYnjODPO5N4yPNoavKhtkWPzCNu1cBQOnGaztyiuR79xV1C8tNN1YTeai+adlyB/m7GoelO2vHldE42bHk1Wl6lFb2k6tMqxRlZBHuYb++QQeDwMVRW8LbJ/sW2wcmsL9y5pM9tcwXt9NAsqK48p35aPPTj/AF9+Ku3e2WSNkZRlCCeP9BHAeZI1jhubVlG4AZKgjPbof/NRjVh88or3tJyy1IzL67HYapHYupWwMxLQnackAYLZHPJ6fFToTjF7Xwa7K98d2ff8nC1vbe6vpLDQoV8iRi24rlic5PwO47jAFE4WSDCUFOxmp0e5mtX/AOgCvMyAyR9AuPZR7c8Vbp5S3ew518FJZsBWo6hbjxHZproKXFv+IJCfwmfgjcORjgjHbr7Vfl7vcRhB7HsZtBKt3DGbe4R55QxQwsGVODk/bIFa3Fy67MMfb2uDNXWrSWGq2trq6Ccxo0Qu2hHOdvpLZ45HXv7d6571D3NS5wdOGn31uVTxnwXtIXy9X3W0SwiZRI1nHJuXJPqcn9eP69BV8Jr1PajPbF+n7v7+f6BzUZorAeY8SQcGMTK/O0H2755+1aLLVXyzHXW7OEzHag+mW17PdWelNJNMIw0jT7Fbt0Oeg9qxyvqsz8HRjTao8sKaHrOm+fPpc7RKFkWLypMHcW/vyf8AmKddnpyw+iq2qW3cgpqBWCN4oz6WPGBjFee+oTddjrjLvlk9OnNpy8GX1bY8LQiUgSnaSO3HJqjS1vfz0uTqV5znBVitLHTJC7K93OQA0rH0ngbePtx+ldW+5Sx5wSTnYsLhB2OOa+it/LEcUaDIYccdMf0pN2WxXSRibhVJt5bZ2lgSHykKhlOAw659/wDWsF2nVdkW+n2RhNyTMDq2oz6RqLSWzP5G4goDjgnkftXSohCeccHW2qypbuwdJrRvLxJNqlE4UMucHPvmrnRthgdcYbvwai0vbee28zyrfemTISSQ33Ga50+HtxyVzqcZdvDMfq2ryC+ujbgR+Z+UoMD2zXTpoUoreW5cY7fJ6n4RjjudEtrk8s0aNk+5HNcd1r1LE/DOPq7JKeA1Z+WiTbiMnOB70/p1lcPU3NGS7c2sAzVXtrKZGGXfb+Hz+9O3bHCg8pdGqiM7FgA31tPqMqRzFj/NgHgVCFrfR0q5RpjlCmsY4ogFQ5A696xu6W98kVPdyYDXTd2121zbKfJjyrNnrXpNLsnDbLtlk5yg04hbwtqa3gK3WH8sY2E4/rWfU1RpllItlP1Y5jwyfiKVVS2htWcXkjl1deuzpgn9qelinFtoqk5N4zwZfU4prK0ltLuCQSBsb26Z+P0rowinNNFMnmL4ORks/KQxRlZEi9fJ9Ro9+eeQW1LgJ2Gura2uXiaSTbiMH+Y1mu0m+X4Lf1HtwipbPLDeG6meNXlfJHcf+Ktmk4bUKDeeWbLTJ4Lu93RqXYKAZCORjt/WstEZQymR1fEODV2agnjpW2CONMPWi1ugjHNhBBxVhUPQIYdaAOtACpgOtAEqYCoAiaQDimhMlUxA/SW3QrjtVECb8BVelXIixzTERNIY4NIB6YD0APQIegBUAKgBu9ACkGUNKXKGuzLeKdITUrB42TJqmUdy5LYS2s8K8S6BLpkx9J8sHGcVTBtcGvKksme2FTxnn5q7K8kFldBBNRK2/lPuVvgdazypeco2w1CUcM7aTHDLextco0kW7MqqcEj79qVklFYFFOUsmn1WGKfT4XtrYJboQsYYYcIfy7j3+9YVNqeDo1wzHAH0+5XTNYtrp4wgDbMjrtNWX1u6qUMijHbPOOTRa5FeahGJY2kaCHLEEnbj2/Wsek9ixLwaJqEFhJZZl5rSZvqrq3szHYqVQswztbHFdRNYwYX3ybj/AA8Wyu9DuzeWi3EUMud+BjO3kfvRGKbe5GbVTksbGFpLnVxeBJYhHbsE8qOGPCqO+T9u1EpS8LgzbYYznkpapaZ/FiEzurMqoB6QtZ5xyTrljsw2tabI0HmPGGckbm9sdc06LdrxkuwpBC3laeFY5MrcqoKgcZWs8liTx0bq5to0GnX40WG4W7Lebd2+IoSvMY67m6EE54HXvVsI+nFtLllNrdsljpf5LWieIZI7mFJoPJgB2q4JwcE/y5x3/pVSm60idtKsz8nPxFbwa0ZVsbmBb6UC3RGGA/fI9uO9WaRqeZPgpsc6YpFTwxoms2lrZ6laTxvdxXDpHCMKropIPyTw3X4NaJxUXugVq6Msws6D3had4b3ULuWGWDftjZTkgswzjGB3z0x1qmqSpbn0h6mHqxjCLz5/Yxniv6/VT5rq0Ad8SiQYIPGOfYkVKu6O7d2WOhwWIgXw1Je2mpgW928bwct5MhGfcE/3q++e2KlHyRoirMwkeoC+hvrF7oWnMEgZA+MO7dAD7jmufXLClL4HOuUZKG7sE3HjyOLxC6CQQTeUqEyKWUkZJBx+g49q1xhP/wCRcJlTrht9PvBr01O21eyuWspPqpY2EjovqJGBgqPbjBx3zUtTm2lqPLRnqh6Vib4TKc2ni+lt5Z5IkAjDgZ9Sjr6QP+ZrCtPN7fUeDYrlXGW1ZYG0fRrdPGFxe6Zbi3t4o/LUDlWYnJP7AH71TrtTL01GHbZZNbaVvfJpNSuEG4MfV0B6Vxpv1bG32Qpg/BlL3dc3KmNi2wFYwP3P71vrTSOnXiMeQ3o8EM8csF1ZzJMDg7SSMdsGttNVTypLn8GDU2Tg1KMuC7ZEafAJX/8Ap2crkfmGOMYqivfTHe/tbf8AVFVv8ae1dorahrEbgAJIsQPoAQjP696ounO3hLCzwWUaVx/qee+J9ShmVgElKA91xg1u0VMlyzpP+HDLMYtyY9+UJVug+a7Lryc79Rh5NdoMjX2mSmS4EUIYK/Tdj/bmuZqYKu1PGTo13erHKRT1G0kIkuURzao/lrKQcYycE1dXYm8eRZ5W7s9Q/wAN5M+F7dGOdm5cfZziuPqHjU2J+cM5X1COLAlcMqzlN3ArhTjibaCCzHIH1dt9/aBWUBYyeTwOeK6mmjmpI1aZbYSZftY0j0xrh2DzudisD0pvaqpT/Zf+TPZJyu2Lo4alOlvp8txKBhVwPk1l09TnPotrWZ7UeVTR3VxY3lwZ/wABJsMp7mvUwUIOKS5NOcvDK9pN9EMwuORh6snD1OGXQ2w6NC/mT21vcyJymCsgGNn61z4+xuCLdsWTvtSl1RJmdIpGLAgfPQHFWYcZcvsgqYRWEAtTtja6gsi7H3phlx+X3rTTNTgVyrw8or3wWCGKV4AgHMQPepwy3hMptlsWWctOtrzUZcqzKpOSanLbHhGJ2ybyejaJZi2gRDlm6lj1JqhQTeWRstk+zT2CdOK01xMU2HLZcVsijJJltakQEaBDqKAJ0AKmA60wJUAKgCJpMBxUkhMlUhAXw/JugX7Cs8eJYLXykw+nSr0VsemIiaiSEKAJCmIegB6AHFAh6AGoAagB+1AFW4TII96iSMd4r0SO7t2BjByDUGsk4yaPFdS0x7O5eF0J9R28VneU8M2RxJZBsts8eMgjmpKQNBrRUKo0nlMUBG9wOB8Vjv54R0aI+Wa+f+KppME1zbkW8oGD19IHAx2rBKCzu5OjS65ScYvlGfW6hsNRMskauJeNrjOwfFXyrlbXiLJOCjLk019r7Q6XC9un4R4J2AKx68+/FZK6pyezPRVGmLnKTfI8N2/iKz1BENujCAedtwuQTxk1rhC1zZmuVdO3nOTG2Vzqfhi8AbISQMAo5U89fbNbJe9ccMzpRffRt9K8S3dzb21slqTvbKPndgHr+oNVK+SW0yzpjlsv6hDdC5M6SYXaPMTPT5xULJS7YoYxgCTCG+eaEKHbGNvTcaz9vJfHKBPiCAQNFLbnDxnIOeuOwqdT5aZdBnW9khihhubyF7gshJ2kLsIPv36/0qVfMiyWcNIHxatcX2lizt3GyN22/wCbnnGf1NWSgoNZQQxJuSB6Qg24mje4F7G5OeioOgwenPNXNpYwRksvk9I0jVdNHgi3iuhLLJFGxMa+pncZYjHsT/tR6lbW2XBjlVarcxK2omwieSHRDHcR+WJpPIkyImHI74XA7Vk1MUnt8G/SNz5s45A8/iiWw0qfykWaTJB81Q6/cD3qWnrcZJIs1VMH7n4+DI6Cn/VPewwoZQdrxvzuBFatRLENjfBk00U5bzb2El3cB7I2yRsE9MjeooSMLhemee/vWTTVRy+c5LNVc+Gi1p+h6bLbWsOr2UK3kbsZPLfazck8qPv1PetabisSMTk28wND4P04TXMV59M+ntDF5EZGMSpk9PYjpnvinVGLxnghfN7dudy/0d7u1ju765nt0naLyEaN85Cc8kA8gd6x6jTwk5yXj/BfVqHCEUwm9mmmWSiKTduxtLdTXP19H6eO9P8AoVwtd83kyfi3URZKnQmRsdOfvWXSUevNtHX0sfkER3BudFe907zJZoJFMyY5VSfb2+a6EdO9zz8FsppWbZ9Pou6f4rvbnVLews7Ul5DtIYjLDuQe3FWV1WQisSKbdLVGEpWPBub1Ft9IQeSY1yPwyQdvPPNT1sdujwltZx6XuufIBvnt1jRj6OOAB3+1cWKseEdOndkzFxp1rdl2uYywfOFwRz7/AHrbC2dS4NreeAPF4SsfWkskr729GDjHx81qf1CfG1FT08cNsKW2h2+m2TWtqsP1DTKRJIckfB+PeoS1E7JpyfBKtKPWcYOtlch2u9MvW5dWTHVSc5omnW9yLrqk1GyBo/AlnJp1vcWsjFlDb426ZUgf6g1i1E1Zcp/KOXr2pYYU1aQA5XGcc1y2lOXBDTxeDEfUvf6x9RbMHicBFXrkDvXYlBV07H2deMVCpZNKNwMMBb0IME/NYJcrLMK8yKniRVvrWa0iLFkT0hepatGlcYyTY6YuK3fJ56+mBl8ks3m78FP/ABXaV/OUaHWcbjw/dxk+VC+O4PFTjq632xKpfJ1hbU4Lc2ZDrFjkFag/Rct3kvUJHbSLK5RirKdhPq7Go33w7Jxi49hbUPDDalEJbCT6eZR/2s5D/v3rJV9QUHtkuDDqFLKw+gLFolxJPtvA5aP04f8Al+K6Csi1mJhluk/czU6bp6QABQAftUXLkhgPWkWMVOJXNh+xjwB9q11oyWMKwritKMzO4piGoESUUICVMBUASWmgHoAVAETSYEhU0JipZEZrw3L0Q9jVUlieSyPMTUxHIq2JBnSpCImkMYUDQ4pCHoAemBIUAKgQqAF2oGOKBHOVc0mNA6+hDIQwyMVEkeceKtFD3Pmpx8Yqidbc0y+uxKO08+1mJUdlIwwqMsJ4NC55DXg28S00m9l8za6lSFP85B4NYreJG+uLmlwX28Q3TaaGlVOS4j2cnryay+niSjno211w3OTBpubfV9R8x4k3ONxLDG44/wCGpz9SEc+TRsSWIlm9hkRjE1o0dqgysXUjjlsVFNN5XYotKPeR9BvNG026HnS2z216rRMGORkc8/FaavUzma4OdrJxktq7DPiW3tbvT45LVogsQBidOalbJJcGKncnhgjTpGt7Vk85mdeVG3jPvWGUlnJqlWFlaSVE2tm+K5AGcEd81JZfRnlhM7zRQwyM+1V3rks2M5I6UnwCbYAvpxdZURlvLYKWb+Uj2pLjk2VLBSuJ/MjETYIQEer2PtVkS/h9gWNZLOZvILFJBluP2rW2prkpVbi8oK67qmmXVvaxWMD28wjAnYjq3t9u/wCooUEuUVpWc7gdZTTeRNLBLKrIDGwyeVPx80TeGkwUHjBO01R7dSjzSQ+ZGUk9WFdT1HzSlW/5R7kmtwf0cwapaz2tpEbq3C7SUGMHHGf3rJNSpsUp+S92Qms5MhMLnTtRke0BR0YqwxkDn5ropwsrxYUWRlCW6Bp9E8QzTXSG/g3yhQiyxAq3XgEe3/ms8oxh9rIuMpRwzZavHp2qo9xZXUMOqtmR7dmUFmQAbc5yO334qybVsU12ZqYyqeJrgp6Tr95JqVlo14yWFx+Tz42Dbmxxx0yRgY/aoLnG14L50JRlZ2avTHvbcX8d8Y5dzYjuI+d69v6H+9ZdRrPSUq2s8dmeUIWOMof2IXt6TDt27gp6tziuLbqndHYzRVTiTZiNXBu7x52OUHCj3FatO/TgoLs7FUFGKRHTdT/g94txbBWRl2Spj8yd1P8AztW+iycZZZVqaFfHa+/AY0nRYLm/j1TRZ/OtRIfTystsx7H/AHqdtc8ZqMtmq2w9K5e7/DNlqRlttD2XALSdFyM5JJ/birrYyjpFGw5VOJ3+0yH8UiSdjLbPLGi727n7r8iudSlHGFk7Lolt+7BU1O6dboKS0iTKXVyuMHuCO1KVWG5ZLdNhrC8HfTpLBwEuo9rfyyAke/J/tUo7GsSI3wvXMHwOwIuZI5oM2zAqpGAQRg5+OD1qvYoR3CUvanF+5GX1qSLTLhms28xN21GZSBnitdcFZxnKNitm6/d2af8Aw1nlnt7iS4k3HzTjjGARnH7msOtrjHUx2/BzdcuEWNa1eNbswRYkkBwUFZNNpmsSfWS3T6duGSsrR6Zp890kK+e5OxQMbSau3u21J9FjTtmo54QJ0XWSt0sUzkgtjf7n7dzWq3TbfdE0ailOLwGdSaWHUfMhiR943SAHoOMVCyMf5uDLTiVWJPByNgsl15rIkauc8HkHrVStb4HuxHBbjXbdK/0gkjZdpXGSGxzT9qe5clb5h92GRmtoZ1CBFQ5wcHJqlzeOETjKUeckBZJCzLH6gOp71CUnMk7XLsaJvKcOuQM0NKSwwliSwEGthe2/1OwBxx061ZpbZVy2PoxTwpbTnFbEEHGK60HkqnwX7WLLVsgjJNhm2jwBj2rZBGObL0Yq5FR0oAagRNelAD0wEOtAExTAVACPSgCPegCQ6VIiKkMxmgy7bnHzVdy5RKtm1hbIH2qcehSOtTIjGgBhSGOKQD0APTEOOtAx6BCoAVACIyQfagBNQwKNz6FYuevvVZYjG+JWCJkozoQfUvvVbbJRXJ47rzudTcFjtPcjpWfhtnSSWxBSNo0sokhUMkwAM5GAD04HWskkt+W+UdGje4bvBSvrmbTXihSeOUE/lUcA5zwalCtWJvHJF3ODCtkttOJcIkbBdyPnnPXj5rNbKcGvKOhF744O979Ze3siLcTXMhQ4Kjt3B/SpRlnkrlGEIfB5/dMTqUi7NpRiuO45rsQjis4Flm+3gM2lzPDEsIdzAWzsDcftWKcU2a4ccs13hpoL2ZAksbkj8mcnjsfasUq3vwyy2a2vBqbOe2txOszBFUkByeAPY/NTrcVlGOSb5Aet39vFJI8kh2EeliMgfcVVscpYLox4A08gjtxICSrnJPYGnGGXg2QjwV8+a+eO1T6JbeQpHpsX0qbkyVUnH3rI9Q9+C3GeDgmkRKryTIgT2xzVn6pyeIisikBNQntoCyWa5c8ZB4H3rZXGcubChvBnrwSkrJI24jg46CujU49IwXxf3Hpv+EP1K6ZeyKpWF59quMZJ2jP96431e2dVkZJ4zwxVpOLT8A3xhI2i6mVuLZnEmWR0HDe4Oe9Gig74ZUuV2dJ3w2p4AWnXUU1y3nRvFAy8sn5ge3StdsHGPD5CLUukXpBDLGrR2js+zBDtw/yaqWYvDZfGOUGvBenXWnarBqc0ai1GQiHDE54/Tuaqv1sa17Vn/v8Asp1EfUg4eT0jVLm1eCFrGRAjZ3KvBX9KxfVZ0zhGyl99r/yczTVzjKUbPAGW6s3uhbX8mE2k7Qaw6aCzusXtN867FDdX2ULnw1JLGz6Vdq8QPEc55UewI6j9K3xshPM8YJR1ri0rFyY+6t7+HVF097RvqS+EQr6W59+4rfHYo788Gl3QlFyT4PSdIWTTNMNvut1umUsUI8sE/pVVOpnY3ys+Eci6MZz3c4+ewlqmrac2nSwXdwkcoGHBbBRsdq3TshZV6cuyinTXRtU4rj5PH/EviDz/ADYLTf8ATkgh2ypPuCB2PFVafTxjE7c04pN9luS9e4uY1Z35QNtIxtJ+KyutRi2a6cbQiAscTHJZx+Uj8prKnl4HLllnT79pmuFuQ24oQHbp/wA6VKzdHGCq2lLa4gHxdAWljWBxKC+VIPT361s0sopsjHM48mo8LR/wrSkEwJkkJYj2JFcvUW+tqHJLOCjUR9SXB307QoWuTctOGkYgknrUJaiaxB8IduqlGOxINXOhWN4QtzcOV9oztFQV9Vc+Jf4MEdVbBe1EYvDOi2bK0UDO6Hcu5uppXa5cpyeRvWaifD4Rfmhtbe3edYFVgMnPeqp27uk8lUJTlLbkyskkjy+YCChfJUdq3JRxydZRSWGXJ7iSxiNxv2nG7ntWepuVnBTGCte3AMslN6xlSUepu9bFhy2GmzbWsYLtnOjbkkO2ZPSw6hjVd1UUngonF8NdBu0ijZAfKT9q47skmY7JNPs7XUmxBEiqM+wrbpXOyWH0Vwjl7mVki5NdqpYeB2NF22i5rp1RMM2EoUrWjLJloCpFY5oAbFAE8YpgKgBCgCVMB6AEelAER1oQMl2qXgiRqBIwGnyeXeRn3OP9qlasoUXybyxffEp7YFQj0NlwdKtIiNAEaQxUgHFAEqAHpgOKBDigBqAFQA5oArPhuByO+ag1kkZbxTCEtmfoMVB8E4vk8dl0u51jXVtLXCySkgMwyo+9Y3JKbydOMX6eTVz6FNYRC3triKZrYANx3xnjPWuXOW2yTbOtRZF1pPg841vT7w6hJCoklbO8NGCRk8n7V19NdX6akYNVRY5YRf8ACbzG4a3ncAAEsJD1Pt96o1sYuOYlujsnDMZm805IdGvZLu8gkhikiBh3kbSe/HXuOax1ReIyt8E77HatlbPLtXgu7bVbiS6QFpZC5ZenqJI/pXYhZCyPBy3XOqXuCOmqssZVwecYI7VjuzGRuqWUVXN1oGpreWcjK28EqP5xnoTWiuUboYZluhKuW6PTNZJrFtqli01rbE7nIeMnJz3zXNnTKufJqpxNZRXjn2RSwSRb/Nj2RnH5GqUUs8Gh1+SsLlktGtbwTc8xqOBkd6m45llE8ZfA9ofRjvUJ9k0vk2dgqJp4uZG4EfBrhXZldsj8jk+eDCajrFxqzySMjQ2wciNO7AdzXoKdLXQsLlmdWSnncga1u5XKg4znANaFJEXFnOZGEe2Q5LA5wKlBrOUVzjlYYQ07xPqNpc6bHYIsMFgpUW8ZO2bJ9bPk8lv6VZqaq7qXCz/0Yq6pKeF2eoahb6V4w0gF28qcKdj4y0THtj/zXloXWaKz3f48myMbKn1wcbvw7ato+nWtpFbpcQSETOqbQ4I/N8dAe/NbZ/U6JwT6ZKmUq7JN9PoYaDb2jvI8xl59KldoH39/6Vzrddu4rRpV8p8EfNBi27mADZ25GPmjLcdpZs92QTqXi6y0uT6SGQS3LnDSdVjPYt/tWvTfTbLl6k1hGey2CltbJx3T3GXuYY8suRLFkg+32qM6tnCZurxhYZpdLKC0lRXlFztGx9vpPx70lZSoPc+Tn6hS3qXgsPL5SLNdENMowp6c/wClYsyk8/2QlHc9sOgY9zJqDtFuQ4DNhuv6VuhCSXJeq41LODP6gqmN4XILBi2/Pf2+aurk8nQg8LK6MZdSxF3JYlfy4XvXWinhGKdibydoL9hJHK7tKNuDhuajKrMcEo24NLo2tWqR7Zm3rJwEONyn5+KwXadptonL+JjHBfg8zfLIuAsjE+r2rJOTeF5Lm1jATs7BJI3MyHarZB+fj3pNPDRlstw1glqkN0ZIjHHi3xk8e1U1qMY/kVM4eXyXLAFVG4gVjtUnIrtCcYdeawzSTMzaZZhDsR1x70ox3SKptIr+KPw9K8sNh5DhcV1Kq1GSyS0PuuyZfToZwN0kgYFsnK424rVZOB1bpRfCL2t6rZXumtazwOtyPSj544rVG2t1r28ozaXTW1270/aZSDz4nUxSEKWyQpqT2y7XJ1pKL7NRp6NdyhzGEAGCFXGaw6q7CwcyzFa7yaOCMRRD1EfNcxRa5OfOW5lO2lkub6Y7Pwk4Rj3967OhpaWSyaUIL5L6R5aulVHMsmWcsIuQx1064mKci7EtXmc7UxDGgBAUASpgIUASFAD0wFSAiaGA4qURMR6U30Ijg1WSPOQ21lI6g5q5oijbaHcebbrg1mj8FjDKnK1euisc0wI0hioAcUgHFMCVACoEPQAhQAqAETigDiFYDJ/WoLJIznimVPoZCxChR1NQm1FcllUXKSSPMJdQ/hwjntgyBs7WXsT1rguDnZLEj1enjB04kiMOu3CoWlkUJncpyeWx1NQlp10u2aZVVvlF6LUbO4sd8VpILouMMC3qXHOQOOtSlVBQ2tclShNWcSWP+TTeEdHg8+61RUhMc+FQYyVx1zmuhooYjub4OP8AUbPcoJcoreNdHk1J1lWOIi2yqDzMFsnPT2pXqWXjolobYwyny2ZDVdME1hJbTuDsjWTev8uCeprPp3KM24l+pcZATTrQ2xCvIOCasts3IjUsIuaxYNLYiQbd3zVNFu2eCU4qSwZ7w7HLDqMrF2WNR6lB4zXR1UoyrRl0tclc/wAG20rT7uG7tL6GVHVh5oQnhR0bP9a5srFF4N9klOLTDviPRoJ7FiTls71fbgL8/pTk9nuXJkosblhmFnP0MxQuHYDnA4IqyObOTejbQGO68MQSQjKtF1H9f61wJpw1bUgg/eYnU9NkjuCylgAc7exrv03qUeexzr5yjlB6HYOkgU9Ae1SlyLYRa1aSTayhh7U1PCF6Wey3aaNhgEXLMeaqs1OFyyyFcY84DsCjSIpLqabyVA/zf8ya583+pkoRWQnKKXI0PjBmVW3SKp7sB0of0tfghFVyWcHWbWvNBYTGTI4yajHR7XjBb/DiujK+KdZvHj228vkxqPUqHlvua6uh0tcHmSyzDq7J7eHhGQaYFeM88iuwkcd2ZXAc8K+IZdNuo7eZibeRsKSc7G/2rDrdFC6DklyatHq3CahPpnp1lqbsAVfacdVry06PTeUdidcWVb+7eSQKS2d3BY5q+qvjczRTCMVwivkJh8ESDjcParC3vh9APxRqaWSfTwkNdOOgP5Ae/wB626DTub3y6MWp1OxOEARpmm3N5bqBC67eAZEIJHvmtt10K5ZyZqY748ha08LLGm+5mxz06D96yT1+7iKLowUWdWSyg/DiQyHvj/eop2S5ZLccbW5lecxAEJnGBxjn3qc4QUc+S+qznk9DhkSO2to8l2CZ5PauQ5Sa5McoNyky3DeG3Uq4Vx7HkVhjKcZcMhKpS64LlrHbXe4q4jYnIz0q2lqxuNrM9kp1fk7m2ki9LdO3aqtRonF4T/uVq1SJwSKoILYPHFU0waeemsfuKab6BHi7WbaKOKzhME07Pv2bskAd67Ma268Y4fOTRoKN1jbeODPL4nmi/PZxcD+U4/vSWkTeUzpvRp85Bt5qcdyzO9qVxzw2ashpXHjcST9JHTTLtIS0irjOPzDJFXSotj0yqzUwsXkNWuvWFqo81ZC5OdwHSsE9LKbeezNOEp9Pgtr4mt7nMNskju3GCvAqMdHMh+n28yYeto9kCDADbRXZUdsUjHOWZfgtRR1sprwkZbJlyJK2qJlkyygxUysegBu9AEhQA9MBUASHSmAqAFQBE0ASFSREieeKjJjR0C8UhnmJq7JA0fhm5x6Cfis81iRaujWRHirIkGjpUhDNSGNQAqQEhxTAegB6BDigBUAPQAxGaAGYZUjB5oYHnH+IFw8NvLbsCFlBAY1i1X24Zu0ctstx5VFd3l3fRWD7SBwpI7VklCuuDsR2a75Tmoo0+m6eikLKgAYbd23IP6VzbLpN+06k2oxCVtDdaePJsVRgEJwQTs3DkBu39avhfu48mKcYS90jTaLDb6NpcOn3bMJ5bgL5bv8AmJPXP65rZW/Tjsn2cy9yusc49JADx3NPcXUUgV1WFwgC9G6jpWey/wBWxprGDdoK4xhn55MF4j8Q3qFdLB8u2UZfauGkB6g/Fa9FQtm4y62xerg56ddLd3DuSW7ZIxiq7q3BcltEoy6NRBA6j/qVYoV4/UVzbHh8GnGegGLWODV5E42SL6dp61t3ylUn8BCGJ5Nho+y0s2leIMyDaF989q53qxUm35HbW5NRQVIf+FTYBMDseT1we2PvU/Ul6Ta6MsoxVqz2ZLVdLWS7AlKnHtxip03uMeDdDmOQpoU8NjbmxlO2AsdnxnqP35/WsOthK2Ssj2RlB5ygm2gDUA7RHKoOccke1S0MbbE8eCmeqVeFIC3Ph6QqVWCQSquTx1rXGyxSw0Xeuu8nL+CvbXWx2Rl4O5fmlfeorD7JQt3xyXZngsV4XcxHQdawwjO989C9zML4knuryc+e2VjOUjTovzXodHCFUPau+2Zr4No46fuuoGLA/hj1c1OzEJYRZTJuOGd3uFhiZUfIHbNVqLkycpYBTxSXhcgjGO5rTBxgZJ1ytTSB30kgyCvIrV6iOf8ApZrjBKCyfzA7AHbyPvUZWxJ16OWcs02i6rc2YSK5U+XkYPfFc3UUQs5R1qZTxtkHkuopzuLEgVhdbisGndjgv2mJMcrGucFvzNWafs58kZSmWrfTtOti08dujSNy0hHJrPLU3zW3OEUYWTldXfknKRHZ/WrK6d65fJbEHXssF3cK91K6wLgkFtob4rbTB1rhcjbWODjZJDc3WYRiHcdoBJBHbrUr5yjDL7CK4NF/Aln8uZZDHIBgZGQa5X66UOJLKK5W4Zf0vw+8dwst1OXQc+jrVVuvguMcFVuq9uIrku6hZiJiB1PIBqqzh5IU27llnOLdGB2IqiT3FksMuwazJECjepT2IyK0VXW1rEXx8PlGaekjLk7s1lfL618tz3XpVk74TWZRw/x0VqNtXXKMlrPg68GuRanp7RzQbdsiL+ZRXRrvitNsbz/Q006uG/3cM46hZBid67dvArPXc4rs6FdnAKuohDGcDlq2VzcpZZC58YGgQtGO2avna2ZPT2HeCwkmfkcZqCy+huzCNbo2mpbKGC+o9yK11V4RhutcjQQx8555q2NXu3GaU+MF2JK1wiZZyLSL3q8pZ0xQIVADAUASximAhQA4FAD0wFQAjQAwHNCBkulSIkRy1QZIsAVLAsnlh5qzBEt6VP5N2M8A1VYuCUX4N9aSB0DDuKUWNotVYRGNIBqBioAfNAEqAEKBD5oAegB6AFQA2DnrQBkf8QNOW704kj1LyDVd0NyLaZbWeE3cj2OpRzjO6JxnHt3/AKVg9NSTizqRt2NSRq4tdsZ5bWGCTHlkuXRvUc9q5b084Qzg7dco2NuMs5NBcXiRYms2aJZlBCsMgkdOB8iq4zW7Ef3KYVNpxn4LMOtnKzS2wMhX1kpkZXofvVsdVLfzyyp6JY2p8ZM7PHf3qbbuSSW3uAzxXMbbgW+46VKyPp4sl2/DNv8AC2uMeGkYybwnrlx5s4tmmcHGA3qf7V0atdp+IpnCu09m7Mjvpuh6hpPlXWowtDHMxURn8+R7jtRqZxlHC7J6RYkzUW8kTbRPIyDyyASf2FcrY28s6iTxmKL1npaW0dvdXiqwcZQkDIA+KoudjWOkySnvbjHtGhsI7KdEaVGVS2GGP5axRVcJRVj88mW6Vsc7WWW04qJUs5X8o4Kfep+o1JxqbaKldnDmuQBqGmtCBgFj33Dk1GGo9zTN9dikCvpJdokkUhScA561t9RLoubXQe8PasNL80zRGQEBRzjIFW6bUxobfyYNZp3dhIs3XiiWSZsWqYPIDdQfg1bPXym+uCmH06Kj3yUL6+hnm3W6FA4G/I5z8Viv2yeYmiqEoLEmU2eH+aPOTyRVKjZjhmmORPp2k3fNxCu4jBf8px7ZFJajU1fayuSfghD4SsRP59tdy4P5oGwysPvV7+pz9P3L3FabjLlcFa/8EedMZEnAjPGwDGP1p1fVWocxJepB9kovB7xQhV9SL+U4zRL6nl5wTVtS4Bt54VeMkqhJzkgVpr+pQfDLF6UgTHp7RXQ3p6U5YGtvrRlHhkvRxyXL21UWvGCegAH/ADtVNdjUgUF4KlkGgfa4P29qts5QbTUafAsm0RrnnPTFcu+ck3kjOXAXFs4RfM9IPbFYJSaeTLlN8HGeBSQo/RfcVKFrXJOLM1r2lzH1MPSnIXqPvXW0mpg/6lscSOHhicW135E/Mbflz2NS18N9baHtPUrC3jkhBHtnFeZ2Sf3M5l1mGXI4vVsUDiqfTcpOJU5eWNfRefaFwMzRAn/5D2rZXi6G3+YjVPZPHgzgvoZ1LRPuHfbUXRKHaOnsZw847zkYx71PbwW7eBxM2QQelSj+ROKL9pqssTYzx8Gpek0t0HhmezTxkssCapcXF9dSGD0gt1I/tXRp0jXumEbVXFRQrbT8Rqr+tz0z1rUq0iErXJ5LEWmMX27MU41ZZB28Be0sFiAO3mtcYJGadjYWt1j81EZtueOlWrGUjPJvGQhHGASM5wavjEocslpFq9IobOwGBTIj0wGpAOKYD0AIUAOKAFTAVADGgBxTQmImhgiUS85qKQyzipkTyU+1TESVipBHVeRSa4Gng2+hXay26jPQVnjw8E2G1OauRFkqBET1oGKgB6AHBoAcUAKgBwaBD0AKgBUwA3ieFpdMlKgkhTSkuCUez5+1mPdLISDnnPHeubnDZ0o9HDw/YXReV7YR5LAYY4Le4HzVeptj9sjbooOHuQSTUZI5HiEkiuCU6cqc/wBKzypjjcdiMwnppktoGkeU+WrbS271HPXH71nuipyWCc3HGDYaMti+hwRO9xHbgllbIxuPOcVFuE1snlL/AJOVc7Ve5Rw2S0q3+pkb6ZnaIASI/GT2Nc+yh+onAd9m2PvKHiq4MVjPDcxt5kh5Y4rdRObltkuc8iphGTzFmb0S4El5HEsSzlBj1LnrVt38OO5mpx3RNbJawQR77uRQQScZwK4zucpYgiCslJ+05w6/p0OUT1foSKb018uWhS005ctltPFVnbxFsARquT6TxVkKrl7dqKJ6J4y2covFujaj+Uhz+oP9qnbpZp5lAjCiS+2RxurjS3YvuVAfc1RKNkn7Ys0QVkVyQ22h/wDp5kfjoPf2pOEl8k0549yKk3ll8qVKe2anDdjlFixg4tIiplnXIH2wKtjGTfCE8A651XT7Xm4uoYmPRS4JP6CtkNLdLqLKZ2wh3JFd9YtLqFns90m3qSCo/rVi0s4SxMIXJrKA1xrrW6tK0rQjooXvWuGkjPhLJGzVRistj2Xi+5LuU1GQKOz+padn06GMOBnjqap+Sza/4k6rFMImht7mItgEAqcf2quX0SiUW1lMyy1P8RJdGns/HVlMSLi3niA74Df2rkWfSLI/bJM3JfBca+8P6zB+HPCkmccna2fsaj6eqof2ltdk4Pspy6TFkNFMjY6HIqUdXNL3I2RuUl0VzpUaEvI6DnuasWqk+EibsQW0K7trCUzQyQOU/NGZBnJ9qtoV6n6u3ODDqv4i2vgEaz49sI5JYlt5WuNx3AD0jK9QT8/3rRX9Mld/EmuzG7FTLZ8HP/DzVn1S8u4bn1ytIXXnJ2k9P0qn6po9mzYvwWRtcoNmv1myV7NmC4bGDx1rh1N1TWS3T2+7B51ceTbXO2aRY26ruOM/rXpouU4cI22zjF8noHg3VYrqEWzSo7AdQ2c1x79Pst9y4ZztVBNb4mmaErkpnGe1cqdMoSbj0YlP5GQ7GDt+o9qhXLbLf8A+Vg858YR/wrWxHboFjmXzFcAjHPIr09CjbBts6+lsdlWX4OtlLNcxGRQNuQOetZpaZOWIltk4Vrll5YJSNwR8D4qmzTWwWZR4KldXLpl+1g81SVXkcZrV9O0rsm5tcIy6q/YsI7rp4XGVFdp1GFWnZLFGIJXOOlQ9LkfqNFxYAOgqajgr3HaOKpYyQbLUMI3Bsc1YolbkXo0x2q9LgobOwXFTIE6YhqAGxQBKgBUAKgB6YCoAVMBqQEqkRInrxUWySO8S8U4oTO1SEeS1IQ2aADPh278qbyieM1nsWHksi8rBt4X3KCOnvU4siztUxCIoAjSGPQA9ACoEPQMegQ9ACoAVMDlOgdGRhkEd6APF/wDEHQzYX7TKmIZRkEe9Ybq3F5N1FmVgBaZHbRRJDfO8Kt+Isqrk/YVzZ5lLKZ3KfZX0PpsCbr+WGUO4J2rJ/N36/NRvk/bF+TXU0ypqd2kyLFNJtd2DEbeR98VZXXt5RG2xJ4ZodHknmsGs4pd0T8bz/KPtXP1LjXPfge6ttSwa3TdJhs7BJGu97xp6UPWqLY+rS7VLD7wYrdTKdu3aZnxpezXUcdqzZx0HWtOgtlJZl4NFNUYJteTt4M05rLS5b2VSzu3BA6DtWb6lZO2ajBcIjY1uUMgzV5Z7u63zs2wnCg9vitWmjCuO1dm6EVGOEV44gWyDgZ6VOUxi1qF305ooTgtjOOuM0aeUfUyyi2LcWjPwSTWTqJFyD/MBXQmo2GWGYvo0cEsV5Bsk2k9K584SreUX5LNno98j+bpytJtH5Yz6h9hRGxWvHkrsshH7jk6mOSRZgyyg+oN70mg7XBGazhvrZ43A9QweKUbZVz3EJrjBhtR0yXTZfLmi2rnCsB1ru03xsWUzm2VKJY8OzCO6aDswyPuKr1cG4bizTyxLaT1u1EsEgHUHdUNPPEkS1Ne+GDNWtq7yMcNsHX5roTmkjlVUSk/wE7K1826ij+c1TbZiDNtdPuRo0txy2fT2Fc5z8HUwU4oZrtbqCGMscnd7Va5RhtkytVynlIJWmkX1hpsbSQzW6bSxlClQR9+9V3TU5ZfPwW6aCUfTzyib2ZnSNFnlZ2GWeZyFAqEZKL5SNWzgsaHbm1vG3QeaipnIOGUe4qN01OJKUGodgjxTq9pqNw0dtp8MLArvnHLuR7ew+K3aaDrrSbOLat1gQ/w7Dx6nLMgIO0BX54rB9Wk/SWDRTWsPceqXb/8AQSF2A9Oea8yoyswiFSxYsHiniOUXWpyOuSiHavsfmvX6RenUkyzUxc5EtClutMu4ru0JDK2SvZh7UamMLouEvI66njB7romqJqNikkRwSPWD1rys1KtuHnyYdRQ4TLcEZLlv5TWTTQc5vPTITksFTWNKh1BUjlyuDkMAOPiuvo4pWKt8J/7JU3uvLRyt9Fgt4wkYzjua9HVpI1rCKbdVKUss7rYBBjjFaPT+Sj1CQhVRhQKSjGKxEe5vsXlZ7VBokmdEjAAAFRxgeSQSjAsnVIuakkRbLcUeKtjEplIsKtWYK8kqYhUANQA4oQD0wFQAsUAPQAqYDGkAhTQmJulNghIMtUPIy0owKmiJKmB5JmpCI96AOttKYp0cHGDz9qhJZQ08M32k3QntlwcleDVMH4JyCinIq5EB6YDGkMagB6AHoAcUCFQA+aAHoAVAEWGaYGW8a6JJqtiFgUF1OQKruhvWEWVT2vJ5NqWiazav5UkUv4fAHxXNdO3lx5OnDUNrClwdbDRNUjthIm2Mtz61qEqXLlrg1V6yKTS7AGp2V7pjP9fGC0hysoGR/wCKudeMYKq9Q5N5Y+hzXRk3SXUiRE4UZ4NUaiMMdZN2l3PlsKXnia+sp2S3YXMS43BiePjNZY/T6rVl8Ft0kukU7nxEl26PLE0bDqeoq6vR+ktseSMbopco9C0GZpdAgmt3wCAwXseeK4Ns51ahpvoja4ysycLrTDeRyLwGI3D703qPTnuL4XKD/BnIN0cxik/Mpwa6UsOO5GzjGUErR4JLpreQqcpggj5zgGs3vjDeim1PblHGbSYluRE2Fib8rP0461ZXqNyymVNrGSxqWjwPatc6TjfAi74wpw3yK0K2EuPgzQnOD2zXZT0rUvKJWbfGwz3xg1RZTzugXTipLkrajPHI6zktuX5zmralJJpko4XAL/i309yxMbeV1BB71p/T7olU5IIXN3o+taa0chaS6Xk4ONnyPeiEJUcmRre/wY2O2nh1JFt1Z3DZULzkfH6V0vUjOt7ij03GzgN3ttKzjzEaIlM4YdawQkvB0PScl0UrixEMCmIdeo9qujZllbp2nGwiCTh2bnHSp2SysCrr5DBJKEDpjNZeMmjGAXa6q9peN5UfpY7X55NaZ6dThyUQ1G2eEaYapNJAiqrzQZDrFKSVI7j4rC4YfLOioxfuXDFPJHLKBHB5WVy6Zzj7H2qMvksri9vLyzvYIEkbEpjyhUZXOfg88VCWHwE3JLGMgDxDo5hkF5aRhbeUA7Rnhu/6Z/vW7T6jdFRkc+zT4k5IM+A4JLe6edGYFhtbHTHzWH6nc1DCJOqKg8h/xXdTNbJFbzA+aMSKOoHxWPQ1Rzuk+QpgsvgykWniXB28jtjjFdKV21F+xeS8lmiyqMqqIOi96odvBNRRo9CvRZTLs/7bHBHvXNujKTyuynUU+pE29pcLJtIPpNYa5bZ7fH9DiWQaLc4yob25rpOSjOMvgph8ElXKhv8ANzXroSUop/PJnl2QZakI4lKrlnBNDheKiMbbzSHk6olGBNneNKsSKpM7gYFT6RDJ0FNdERdqYDUAKkA9SAVAD0AKmgFQAqAGoAfFMiRaotkkdYVyacRMsVIQqAPIyakIjmgBZwRSA0Phu+8t/LLY+9USWGWJ5Rs4X3KKmmJo61MiI0ARpDFQBIUAKgQ9ACoGSFAhUALFAEHQMOf0p5ArXFjDcuGkVd/2qEopklJxKdxpSEMCisvbis86tyan0XQtw1t7MR/iDoKXehvPbMMwHNQk4OvMXwi+ly9Vbl2ecQ6XcNp3mNI6bHUtEB2OeaxO6G5noI1yjFYKf00aySL5zYYYwe5q3d+BY8Mo3cQSDKEkg8VbB5fJRekocHpv+HUwufDECZJMW6NgfcMf9CK8x9Yi4alv5IRluimaa3WORs9GBrlT3Pt8Dm2jK+L7A2kyXiriOTgkDo3auz9Om517WbdLfujtZmra/B1FxkZHQ55FdOyn+Fg0xsT4Njau1/abERZHHK/GOtcbY4ScF5M1mKpbvB0iQW6I24YkXIUHkD5qNsJrDz2QbVn7HG9itLoDz0Xf/Ky8U677V0EYNdAjV9IMNk08H4mMnA9q6Onuc3hj3eGZSewkuYleMja3sDya6UbFF8lVkMrhlPS7OXzJHCgzJwq7sc+2O9W32LakZqanltnVbho7vzJI9sq9QOMVDbmOF0aoOO7LNPaSW16kclzucrwnuP19uBXPs318I2rn7SOqWVuuySN90bnJhOcqcDn2wanVblFM8ttNAOxtsXUvHp5IFabJ+0pSwXVj3SeWqkk9qpcuMkks8FLV9B+g0tb1ZQzM/qWtOn1Hq2bTPdVGEXt7Dnh5BJpdu8/AKdK5usltsaidCqWa0WdUmhaCJY2CmMED3Ofmo0Ob4ki6qDTbZDT0LsTeOYhj0sq9fapWOOcIdm5fbyNatZtb3EepeZJCEbakZwd3b9P9qshhTTZG+E5RXp4yH9CtUtoAQSc9yMc1xtZa5zZlufJx1WFAWI5JOc1PS2PolWUREYoSyHLsMCtLnmWGWrlleK0cfzVbO6PRYsIK6fbDnzFye3PWss5N8optnhGq02ZrRgrjKMePg1z3LEt6XRy74qxcB4SCW2LdOK2KfqU7jnbXGeDtb828eey163TP+DH+hRZ9zEy1dkgc2GKQxttRZLJIJQDZ1RKmkVtlhFqaRW2SApgOaBDUAKkAqkAqAHoAVCAVMB6AGNDAQFCEI02CGAyah2MtIMLU0RJUwFQB5E1SENSAbNAHW3mMEyODxnmoyjujgaeGb7R7v6i3VifUKpg30WS+QspzV6KyVAETSAVAxCgB6AFQIcUAOKAHoAbnPxQA9MBAYOaQD4+KABmpaPb3dvNFgqJlKtg/1rMtJXGTlFcsuV0ljL6PKNW8Jaro1yUSR7mxfkHGcH5rBfpXDpHc0n1CMvvZk9X0i7gnZyiqGPReMU4y2cSLndveUPpljG1vLHcYLOOvtUZW4kV2ZkaH/DNzBNe2T84k3j9sH/SuT9ZW5QmiEFiDNZJuhuM4wM561yY4nA0rEolvU7ZNU0ie1ZRh1yvw3Y1ZotROp7c8GaP8OzceAzST2uqSt6g6SbHX7cV7ZRjKtGeV04X74m98O30kcauz43kek8Yrhauvn2+D0DSsrWSt4r822v4tSs5pE3KFkG7Iz9v3q3SbJwdTRknBwW4HDxBcSKssqqpHBI/m+wq/9FXHiJOu7CyHrdpLqAsqPtfA/MTvGOfisbjslhGqcYPDZw1JLhLVY7cPthVtqfce471bVPPEiidUVyitp9xpkenI1tbj69SchjyT/t81O2Nkp4b4I1xWcIrapoZvLiKaOXF5Ky+YCSNw74HxVlOs9OL3LMUUajTLKknybOx0OGytunJXoepNcG3VyseScZtPAMvYdu7gY9sVqonkvlJYB2n24JmkbCgd613TfCKJAzUdRt7KVGDHO7Bx7VqqplZHoqnfGrlsIT3MWr6XHHFL+Ax3YPv74qmEZUWPJpThZHcvIMttUkin/hzSDaowGAq+WnU16nkjXqdr2BbTrO3lEbXksrGTn04G0ZrLK17sJcG1ys2uUQvpltFdl47ozrbqp/EiAO0dATUIxgm2+iq+yUIpw7fyNCLaCd7aNYpFwPMMgyfsD/WoSnJQG1OaU3x/ToJwMUtQ6g4HHJrDKtSeSmXM8Mp3MpYtu5AohXh8FsI4K9vLukHHHarJwwiySwGVtI5YPNRcOOoquMvBj9RqWGXtL02R9pX35NXVaW3UPHSM9+oUQ/daei6TMjsFYAsJGPQjkV2P0NNOmlBr9zlwvlK9NDaLJ5mnKHOTkVwtFFSls/JZqlizKDOOMYxivXpJcIweSBoAgVzQA4WjAsnRUqSRFs6quKkQbJAUxEu1ADUANQAsUAOaYCoAVAD9qYCoAVADd6BD1IRE81BskjpCuT8CnFCZYqQhUAKgDyJqkIiKQDHg0AOelABrw/qJgnCO2AaosWOUWR54N1C4ZRippkcHcGpiGIoAakA2aBjg0APQAqAHoAcUCHoAVMB6QCzQAqYHGeIOORmlgeTz7xxobiA3VuhYr+ZQOtc3WVZW5HS0dy3bWefQ5bkoV5rnSOu1teCz4bla28SRkHCyNtb7VXrIqenefAKOYM32qqqgFeSecVwao4ngrobZG1mKpjJ3HpULI7ZZiOcOTybxtZJF4nvNvHmYfj3Ir1+guctNHcY7oe/JwstRWGCOKZG3huJN3SpWUtttG2jWuMVGRobgxajpzRyNuVx2/vXPipVW5R0tqtrBfh+2he6D3KqyRvtMZxkYPtWvUWbFwZqUmm/KNrfaXG6sJfNtiOYUcellyO46d6xRSgm33+SVWplF4WGvIF19JLaOGWwfaZpFjdFydo7mp6ZxllS8BKVjxEq3FmtvarMVEe3cdwOcDGeR71ZGzc9ueyxpR5+A54WtGugNUv1ZZPLCoG6qDXO19ijmmD4Mtk1KKwG7q4CxEZyfc9q5dcNzwKK5yzIatdvMDFAcknBI7V3tNSorLJSeQNrGovbWiWtqfxCPW3tWyilSnukU2yaXBkJFkkf8Ulmz1rsRwlhHKnCTfJvPDiWq2Vq1zbxzjyzjYfyk+9cTUuXqM7lKXpJIH69DN9VBNbW6xrAwcZOd3Pt3q/TTW1xkyrUUuTi4mjvblZIAVCbpMOdox27Vz4xe95OhW0vJ10+4+midElG64TYwU9uvP7Um5JvjgdkVNrK6IQaYn1H1G8ld2WBPWo2XPbtSJyt9u0tX1z6m8geXHxx2ziq1FFVdfHu7A11rMQnS3DkncA5A4NaYaV7XMe+KZZuZvp9gHfoaqrr3t5Lksh/w9LJcsDvVY15cscACqo0brMfBg1SUV+TRXPifSLGHNsfqHHAVBx+9dp6yuCxE5cPp2otlmSwAL3W7zV2zMPJgz6YlPH3PvXK1Oondw3x8HSq0denXHL+TV+Fo8xFjz8GofR4qepnL4OX9Qfu4D5HfvXpzmIgVpAIJTQmyapU0iOSYWpER8UxD0gFTAakAhQAqYCoAVAD0AKmAqAFQIcU0IZjQ3gCKjOMd6h2SyWkGBVhElQAqAFQB5ERUhDGkBA5oAQoAkjNG4dT0PFJrKGjb+HdRE0QjY5cDiqFw8FnayaFGq5MgTpiGIoAiRSAVAyQoAegBCgQqAHoAegBUwFSAegBDmmBwubdZUKkZBHI96hJZWGNPDyeceLPCjQM11Zodh5dR2rkanSuD3R6OvptXu4kZPT4ANWgZztGRz81zr55oaXZ1K5rBt9RubUARmUGYLjCAsf6Vzv005YaM1csPkpWJN1crDEswkzk7oyB+9X/obLOIrktsuhFGI8a2s41qeSeFoycBSemBXW09cqa9kjO2rPdEzMsOAQBnNa1IrlEO2l3bSW8cEG5ZVUZHT74NY5Qkpbn0dajUQaUEPZAW148uT+IRn24os98MF0YJNteTTDUJZz6p5JGYbU3HJA9hWCcXvTfOAVUY9LCM99TcQXSQX0nmRlsAsc7c/NbXXF17o9lsPk0Pl3JkkRhC9q4C4boawpxjDKeGUNxaXyEJruKzhWInGB+UVzo1Stk2U453MyWu6pfS+mzhMa92I6129Lpq4cy5KpuT6Acc99IGSdivsQuM1u2VroglJ9kJ48w7kBk2/m96cX8Cccoq21p9VMqKjA59Wasdm1EYV7maiztoNNi3vMsW4YILCubZOVrwkdCOyKwcNQ1a1dClpBJPJ03H0rU6NPZF7pPBTZZn7USgEs9msSgjcB6N2f605uMJZL6o8ZYVhs45BErx+TPDwXHtjnNZZ24TXeS1txe7wdbq7jt9sdtA82R/L/rVUKnY8yeEUuXlgPU31i7BUJ5UZ7KecVupjRX55Kpysl0U7OMwHdPCSwIOQKvm9ywmWVrHZbvbiS5KgRsgHTdVdcIw5yaU2c4xckCMuwU9qc9nZL8hi0jVSiHcWPNYLZdslJ8GisLR5mVME/aubZb4XZgtsUVlnoOkWf0loqt+cjn4r0f0vRvT1bpdyPN6m71J8F7FdTBRkW2ngWRbRUsCbHpkRUAKmIVADUAKkAhTAegBqAFQA9MBUAKgQqYh+gpgczzVb5JYO8CY5NTSInamAqAFQAqAPJCKkIgetICLUALsDQA3cH2oAuabdNazqwJwT+1V2R3LPwSi8G/0y8W6gV8gE9V9qhXLPZKSSCKmrkQHoAiaAFSGKgBxQIegYqBCoAkKAFQAqAFQAqAHFMCEsSSDDDNJpPsaeAX/AOn7DzzL9PGWznJFUfpq85wW+vNeSzHptrDkxwopPXAqUa4R6QnZJrGR3t0A9KAfapYS6FufyZjxRob6jEwEaMp7nqPtXP1ELnP24wbdPbXFcvk8e1nTLjT7h45kKgdDVabTcX2dKCjZFOJSjUoyyr1U5wKJcrAlmE9wYhYS7ZEwT/MmORWSSwdSq2M1kMWkagq2RuAyATzWKyTzwXSmujhaxyM9z9WiMZztkZlHpX4/StDu2Y2sJYwsPov20RijErnc28FYie3yKonLL+0rnNSe1Daqpkk8+HZHIx9C44+1RrnHc8rgqUPZgET38sJ/6u0yOzLzWqNUZfayrG0ovrFvu9Vo+R06VeqJLyVueDhHqkE1ysUtsFidvUxbpU/RaWU+Qjdl4wV9Qvo4rzy7N8Io/OPep1Qco5kKdmJYRzsI3nnLT8sehY9anP2rESyEHLlh+zjtzwi7iPzDFYLJT8mmGOgzZWat60QrxxxWCd+14kSnLbwEItO4cyEMW5P2rPZqV1Eplbng6rYpj04B7cVQ75NkN5wuIFTjH7VbXKUvJZGWSk2meeuPL4rR+odfks3pExo7HG/kgcZpPW/A3evg6DSYxjcyk/Aqv9VOXCRB3hLTtDeSTIiY5/mIwBVkatRfxGPBnu1kYrs2mkaXFaAOVBkHT4rt6D6bGj3z5kcPU6l2vjoKgcV2DEOBRgeRU8ERjTAVACoEI0ANQA1AD0AKgBU8AKjACoAagBxQIVNCHpgQY1BslglEm489BQkDZaqZEVACoAVACoA8lIqQiBoAj96QDZoAYUAN/NQAd0DUzbzBXJI7/wC9UTWHksi88G5t5lkUMpyCKlGRFosA1YmIRFAETQAqQxUAPQA9ACoAcUAPQIVACoAVACoAcHNAD0wGxSaAgwqLRJHCWMYGeB/Sk1jnJJfBk9d8L2+rmSRZ1d/8gOcfFce3TO2yU6p5fwdXT6z0YqMo8Hnc/hK8guXRImByRtINURulKWyUcM32Srcd8WVm0LUrSTetvJkd1q6UW1yjNC2KeYsu2ZvTjzbHzMd/ymsc9Nn7co0/q8LkvOmoOp+l09Fk7F2zj+lRhoZSfueSD1i8AiLQde/iK3Txu0pbls449q6Ppe3bt4M/rpPKlyb5PDFveWas5milK+rnoatf0+qWJdFL+p3QzFcoB6r4PvIw30935qD+WROf3FRei2/aTr+o5+4yV7o99bO3mRISPaq2nE0LUxkCLiOVSVeEfYVKMg3nCGASXMYn/BhZgGc9FqblwNPyjSR6f9HfeSSsvQqyjtWK6b28HRoeY8mps9GujteK0JUjrkDNY3ptRbDhGaeppjLGQiLG8hIQ2bAHp3H9Kxz0F8e0RWoqlzuCkWi35TBjiUH/AN+auX0XUyeeDLLW0p8MY6FfmZVXylXuc1OP0bUbtrwH66rGTrJ4Zmbl7tBx0Eea1w+hyiuZr+xWvqcV1EhbeGSvE9yWyeCg21OP0dfzyyOf1H/6xL0Ph+yiOWDyEf52rZV9K00HnGTLZr7ZL4L8NhBFzHCin/41thp64fbFIyu6b7ZaSIDgCrcFbbOqipCySxTAVACoAY0CFQA2aAFQAqAFQgFTAVACoARoAVADUCHpoBxTERJ4pMCIBYjFQXJJltFCrgVYiJKgBUAKgBUAKgDyidGRzmpCOJNAETSAjjPPtQAu9ACoAdG2PuX/APVIEzVeHtWyBDJ+hz0qjG1lq5RrY5Nyg1amQaOmc1IQjQA2KQCoGKgB6AHoAcUCFQAqAFQA9ADUAKgY+aBEqMgNjNAHOWNZEKsMg8EVCcFOLi+hptPKOKWkUK4hQIT1IHWqq9PCtfw+CcrJS7E9qj5LDJ96m60++wU2ji2nxkEEcH4o2Ie9nCPRoUd2Pq3HIBHC/aqYabY285z/AILJ6hySWOiMunBceSiFu+falbGf/wCvsITT+4sJaIoGVya04Kn2dCgHAGBTIlK5YrcJD5LMHGSy9FrLbqNlka9r5L4VboOWSle6TFcIT5eTipWYlB7Qre2XuMRe+HZZZWjktyCT1UZrzcrb4T2uPJ3V6DhlMpXHgS+BDQeXIh/+3KMf1rrxqm4KSMi1UYSwy7o3hy+gvo2ubdlVSOh3DrWOddqmljybpaup1PD5PQ4oAMYHFdxdHnpS5LUcVTwVZOqringY4WksgxbcmjkOMC2U8BklspJCHC0wJAUwFigQqAFQA1NAMaAF2pANQAqAF3oARoAamgHoAVACoAVAhUxCpgInApNgkcwdzYqvskWok2jNTSwROlSAVACoAVACoAVAHmmqKBI2B3qQgcaAIGkBEd6AEaAFQA9AHW2dluBtOKqs6Jx7N/pEjvbpuYnioRGwsn5avXRBkhQIZqBkaAHpDFQA9Ah6AFR4GPQIVAD0AKkA1MBUDHFIRIUwFQAqAI0gFQMVDAgetQ8jQxqYETSYFNWPnvzWCuTd0smlr2o6HrWuPZU+iDIvJ2jNQcI8vA8vg5bV2dKhW268scvuEqjceKljLHJ4O6gCrio7LUhE6BC7UAIUAPTQDigB6AGpAKgBqBiFNCGoAY0AKkA1AC70wHPWgBqAGNACoAegBUAIUITFTEKmIg1VsmicH5xTiJlkdKmIegBUAKgBUAKgBUAf/9k='  },
  {
    id: 8, categoria: 'Massas', key: 'massas',
    nome: 'Pappardelle de Funghi',
    desc: 'Ampla massa fresca com mix de funghi, manteiga de sálvia e raspas de limão siciliano.',
    preco: '64,00', badge: null, tags: ['Vegetariano', 'Trufado'], destaque: false,
    img: 'https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=800&q=80',
  },
  {
    id: 9, categoria: 'Massas', key: 'massas',
    nome: 'Risoto de Ossobuco',
    desc: 'Risoto cremoso de açafrão com ossobuco desfiado, gremolata e parmesão envelhecido.',
    preco: '88,00', badge: null, tags: ['Açafrão', 'Cremoso'], destaque: false,
    img: 'https://images.unsplash.com/photo-1476124369491-e7addf5db371?w=800&q=80',
  },
  {
    id: 10, categoria: 'Sobremesas', key: 'sobremesas',
    nome: 'Crème Brûlée de Baunilha',
    desc: 'Clássico francês com baunilha de Madagáscar, caramelizado na hora à sua mesa.',
    preco: '38,00', badge: 'Clássico', tags: ['Flamejado', 'Sem glúten'], destaque: true,
    img: 'https://images.unsplash.com/photo-1470124182917-cc6e71b22ecc?w=800&q=80',
  },
  {
    id: 11, categoria: 'Sobremesas', key: 'sobremesas',
    nome: 'Petit Gâteau de Cacau 70%',
    desc: 'Bolinho quente de chocolate belga com coração derretido e sorvete de creme artesanal.',
    preco: '42,00', badge: null, tags: ['Quente', 'Chocolate'], destaque: false,
    img: 'https://images.unsplash.com/photo-1624353365286-3f8d62daad51?w=800&q=80',
  },
  {
    id: 12, categoria: 'Sobremesas', key: 'sobremesas',
    nome: 'Panna Cotta de Maracujá',
    desc: 'Levíssima panna cotta italiana com calda de maracujá fresco e crocante de amêndoas.',
    preco: '34,00', badge: null, tags: ['Leve', 'Frutas'], destaque: false,
    img: 'https://images.unsplash.com/photo-1488477181946-6428a0291777?w=800&q=80',
  },
]

const pratosFiltrados = computed(() =>
  pratos.filter(p => p.key === activeTab.value),
)

// ── Intersection Observer ──
let observer

onMounted(() => {
  observer = new IntersectionObserver(
    entries => entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible')
        observer.unobserve(e.target)
      }
    }),
    { threshold: 0.12 },
  )
  ;[eyebrow.value, headerRef.value, tabsRef.value, ctaRef.value,
    deliveryEyebrow.value, deliveryContent.value, deliveryImg.value]
    .forEach(el => el && observer.observe(el))
})

onUnmounted(() => observer?.disconnect())
</script>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,200;0,9..144,300;0,9..144,400;1,9..144,200;1,9..144,300&family=Outfit:wght@300;400;500&display=swap');

$amber:      #e8a04a;
$amber-dim:  rgba(232, 160, 74, 0.12);
$cream:      #f5ede0;
$cream-dim:  rgba(245, 237, 224, 0.55);
$cream-pale: rgba(245, 237, 224, 0.22);
$bg:         #0e0b08;
$surface:    #141009;
$border:     rgba(255, 200, 100, 0.10);
$serif:      'Fraunces', Georgia, serif;
$sans:       'Outfit', sans-serif;

// ── REVEAL ──
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.85s ease, transform 0.85s ease;
  &.visible { opacity: 1; transform: none; }
}

// ── CARDÁPIO ──
.cardapio {
  background: $surface;
  padding: 120px 0 100px;
  position: relative;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    bottom: 0; left: 50%;
    transform: translateX(-50%);
    width: 800px; height: 400px;
    background: radial-gradient(ellipse, rgba(232,160,74,0.04) 0%, transparent 70%);
    pointer-events: none;
  }
}

.cardapio-eyebrow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.25rem;
  margin-bottom: 48px;
}

.linha {
  display: block;
  width: 56px; height: 1px;
  background: linear-gradient(to right, transparent, $amber);
  &:last-child { background: linear-gradient(to left, transparent, $amber); }
}

.eyebrow-text {
  font-family: $sans;
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: $amber;
}

.cardapio-header {
  text-align: center;
  margin-bottom: 64px;
  padding: 0 1.5rem;
}

.cardapio-title {
  font-family: $serif;
  font-size: clamp(2.25rem, 4vw, 3.5rem);
  font-weight: 300;
  line-height: 1.15;
  color: $cream;
  margin-bottom: 20px;
  em { font-style: italic; color: $amber; font-weight: 200; }
}

.cardapio-subtitle {
  font-family: $sans;
  font-size: 0.9rem;
  font-weight: 300;
  line-height: 1.85;
  color: $cream-dim;
  max-width: 480px;
  margin: 0 auto;
  @media (max-width: 600px) { br { display: none; } }
}

// ── TABS ──
.tabs-wrap {
  display: flex;
  justify-content: center;
  margin-bottom: 56px;
  padding: 0 1.5rem;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
  &::-webkit-scrollbar { display: none; }
}

.tabs {
  display: inline-flex;
  border: 1px solid $border;
  border-radius: 3px;
  overflow: hidden;
  flex-shrink: 0;
}

.tab-btn {
  font-family: $sans;
  font-size: 0.72rem;
  font-weight: 400;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 0.75rem 1.75rem;
  background: transparent;
  color: $cream-pale;
  border: none;
  border-right: 1px solid $border;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: background 0.3s ease, color 0.3s ease;

  &:last-child { border-right: none; }
  &:hover { color: $cream-dim; background: rgba(255,255,255,0.03); }
  &--active { background: $amber-dim; color: $amber; }
  .tab-icon { font-size: 0.9rem; }

  @media (max-width: 480px) {
    padding: 0.75rem 1.1rem;
    .tab-icon { display: none; }
  }
}

// ── GRID ──
.grid-container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 40px;
  @media (max-width: 600px) { padding: 0 16px; }
}

.pratos-row { gap: 0; }

.prato-card {
  margin: 12px;
  background: $bg;
  border: 1px solid $border;
  border-radius: 3px;
  overflow: hidden;
  transition: transform 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
  cursor: default;

  &:hover {
    transform: translateY(-6px);
    box-shadow: 0 24px 48px rgba(0,0,0,0.4);
    border-color: rgba(232, 160, 74, 0.22);
    .prato-img { transform: scale(1.06); }
  }

  &--destaque { border-color: rgba(232, 160, 74, 0.2); }
}

.prato-img-wrap { position: relative; height: 220px; overflow: hidden; }

.prato-img {
  width: 100%; height: 100%;
  background-size: cover;
  background-position: center;
  will-change: transform;
  backface-visibility: hidden;
  transition: transform 0.7s ease;
}

.prato-img-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to top, rgba(14,11,8,0.7) 0%, transparent 55%);
}

.prato-badge {
  position: absolute;
  top: 14px; left: 14px;
  font-family: $sans;
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  padding: 5px 12px;
  background: $amber;
  color: $bg;
  border-radius: 2px;
}

.prato-info { padding: 24px 28px 28px; }

.prato-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.prato-categoria {
  font-family: $sans;
  font-size: 0.6rem;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: $amber;
}

.prato-preco {
  font-family: $serif;
  font-size: 1.1rem;
  font-weight: 300;
  color: $cream;
}

.prato-nome {
  font-family: $serif;
  font-size: 1.3rem;
  font-weight: 300;
  color: $cream;
  margin-bottom: 10px;
  line-height: 1.2;
}

.prato-desc {
  font-family: $sans;
  font-size: 0.8rem;
  font-weight: 300;
  line-height: 1.8;
  color: $cream-pale;
  margin-bottom: 20px;
}

.prato-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.prato-tags { display: flex; flex-wrap: wrap; gap: 6px; }

.tag {
  font-family: $sans;
  font-size: 0.58rem;
  font-weight: 400;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 4px 10px;
  border: 1px solid $border;
  border-radius: 2px;
  color: $cream-pale;
}

.btn-adicionar {
  width: 32px; height: 32px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: $amber-dim;
  border: 1px solid rgba(232, 160, 74, 0.25);
  border-radius: 2px;
  color: $amber;
  cursor: pointer;
  transition: background 0.3s, border-color 0.3s;

  &:hover { background: $amber; border-color: $amber; color: $bg; }
}

// ── CTA ──
.cardapio-cta {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  margin-top: 72px;
  padding: 0 1.5rem;
}

.cta-hint {
  font-family: $serif;
  font-size: 0.85rem;
  font-style: italic;
  color: $cream-pale;
  letter-spacing: 0.05em;
}

.btn-delivery-cta {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: $sans;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 0.85rem 2.5rem;
  background: $amber;
  color: $bg;
  border: none;
  border-radius: 2px;
  cursor: pointer;
  transition: opacity 0.3s;
  &:hover { opacity: 0.85; }
}

.btn-cardapio-full {
  font-family: $sans;
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  padding: 0.6rem 1.5rem;
  background: transparent;
  color: $cream-pale;
  border: 1px solid $border;
  border-radius: 2px;
  cursor: pointer;
  transition: color 0.3s, border-color 0.3s;
  &:hover { color: $cream; border-color: rgba(245, 237, 224, 0.3); }
}

// ── DELIVERY ──
.delivery {
  background: $bg;
  padding: 120px 0 100px;
  overflow: hidden;
  position: relative;

  &::before {
    content: '';
    position: absolute;
    top: 20%; right: 0;
    width: 400px; height: 600px;
    background: radial-gradient(ellipse, rgba(232,160,74,0.04) 0%, transparent 70%);
    pointer-events: none;
  }
}

.delivery-row {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 48px;
  @media (max-width: 960px) { padding: 0; flex-direction: column-reverse; }
}

.delivery-content {
  padding: 0 72px 0 48px;
  @media (max-width: 960px) { padding: 56px 32px 64px; }
}

.delivery-title {
  font-family: $serif;
  font-size: clamp(2.25rem, 3.5vw, 3.25rem);
  font-weight: 300;
  line-height: 1.15;
  color: $cream;
  margin-bottom: 28px;
  em { font-style: italic; color: $amber; font-weight: 200; }
}

.delivery-divider {
  width: 40px; height: 1px;
  background: $amber;
  opacity: 0.5;
  margin-bottom: 32px;
}

.delivery-lead {
  font-family: $serif;
  font-size: 1.05rem;
  font-weight: 300;
  font-style: italic;
  line-height: 1.85;
  color: $cream-dim;
  margin-bottom: 20px;
}

.delivery-body {
  font-family: $sans;
  font-size: 0.875rem;
  font-weight: 300;
  line-height: 1.9;
  color: rgba(245, 237, 224, 0.4);
  margin-bottom: 40px;
}

.delivery-beneficios {
  list-style: none;
  display: flex;
  flex-direction: column;
  margin-bottom: 44px;
  border-top: 1px solid $border;
}

.beneficio-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 18px 0;
  border-bottom: 1px solid $border;
}

.beneficio-text { display: flex; flex-direction: column; gap: 3px; }

.beneficio-label {
  font-family: $sans;
  font-size: 0.8rem;
  font-weight: 500;
  color: $cream;
  letter-spacing: 0.04em;
}

.beneficio-desc {
  font-family: $sans;
  font-size: 0.75rem;
  font-weight: 300;
  color: $cream-pale;
  line-height: 1.6;
}

.apps-hint {
  font-family: $sans;
  font-size: 0.65rem;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: $cream-pale;
  margin-bottom: 14px;
}

.apps-row { display: flex; gap: 10px; flex-wrap: wrap; }

.app-btn {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.65rem 1.1rem;
  background: $surface;
  border: 1px solid $border;
  border-radius: 3px;
  cursor: pointer;
  transition: border-color 0.3s, background 0.3s;

  &:hover {
    border-color: rgba(232, 160, 74, 0.3);
    background: rgba(232, 160, 74, 0.05);
  }
}

.app-logo-wrap {
  width: 36px; height: 36px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  padding: 7px;
}

.app-logo { width: 100%; height: 100%; object-fit: contain; }

.app-info { display: flex; flex-direction: column; align-items: flex-start; gap: 1px; }

.app-sub {
  font-family: $sans;
  font-size: 0.55rem;
  font-weight: 300;
  letter-spacing: 0.1em;
  color: $cream-pale;
  text-transform: uppercase;
}

.app-name {
  font-family: $sans;
  font-size: 0.78rem;
  font-weight: 500;
  color: $cream;
  letter-spacing: 0.02em;
}

.delivery-img-wrap {
  position: relative;
  height: 680px;
  overflow: hidden;
  @media (max-width: 960px) { height: 380px; }
}

.delivery-img {
  width: 100%; height: 100%;
  background-image: url('https://images.unsplash.com/photo-1565299507177-b0ac66763828?w=1200&q=85');
  background-size: cover;
  background-position: center;
  transform: scale(1.04);
  will-change: transform;
  backface-visibility: hidden;
  transition: transform 8s ease;
  .delivery-img-wrap:hover & { transform: scale(1.08); }
}

.delivery-img-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(14,11,8,0.5) 0%, transparent 50%, rgba(14,11,8,0.3) 100%);
}

.float-card {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  background: rgba(14, 11, 8, 0.88);
  backdrop-filter: blur(12px);
  border: 1px solid $border;
  border-radius: 3px;

  div { display: flex; flex-direction: column; gap: 3px; }

  &--top    { top: 40px; right: 32px; animation: floatUp 3s ease-in-out infinite; }
  &--bottom { bottom: 40px; left: 32px; animation: floatUp 3s ease-in-out infinite 1.5s; }
}

.float-label {
  font-family: $sans;
  font-size: 0.6rem;
  font-weight: 300;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: $cream-pale;
}

.float-value {
  font-family: $serif;
  font-size: 1.1rem;
  font-weight: 300;
  color: $amber;
  line-height: 1;
}

@keyframes floatUp {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-8px); }
}

// ══ FOOTER ════════════════════════════════════════════════════════════════
.footer {
  background: #080604;
  border-top: 1px solid $border;
}

.footer-top { padding: 80px 0 64px; }

.footer-row {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 48px;
  @media (max-width: 960px) { padding: 0 24px; }
}

.footer-brand {
  padding-right: 48px;
  @media (max-width: 960px) { padding-right: 0; margin-bottom: 48px; }
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 20px;
}

.footer-logo-text {
  font-family: $serif;
  font-size: 1.45rem;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: $amber;
}

.footer-tagline {
  font-family: $serif;
  font-size: 0.95rem;
  font-weight: 300;
  line-height: 1.75;
  color: $cream-pale;
  margin-bottom: 28px;
  em { font-style: italic; color: rgba(232,160,74,0.6); }
}

.footer-social { display: flex; gap: 10px; }

.social-btn {
  width: 36px; height: 36px;
  display: flex; align-items: center; justify-content: center;
  border: 1px solid $border;
  border-radius: 2px;
  color: $cream-pale;
  text-decoration: none;
  transition: border-color 0.3s, color 0.3s, background 0.3s;

  &:hover {
    border-color: rgba(232,160,74,0.4);
    color: $amber;
    background: rgba(232,160,74,0.06);
  }

  :deep(svg) { display: block; }
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding-right: 24px;
  @media (max-width: 960px) { margin-bottom: 40px; }
}

.footer-col-title {
  font-family: $sans;
  font-size: 0.62rem;
  font-weight: 500;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: $amber;
  margin-bottom: 6px;
}

.footer-link {
  font-family: $sans;
  font-size: 0.8rem;
  font-weight: 300;
  color: $cream-pale;
  text-decoration: none;
  transition: color 0.3s;
  &:hover { color: $cream; }
}

.horario-item { display: flex; flex-direction: column; gap: 3px; }

.horario-dias {
  font-family: $sans;
  font-size: 0.78rem;
  font-weight: 400;
  color: $cream-dim;
}

.horario-horas {
  font-family: $sans;
  font-size: 0.72rem;
  font-weight: 300;
  color: $cream-pale;
}

.contato-item {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.contato-icon {
  color: $amber;
  opacity: 0.7;
  margin-top: 2px;
  flex-shrink: 0;
  :deep(svg) { display: block; }
}

.contato-text { display: flex; flex-direction: column; gap: 2px; }

.contato-label {
  font-family: $sans;
  font-size: 0.6rem;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: $cream-pale;
}

.contato-valor {
  font-family: $sans;
  font-size: 0.78rem;
  font-weight: 300;
  color: $cream-dim;
  text-decoration: none;
  transition: color 0.3s;
  &:hover { color: $cream; }
}

.footer-bottom {
  border-top: 1px solid $border;
  padding: 24px 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;

  @media (max-width: 600px) {
    flex-direction: column;
    padding: 24px;
    text-align: center;
  }
}

.footer-copy {
  font-family: $sans;
  font-size: 0.68rem;
  font-weight: 300;
  letter-spacing: 0.06em;
  color: rgba(245,237,224,0.18);
}

.footer-bottom-links { display: flex; align-items: center; gap: 0.75rem; }

.footer-bottom-link {
  font-family: $sans;
  font-size: 0.68rem;
  font-weight: 300;
  color: rgba(245,237,224,0.18);
  text-decoration: none;
  transition: color 0.3s;
  &:hover { color: $cream-pale; }
}

.footer-sep { font-size: 0.68rem; color: rgba(245,237,224,0.12); }
</style>