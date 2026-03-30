<template>
  <div>
    <h3>Кількість днів для здачі проєкту</h3>
    <input type="number" v-model="totalDays">

    <h3>Скільки днів залишилось</h3>
    <input 
      type="number" 
      v-model="daysLeft"
      :class="inputColor"
    >
  </div>
</template>

<script>
export default {
  data() {
    return {
      totalDays: 0,
      daysLeft: 0
    }
  },
  computed: {
    inputColor() {
      if (this.daysLeft > this.totalDays / 2) {
        return "green"
      } else {
        return "red"
      }
    }
  }
}
</script>

<style scoped>
.green{
     background-color: green;
}

.red {
  background-color: red;
}

</style>