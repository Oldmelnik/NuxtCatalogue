<template>
  <div class="error-message">
    <p class="error-message__text">Произошла ошибка, попробуйте позже</p>
    <button class="error-message__button" @click="$emit('retry')">
      Повторить
    </button>
  </div>
</template>

<script setup lang="ts">
defineEmits<{
  retry: [];
}>();
</script>

<style lang="scss">
.error-message {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  
  &__text {
    margin: 0 0 20px 0;
    color: #dc3545;
    font-size: 16px;
  }
  
  &__button {
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 6px;
    padding: 12px 24px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: background-color 0.3s;
    
    &:hover {
      background-color: #0056b3;
    }
    
    &:active {
      transform: translateY(1px);
    }
  }
}
</style>
