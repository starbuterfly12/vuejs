<script setup>
import { ref } from 'vue'

const awesome = ref(true)
function toggle() {
  awesome.value = !awesome.value
}
</script>

<template>
  <section class="page">
    <div class="wrap">
      <button class="cta" @click="toggle">Toggle</button>

      <h1 v-if="awesome">Presioname si te atreves jijiji</h1>
      <h1 v-else>Caíste, metido</h1>
    </div>

    <NuxtLink to="/" class="back-btn">← Volver al índice</NuxtLink>
  </section>
</template>

<style scoped>
.page{
  min-height:100vh;
  display:flex; flex-direction:column;
  max-width:900px; margin:0 auto; padding:2rem 1rem;
}
.wrap{ max-width:800px; margin:0 auto; display:flex; gap:1rem; align-items:center; }

/* botón principal */
.cta{
  padding:.7rem 1rem;
  border:1px solid #e5e7eb;
  border-radius:12px;
  background:white;
  font-weight:600;
  cursor:pointer;
  transition:transform .06s ease, box-shadow .12s ease, background .12s ease;
}
.cta:hover{
  transform:translateY(-1px);
  box-shadow:0 6px 18px rgba(0,0,0,.08);
  background:rgba(17,24,39,.04);
}

/* botón “volver” abajo pero visible */
.back-btn{
  position: sticky;
  bottom: 1.5rem;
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
  .cta, .back-btn{ border-color:#374151; background:#0b0f19; color:#e5e7eb; }
  .cta:hover, .back-btn:hover{ background: rgba(255,255,255,.06); }
}
</style>
