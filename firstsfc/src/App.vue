<template>
  <h1>{{ message }}</h1>
  <h2>Updated via github.dev</h2>

  <h1>Food</h1>
  <food-item/>
  <food-item2/>
  <personal-profile/>
</template>

<script>
export default {
  data() {
    return {
      message: 'Greetings!'
    };
  }
};
</script>

<style>
</style>
