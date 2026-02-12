<script setup>
import { ref } from 'vue';
import TodoInput from './components/TodoInput.vue';
import TodoList from './components/TodoList.vue';

const todos = ref([])

let nextId = 1

function addTodo(text) {
  todos.value.unshift({ id: crypto.randomUUID(), text, done: false })
}

function deleteTodo(id) {
  todos.value = todos.value.filter((t) => t.id !== id)
}

function toggleTodo(id) {
  todos.value = todos.value.map((t) => t.id === id ? { ...t, done: !t.done } : t )
}
</script>

<template>
  <div class="min-h-full bg-linear-to-br from-slate-900 via-indigo-900 to-fuchsia-900 px-4 py-10">
    <div class="mx-auto w-full max-w-xl glass rounded-[28px] p-6 sm:p-7">
        <h1 class="text-xl font-semibold">TODO</h1>
    
      <div class="mt-6">
        <TodoInput @click="addTodo"/>
        <TodoList :todos="todos" @delete="deleteTodo" @toggle="toggleTodo" />
      </div>
    </div>
  </div>
</template>