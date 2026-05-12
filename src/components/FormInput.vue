<script setup lang="ts">
// versao basica dos props
//defineProps(['label'])
// modo turbo dos props
defineProps({
    label: {
        type: String,
        default: 'Exemplo',
        required: true
    },
    tipo: {
        type: String,
        default: 'text'
    }
})

const model = defineModel()

const emit = defineEmits(['clicou'])

function clicouBotao() {
    emit('clicou')
}
</script>

<template>
    <div class="mb-3">
        <label class="form-label">{{ label }}</label>
        <input class="form-control" :type="tipo" v-model="model">
        <button class="btn btn-primary" @click="clicouBotao">OK</button>
    </div>
</template>

<style></style>