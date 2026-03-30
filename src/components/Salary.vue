<template>
  <div>
    <h3>Enter salary</h3>

    <input type="number" v-model.number="inputSalary" />

    <button @click="filterUsers">
      Show Users
    </button>

    <ul>
      <li v-for="person in filteredList" :key="person.id">
        {{ person.name }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      inputSalary: 0,

      salaryList: [
        { id: 1, name: "Anna", salary: 7000 },
        { id: 2, name: "Oleg", salary: 12000 },
        { id: 3, name: "Maria", salary: 9000 },
        { id: 4, name: "Ivan", salary: 15000 },
      ],

      filteredList: [],
    }
  },

  methods: {
    filterUsers() {
      this.filteredList = this.salaryList.filter(
        person => person.salary <= this.inputSalary
      )
    }
  }
}
</script>