<template>
  <section class="sobre" id="sobre">

    <!-- Eyebrow -->
    <div class="sobre-eyebrow reveal" ref="eyebrow">
      <span class="linha" />
      <span class="eyebrow-text">Nossa História</span>
      <span class="linha" />
    </div>

    <v-container class="pa-0" fluid>
      <v-row class="sobre-row" no-gutters>

        <!-- Imagem -->
        <v-col class="pa-0" cols="12" md="6">
          <div class="sobre-image-wrap reveal" ref="imgWrap">
            <div class="sobre-image" />
            <div class="sobre-image-overlay" />
            <!-- Badge flutuante -->
            <div class="sobre-badge">
              <span class="badge-number">2009</span>
              <span class="badge-label">Fundado em</span>
            </div>
          </div>
        </v-col>

        <!-- Conteúdo -->
        <v-col class="pa-0" cols="12" md="6">
          <div class="sobre-content reveal" ref="content">

            <h2 class="sobre-title">
              Nascemos do fogo.<br>
              <em>Vivemos pelo sabor.</em>
            </h2>

            <div class="sobre-divider" />

            <p class="sobre-lead">
              Em uma noite de 2009, entre brasas acesas e o aroma inconfundível
              de lenha, nasceu a ideia que mudaria a forma como São Paulo
              experimenta a carne.
            </p>

            <p class="sobre-body">
              O Brasa não é apenas um restaurante — é um ritual. Cada corte
              é escolhido à mão nas melhores fazendas do sul do país.
              Cada chama é controlada por mãos que entendem que o fogo
              não se apressam — ele transforma.
            </p>

            <p class="sobre-body">
              Da mesa ao delivery, carregamos a mesma obsessão: que o primeiro
              sabor seja inesquecível, e o último desperte a vontade de voltar.
            </p>

            <!-- Stats -->
            <div class="sobre-stats">
              <div v-for="stat in stats" :key="stat.label" class="stat-item">
                <span class="stat-number">{{ stat.number }}</span>
                <span class="stat-label">{{ stat.label }}</span>
              </div>
            </div>

            <button class="btn-sobre">Conheça o cardápio →</button>

          </div>
        </v-col>

      </v-row>
    </v-container>

  </section>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const eyebrow = ref(null)
const imgWrap = ref(null)
const content = ref(null)

const stats = [
  { number: '15+', label: 'Anos de fogo' },
  { number: '40k', label: 'Mesas servidas' },
  { number: '98%', label: 'Satisfação' },
]

// Intersection Observer para animações de entrada
let observer

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.15 },
  )

  ;[eyebrow.value, imgWrap.value, content.value].forEach((el) => {
    if (el) observer.observe(el)
  })
})

onUnmounted(() => observer?.disconnect())
</script>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,200;0,9..144,300;0,9..144,400;1,9..144,200;1,9..144,300&family=Outfit:wght@300;400;500&display=swap');

$amber:      #e8a04a;
$amber-dim:  rgba(232, 160, 74, 0.12);
$amber-glow: rgba(232, 160, 74, 0.06);
$cream:      #f5ede0;
$cream-dim:  rgba(245, 237, 224, 0.55);
$cream-pale: rgba(245, 237, 224, 0.25);
$bg:         #0e0b08;
$border:     rgba(255, 200, 100, 0.10);
$serif:      'Fraunces', Georgia, serif;
$sans:       'Outfit', sans-serif;

// ── REVEAL ANIMATION ──
.reveal {
  opacity: 0;
  transform: translateY(36px);
  transition: opacity 0.9s ease, transform 0.9s ease;

  &.visible {
    opacity: 1;
    transform: none;
  }

  &:nth-child(2) { transition-delay: 0.15s; }
  &:nth-child(3) { transition-delay: 0.3s; }
}

// ── SEÇÃO ──
.sobre {
  background: $bg;
  padding: 120px 0 100px;
  overflow: hidden;
  position: relative;

  // Glow sutil de fundo
  &::before {
    content: '';
    position: absolute;
    top: 30%;
    left: 35%;
    width: 500px;
    height: 500px;
    background: radial-gradient(circle, rgba(232, 160, 74, 0.05) 0%, transparent 70%);
    pointer-events: none;
  }
}

// ── EYEBROW ──
.sobre-eyebrow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.25rem;
  margin-bottom: 72px;
}

