<script setup>
import { ref, computed } from 'vue'

let id = 0

const newTodo = ref('')
const hideCompleted = ref(false)
const todos = ref([
  { id: id++, text: 'Learn HTML', done: true },
  { id: id++, text: 'Learn JavaScript', done: true },
  { id: id++, text: 'Learn Vue', done: false }
])

const filteredTodos = computed(() => {
  return hideCompleted.value
    ? todos.value.filter((t) => !t.done)
    : todos.value
})

function addTodo() {
  todos.value.push({ id: id++, text: newTodo.value, done: false })
  newTodo.value = ''
}

function removeTodo(todo) {
  todos.value = todos.value.filter((t) => t !== todo)
}
</script>

<template>
  <section class="page">
    <div class="wrap">
      <form @submit.prevent="addTodo">
        <input v-model="newTodo" required placeholder="Escribe algo" />
        <button>Agregalo</button>
      </form>

      <ul>
        <li v-for="todo in filteredTodos" :key="todo.id">
          <label>
            <input type="checkbox" v-model="todo.done" />
            <span :class="{ done: todo.done }">{{ todo.text }}</span>
          </label>
          <button @click="removeTodo(todo)">X</button>
        </li>
      </ul>

      <button @click="hideCompleted = !hideCompleted">
        {{ hideCompleted ? 'Show all' : 'Hide completed' }}
      </button>
    </div>

    <!-- ÚNICO botón con estilo -->
    <NuxtLink to="/" class="back-btn">← Volver al índice</NuxtLink>
  </section>
</template>

<style scoped>
/* layout simple, sin estilos visuales extra */
.page{
  min-height:100vh;
  display:flex; flex-direction:column;
  max-width:900px; margin:0 auto; padding:2rem 1rem;
}
.wrap{ max-width:800px; margin:0 auto; }

/* tachado cuando está done */
.done { text-decoration: line-through; opacity:.7; }

/* ===== Estilos SOLO para el botón "Volver" ===== */
.back-btn{
  position: sticky;
  bottom: 1.5rem;     /* súbelo/bájalo aquí */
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
