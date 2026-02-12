<script setup>
    import { ref } from 'vue';

    const emit = defineEmits({
        click: (value) => typeof value === 'string',
    })

    const text = ref('')

    function onAdd() {
        const value = text.value.trim()
        if (!value) return

        emit('click', value)
        text.value = ''
    }
</script>

<template>
    <div class="flex gap-2">
        <input 
            v-model="text"
            @keyup.enter="onAdd"
            type="text"
            placeholder="New Task"
            class="w-full rounded-2xl bg-white/80 px-4 py-3 pr-10 outline-none ring-1 ring-black/5 transition
               placeholder:text-slate-400 focus:bg-white focus:ring-2 focus:ring-indigo-500/60"
        />
        <span class="pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-slate-400">
        </span>

        <button
            type="button"
            @click="onAdd"
            class="rounded-2xl px-5 py-3 font-medium text-white shadow-lg shadow-indigo-500/20 transition bg-linear-to-r from-indigo-500 to-fuchsia-500 hover:brightness-110 active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed disabled:shadow-none"
        >
            Add
        </button>
    </div>
</template>