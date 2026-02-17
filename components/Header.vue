<template>
  <header class="header">
    <div class="header__container">
      <div class="header__burger">
        <button class="burger">
          <span class="burger__line"></span>
          <span class="burger__line"></span>
          <span class="burger__line"></span>
        </button>
      </div>
      
        <a href="#" class="emptyBtn">Каталог</a>
        <a href="#" class="emptyBtn">Избранное</a>
        <a href="#" class="emptyBtn">Корзина</a>
      <div class="header__logo">
        <a class="logo">Тест получения данных с api</a>
      </div>
    </div>
  </header>
</template>

<style lang="scss">
.header {
  padding: 20px 0;
  border-bottom: 1px solid #e5e5e5;
  
  &__container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  
  &__logo {
    text-align: right;
    font-weight: bold;
    font-size: 24px;
  }
}

.burger {
  display: flex;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 18px;
  
  &__line {
    width: 100%;
    height: 2px;
    background-color: #333;
    margin-bottom: 4px;
    
    &:last-child {
      margin-bottom: 0;
    }
  }
}
</style>
