<script setup>
import { computed } from 'vue'
import { useRoute } from '#imports'   // 👈 Nuxt import

const route = useRoute()
const isHome = computed(() => route?.path === '/')
</script>

<template>
  <main class="wrap">
    <!-- HOME (se muestra solo en "/") -->
    <section v-show="isHome" class="home">
      <h1>Ejercicios, varios de .vue</h1>
      <div class="grid">
        <NuxtLink v-for="n in 15" :key="n" class="card" :to="`/leccion_${n}`">
          <strong>Lección {{ n }}</strong>
          <span>Ir →</span>
        </NuxtLink>
      </div>
    </section>

    <!-- PÁGINAS (lecciones) - SIEMPRE renderiza -->
    <NuxtPage />
  </main>
</template>

<style scoped>
.wrap{max-width:1000px;margin:0 auto;padding:2rem 1rem;font-family:system-ui,sans-serif}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:1rem}
.card{padding:1rem;border:1px solid #e5e7eb;border-radius:12px;text-decoration:none;display:flex;flex-direction:column;gap:.35rem}
.card:hover{box-shadow:0 6px 18px rgba(0,0,0,.08)}
</style>
