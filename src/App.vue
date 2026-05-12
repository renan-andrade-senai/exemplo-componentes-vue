<script setup lang="ts">
import { onMounted, ref } from 'vue';
import type Produto from './models/Produto';
import http from './http';
import FormInput from './components/FormInput.vue';

const produto = ref({} as Produto)
const lista = ref([] as Produto[])

async function cadastrar() {
  await http.post('/produtos', produto.value)
  await carregaLista()
}

async function carregaLista() {
  const response = await http.get('/produtos')
  lista.value = response.data
}

// onMounted -> executa quando a tela abre
onMounted(carregaLista)

function aoClicar() {
  alert('Clicou no botão')
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="cadastrar">
          <FormInput label="Nome" v-model="produto.nome" @clicou="aoClicar"/>
          <FormInput tipo="number" label="Preço" v-model="produto.preco"/>
          <FormInput tipo="number" label="Quantidade" v-model="produto.quantidade"/>
          <button type="submit" class="btn btn-primary">
            Salvar
          </button>
        </form>
      </div>
    </div>
    <div class="row">
      <div class="col">
        <table class="table">
          <thead>
            <tr>
              <th>Id</th>
              <th>Nome</th>
              <th>Preço</th>
              <th>Quantidade</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in lista" :key="p.id">
              <td>{{ p.id }}</td>
              <td>{{ p.nome }}</td>
              <td>R$ {{ p.preco }}</td>
              <td>{{ p.quantidade }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
