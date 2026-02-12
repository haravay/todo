<script setup>
    import TodoItem from './TodoItem.vue';

    defineProps({
        todos: {
            type: Array,
            default: () => [],
        },
    })

    const emit = defineEmits(['delete', ['toggle']])
</script>

<template>
    <TransitionGroup name="list" tag="ul" class="mt-4 space-y-3">
        <TodoItem
            v-for="todo in todos"
            :key="todo.id"
            :todo="todo"
            @delete="emit('delete', $event)"
            @toggle="emit('toggle', $event)"
        />
    </TransitionGroup>
</template>

<style scoped>
.list-enter-active,
.list-leave-active {
  transition: all 220ms ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>