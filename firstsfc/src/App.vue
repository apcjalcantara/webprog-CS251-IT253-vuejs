
<template>
  <h1>{{ message }}</h1>
  <h2>Updated with Github.dev</h2>

  <h1>Water</h1>
  <food-item />
  <food-item />
  <food-item />
</template>

<script>
export default {
  data() {
    return {
      message: "Hello World"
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
