<script setup>
    const props = defineProps({
        todo: {
            type: Object,
            required: true,
        }
    })

    const emit = defineEmits(['delete', 'toggle'])
</script>

<template>
    <li class="group relative overflow-hidden rounded-2xl border border-white/40 bg-white/60 px-4 py-3 shadow-sm ring-1 ring-black/5 transition hover:-translate-y-1px hover:bg-white hover:shadow-md">
        <div class="flex items-center justify-between gap-3">
            <label class="flex min-w-0 items-center gap-3">
                <input
                    type="checkbox"
                    :checked="todo.done"
                    @change="emit('toggle', todo.id)"
                    class="h-5 w-5 rounded-md border-slate-300 text-indigo-600 focus:ring-indigo-500/50"
                />

                <span
                    class="min-w-0 truncate transition"
                    :class="todo.done ? 'text-slate-400 line-through' : 'text-slate-800'"
                >
                    {{ todo.text }}
                </span>
            </label>
        
            <button
                type="button"
                @click="emit('delete', todo.id)"
                class="inline-flex items-center gap-2 rounded-xl px-3 py-2 text-sm font-medium text-white bg-linear-to-r from-rose-500 to-red-500 shadow-sm shadow-red-500/20 transition opacity-0 translate-x-2 group-hover:opacity-100 group-hover:translate-x-0 hover:brightness-110 active:scale-[0.98]"
            >
                Delete
                <span class="text-white/90">✕</span>
            </button>
        </div>

        <div
            class="pointer-events-none absolute inset-x-0 bottom-0 h-1 bg-linear-to-r from-indigo-500/40 via-fuchsia-500/40 to-rose-500/40 transition"
            :class="todo.done ? 'opacity-100' : 'opacity-0 group-hover:opacity-100'"
        />
    </li>
</template>