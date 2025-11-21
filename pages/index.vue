<template>
  <main id="intro">
    <div class="intro__persona p-3">
      <img :src=capaEdu alt="capaEdu" />
      <h2 class="my-2 text-white">Bem-vindo ao Dashboard Web</h2>
    </div>
  </main>
</template>
<script setup>
import capaEdu from "../assets/capa-eduardo.png"
definePageMeta({
  layout: "dashboard",
});

</script>
<style scoped>
#intro {
  height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.intro__persona {
  /* border: 2px solid #e8e8e8; */
  width: 350px;
  text-align: center;
  border-radius: 10px;
}

.intro__persona img {
  border-radius: 50%;
  width: 260px;
  height: 260px;
  /* border: 2px solid #e8e8e8; */
  box-shadow: 4px 4px 4px #10306A;

}
</style>