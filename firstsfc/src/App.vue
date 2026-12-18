<template>
  <h1>{{ message }}</h1>
  <h2>Updated via github.dev</h2>

  <h1>Food</h1>
  <food-item />
  <food-item />
  <food-item />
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
#app > div {
  border: dashed black 1px;
  display: inline-block;
  margin: 10px;
  padding: 10px;
  background-color: lightgreen;
}
</style>
