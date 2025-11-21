<template>
  <nav 
    class="d-flex flex-column px-4 pt-4 gap-3" 
    style="box-shadow: 4px 4px 4px #081028; background-color: #081028; height: 100vh; width: 300px;"
  >
    <div class="d-flex justify-content-between">
      <NuxtLink to="/"><img src="../../assets/logo.svg" alt="logo"></NuxtLink>
      <img src="../../assets/arrows.svg" alt="setas" style="cursor: pointer;">
    </div>

    <div>
      <input type="text" class="searchInput px-3 py-2" placeholder="Search for...">
    </div>
    <div class="d-flex gap-1 flex-column">
      <NuxtLink to="/sobre" class="text-white" style="text-decoration: none;">Sobre</NuxtLink>
      <NuxtLink to="/contato" class="text-white" style="text-decoration: none;">contato</NuxtLink>
      <NuxtLink to="/blog" class="text-white" style="text-decoration: none;">blog</NuxtLink>
    </div>
  </nav>
</template>
<style scoped>
.searchInput {
  background-color: #0b1739;
  border: 1px solid rgba(128, 128, 128, 0.614);
  color: #ffF;
  width: 100%;
  border-radius: 10px;
}

.searchInput::placeholder {
  color: #AEB9E1
}
</style>
