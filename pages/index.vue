<template>
  <div class="home">
    <div class="hero">
      <div class="hero__container">
        <h1 class="hero__title">Добро пожаловать</h1>
        <NuxtLink to="/catalog" class="hero__button">
          В каталог
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// Meta tags будут добавлены через nuxt.config.ts
</script>

<style lang="scss">
.home {
  flex: 1;
  display: flex;
  align-items: center;
}

.hero {
  width: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 80px 20px;
  
  &__container {
    text-align: center;
    max-width: 600px;
  }
  
  &__title {
    font-size: 48px;
    font-weight: 700;
    color: white;
    margin: 0 0 20px 0;
    line-height: 1.2;
  }
  
  &__subtitle {
    font-size: 20px;
    color: rgba(255, 255, 255, 0.9);
    margin: 0 0 40px 0;
    line-height: 1.5;
  }
  
  &__button {
    display: inline-block;
    background-color: white;
    color: #667eea;
    text-decoration: none;
    padding: 16px 32px;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 600;
    transition: all 0.3s;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
    }
    
    &:active {
      transform: translateY(0);
    }
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 60px 20px;
    
    &__title {
      font-size: 36px;
    }
    
    &__subtitle {
      font-size: 18px;
    }
    
    &__button {
      padding: 14px 28px;
      font-size: 15px;
    }
  }
}
</style>