.linha {
  display: block;
  width: 56px;
  height: 1px;
  background: linear-gradient(to right, transparent, $amber);

  &:last-child {
    background: linear-gradient(to left, transparent, $amber);
  }
}

.eyebrow-text {
  font-family: $sans;
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: $amber;
}

// ── ROW ──
.sobre-row {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 48px;

  @media (max-width: 960px) { padding: 0; }
}

// ── IMAGEM ──
.sobre-image-wrap {
  position: relative;
  height: 680px;
  overflow: hidden;

  @media (max-width: 960px) { height: 400px; }
}

.sobre-image {
  width: 100%;
  height: 100%;
  background-image: url('https://images.unsplash.com/photo-1558030006-450675393462?w=1200&q=85');
  background-size: cover;
  background-position: center;
  transform: scale(1.04);
  transition: transform 8s ease;
  will-change: transform;
  backface-visibility: hidden;

  .sobre-image-wrap:hover & { transform: scale(1.08); }
}

.sobre-image-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(14, 11, 8, 0.25) 0%,
    transparent 50%,
    rgba(14, 11, 8, 0.55) 100%
  );
}

// ── BADGE ──
.sobre-badge {
  position: absolute;
  bottom: 40px;
  right: -0.1px;
  background: $bg;
  border: 1.5px solid #e8a14a48;
  border-right: none;
  padding: 1.25rem 1.75rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;

  @media (max-width: 960px) {
    bottom: 24px;
    right: 0;
    border-right: 1px solid $border;
  }
}

.badge-number {
  font-family: $serif;
  font-size: 2rem;
  font-weight: 300;
  color: $amber;
  line-height: 1;
}

.badge-label {
  font-family: $sans;
  font-size: 0.6rem;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: $cream-pale;
}

// ── CONTEÚDO ──
.sobre-content {
  padding: 0 64px 0 72px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 100%;

  @media (max-width: 960px) { padding: 56px 32px 64px; }
}

// ── TÍTULO ──
.sobre-title {
  font-family: $serif;
  font-size: clamp(2.25rem, 3.5vw, 3.25rem);
  font-weight: 300;
  line-height: 1.15;
  color: $cream;
  margin-bottom: 28px;

  em {
    font-style: italic;
    color: $amber;
    font-weight: 200;
  }
}

// ── DIVIDER ──
.sobre-divider {
  width: 40px;
  height: 1px;
  background: $amber;
  opacity: 0.5;
  margin-bottom: 32px;
}

// ── TEXTO ──
.sobre-lead {
  font-family: $serif;
  font-size: 1.05rem;
  font-weight: 300;
  font-style: italic;
  line-height: 1.85;
  color: $cream-dim;
  margin-bottom: 24px;
}

.sobre-body {
  font-family: $sans;
  font-size: 0.875rem;
  font-weight: 300;
  line-height: 1.9;
  color: rgba(245, 237, 224, 0.45);
  margin-bottom: 20px;

  &:last-of-type { margin-bottom: 0; }
}

// ── STATS ──
.sobre-stats {
  display: flex;
  gap: 0;
  margin: 44px 0 40px;
  border-top: 1px solid $border;
  border-bottom: 1px solid $border;
  padding: 28px 0;
}

.stat-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  position: relative;

  &:not(:last-child)::after {
    content: '';
    position: absolute;
    right: 0;
    top: 10%;
    height: 80%;
    width: 1px;
    background: $border;
  }
}

.stat-number {
  font-family: $serif;
  font-size: 2rem;
  font-weight: 300;
  color: $amber;
  line-height: 1;
}

.stat-label {
  font-family: $sans;
  font-size: 0.65rem;
  font-weight: 400;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: $cream-pale;
}

// ── BOTÃO ──
.btn-sobre {
  align-self: flex-start;
  font-family: $sans;
  font-size: 0.72rem;
  font-weight: 400;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  padding: 0.85rem 2rem;
  background: transparent;
  color: $amber;
  border: 1px solid rgba(232, 160, 74, 0.4);
  border-radius: 2px;
  cursor: pointer;
  transition: background 0.3s ease, border-color 0.3s ease, color 0.3s ease;

  &:hover {
    background: $amber;
    border-color: $amber;
    color: $bg;
  }
}
</style>