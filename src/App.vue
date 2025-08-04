<script setup lang="ts">
import UserInfo from './components/userInfo.vue';
import UserList from './components/userList.vue';

</script>

<template>
  <div class="app">
    <h1>Vue Exercise - 01</h1>
    <UserInfo />
    <UserList />
  </div>
</template>

<style scoped>
.app {
  max-width: 700px;
  margin: 0 auto;
  background-color: aliceblue;
  padding: 1rem;
}

h1 {
  text-align: center;
  color: #333;
  font-size: 2rem;
  margin: 0;
  margin-bottom: 1rem;
}
</style>