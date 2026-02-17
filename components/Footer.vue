<template>
  <footer class="footer">
    <div class="footer__container">
      <div class="footer__bottom">
        <p class="footer__copyright">© 2026 Смирнов Юрий</p>
      </div>
    </div>
  </footer>
</template>

<style lang="scss">
.footer {
  background-color: #f8f9fa;
  padding: 40px 0 20px;
  margin-top: 60px;
  
  &__container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
  }
  
  &__content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 40px;
    margin-bottom: 30px;
  }
  
  &__title {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 15px;
    color: #333;
  }
  
  &__list {
    list-style: none;
    margin: 0;
    padding: 0;
  }
  
  &__list-item {
    margin-bottom: 10px;
  }
  
  &__link {
    text-decoration: none;
    color: #666;
    font-size: 14px;
    transition: color 0.3s;
    
    &:hover {
      color: #007bff;
    }
  }
  
  &__bottom {
    border-top: 1px solid #e5e5e5;
    padding-top: 20px;
    text-align: center;
  }
  
  &__copyright {
    margin: 0;
    color: #666;
    font-size: 14px;
  }
}
</style>
