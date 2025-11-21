<template>
  <div class="container p-4">
    <div class="jumbotron bg-dark text-white p-5">
      <h1>Aqui um conteudo de blog!</h1>
      <h3>Categoria: {{ categoria }} - Módulo: {{ modulo }}</h3>
      <h3>Assunto: {{ assunto }}</h3>
    </div>
  </div>
</template>
<script setup>
  import { useRoute } from 'vue-router';
  const route = useRoute()

  // ex: category/xxxxxx-xxxxx-xxxxxxx?categoria=dev&modulo=2
  const assunto = route.params.slug
  const categoria = route?.query?.categoria
  const modulo = route?.query?.modulo

  watchEffect(() =>{
    console.log(assunto, categoria, modulo)
    console.log(route.path)
  })

</script>