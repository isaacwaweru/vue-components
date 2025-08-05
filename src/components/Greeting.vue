<template>
  <p v-if="age > 25">{{ msg }} your are {{ age }} years old</p>
  <p v-else>You must be at least 25 to view this</p>
</template>

<script>
export default {
  name: "Greeting",
  props: {
    age: {
      type: Number,
      required: true,
    },
  },
  data() {
    return {
      msg: "Hello, world!",
    };
  },
};
</script>

<style scoped lang="scss">
p {
  color: #cc4444;
  &:hover {
    color: #cc4944;
  }
}
</style>
