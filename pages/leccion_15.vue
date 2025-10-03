<script setup>
import { onMounted } from 'vue'

let confetti = null

onMounted(async () => {
  // Import dinámico para evitar SSR
  const { default: JSConfetti } = await import('js-confetti')
  confetti = new JSConfetti()
})

function showConfetti() {
  confetti?.addConfetti()
}
</script>

<template>
  <client-only>
    <section class="page">
      <div class="wrap">
        <h1 @click="showConfetti">🎉 Sonría que se ve mejor!</h1>
      </div>

      <!-- único con estilo -->
      <NuxtLink to="/" class="back-btn">← Volver al índice</NuxtLink>
    </section>
  </client-only>
</template>

<style scoped>
.page{
  min-height:100vh;
  display:flex; flex-direction:column;
  max-width:900px; margin:0 auto; padding:2rem 1rem;
}
.wrap { max-width: 800px; margin: 0 auto; padding: 2rem 1rem; }
h1 { text-align: center; cursor: pointer; margin-top: 3em; }

/* botón “Volver” abajo pero visible */
.back-btn{
  position: sticky;
  bottom: 1.5rem;         /* ajusta si lo quieres más arriba/abajo */
  align-self: flex-start;
  padding: .65rem 1rem;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-decoration: none;
  font-weight: 600;
  background: white;
  z-index: 1;
  transition: transform .06s ease, box-shadow .12s ease, background .12s ease;
}
.back-btn:hover{
  transform: translateY(-1px);
  box-shadow: 0 6px 18px rgba(0,0,0,.08);
  background: rgba(17,24,39,.04);
}
@media (prefers-color-scheme: dark){
  .back-btn{ border-color:#374151; background:#0b0f19; color:#e5e7eb; }
  .back-btn:hover{ background: rgba(255,255,255,.06); }
}
</style>
