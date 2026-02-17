<template>
  <div class="layout">
    <NuxtRouteAnnouncer />
    <Header />
    
    <main class="layout__main">
      <slot />
    </main>
    
    <Footer />
  </div>
</template>

<style>
@import '~/assets/css/main.css';
</style>

<style scoped>
.layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.layout__main {
  flex: 1;
}
</style>
