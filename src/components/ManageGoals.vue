<template>
  <h2>Manage Goals</h2>
  <input type="text" ref="goal" />
  <button @click="setGoal">Set Goal</button>
  <Teleport to="body">
    <error-alert v-if="inputIsInvalid">
      <h2>Input is Invalid!</h2>
      <p>please enter at least a few characters...</p>
      <button @click="hideAlert">Okay</button>
    </error-alert>
  </Teleport>
</template>

<script>
import ErrorAlert from "./ErrorAlert.vue";
export default {
  components: { ErrorAlert },
  data() {
    return {
      inputGoal: "",
      inputIsInvalid: false,
    };
  },
  methods: {
    setGoal() {
      const enteredValue = this.$refs.goal.value;
      console.log("set goal", enteredValue);
      if (enteredValue === "") {
        this.inputIsInvalid = true;
      }
    },
    hideAlert() {
      this.inputIsInvalid = false;
    },
  },
};
</script>
