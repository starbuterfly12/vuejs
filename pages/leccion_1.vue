<template>
  <section class="page">
    <div class="wrap">
      <h1>Hola inge, bienvenido a mi presentacion!</h1>
    </div>

    <NuxtLink to="/" class="back-btn">← Volver al índice</NuxtLink>
  </section>
</template>

<style scoped>
.page{
  min-height: 100vh;          /* ocupa toda la altura */
  display: flex;
  flex-direction: column;     /* contenido arriba, botón abajo */
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.wrap { 
  max-width: 800px; 
  margin: 0 auto; 
  padding: 0; 
}

/* botón con pinta */
.back-btn{
  position: sticky;
  bottom: 1.5rem;        /* 🔹 distancia al borde inferior: súbelo/bájalo aquí */
  align-self: flex-start;
  padding: .65rem 1rem;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-decoration: none;
  font-weight: 600;
  background: white;     /* por si pasa sobre contenido */
}
.back-btn:hover{
  transform: translateY(-1px);
  box-shadow: 0 6px 18px rgba(0,0,0,.08);
  background: rgba(17,24,39,.04);
}

@media (prefers-color-scheme: dark){
  .back-btn{ border-color:#374151; }
  .back-btn:hover{ background: rgba(255,255,255,.06); }
}
</style>

