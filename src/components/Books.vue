<template>
  <div>
    <h3>Book list</h3>
      <input  type="text" v-model="searchVal"/>

      <div v-for="book in filteredList" :key="book.id">
        {{ book.name }} - {{ book.author }}
      </div>
  </div>
</template>

<script>
export default {
  data () { 
    return {
      searchVal: "",
      bookList: [
    { id: 1, name: "Harry Potter", author: "J.K. Rowling" },
    { id: 2, name: "The Hobbit", author: "J.R.R. Tolkien" },
    { id: 3, name: "War and Peace", author: "Leo Tolstoy" },
    { id: 4, name: "The Great Gatsby", author: "F. Scott Fitzgerald" }
      ]
    }
  },
    computed: {
    filteredList() {
      const searchValUppercase = this.searchVal.toUpperCase()

      return this.bookList.filter(book =>
        book.name.toUpperCase().includes(searchValUppercase)
    )
    }
    }
}
</script>

<style scoped>
</style>