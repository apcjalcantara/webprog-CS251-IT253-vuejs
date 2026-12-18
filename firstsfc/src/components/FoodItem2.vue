<template>
   <div class="berry">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Berries',
      message: 'I like berries'
    }
  }
};
</script>

<style>
   .mango  {
    border: dashed black 1px;
    display: inline-block;
    margin: 10px;
    padding: 10px;
    background-color: green;
  }
</style>
