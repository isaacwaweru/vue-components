<template>
  <button @click="onClickAge">Update age Event</button>
  <button @click="updateAgeFn(3)">Update age CB</button>
  <p>The user is {{ age }} years old!</p>
  <p>{{ doubledAge }}</p>
</template>

<script>
export default {
  name: "User",
  props: {
    age: {
      type: Number,
      required: true,
    },
    updateAgeFn: Function,
  },
  emits: ["age-change"],
  computed: {
    doubledAge() {
      return this.age * 2;
    },
  },
  methods: {
    onClickAge() {
      this.$emit("age-change", 3);
    },
  },
};
</script>
