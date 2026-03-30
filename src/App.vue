<template>
  <div>
    <h1>База запчастин</h1>

    <SearchBar v-model="searchText" />

    <PartForm
      :editItem="editItem"
      @save="savePart"
    />

    <PartsList
      :parts="filteredParts"
      @edit="setEdit"
      @delete="deletePart"
    />
  </div>
</template>

<script>
import SearchBar from './components/SearchBar.vue'
import PartsList from './components/PartsList.vue'
import PartForm from './components/PartForm.vue'

export default {
  components: { SearchBar, PartsList, PartForm },

  data() {
    return {
      searchText: '',
      editItem: null,
      parts: [
        { id: 1, name: 'Фільтр', brand: 'BMW', year: 2018 },
        { id: 2, name: 'Гальма', brand: 'Audi', year: 2020 },
        { id: 3, name: 'Свічки запалювання', brand: 'Mercedes-Benz', year: 2019 },
        { id: 4, name: 'Амортизатор', brand: 'Toyota', year: 2021 },
        { id: 5, name: 'Радіатор', brand: 'Ford', year: 2017 },
        { id: 6, name: 'Генератор', brand: 'Volkswagen', year: 2022 }
      ]
    }
  },

  computed: {
    filteredParts() {
      return this.parts.filter(p =>
        p.name.toLowerCase().includes(this.searchText.toLowerCase()) ||
        p.brand.toLowerCase().includes(this.searchText.toLowerCase())
      )
    }
  },

  methods: {
    savePart(part) {
      if (this.editItem) {
        
        const index = this.parts.findIndex(p => p.id === part.id)
        this.parts.splice(index, 1, part)
        this.editItem = null
      } else {
        
        part.id = Date.now()
        this.parts.push(part)
      }
    },

    setEdit(part) {
      this.editItem = part
    },

    deletePart(id) {
      this.parts = this.parts.filter(p => p.id !== id)
    }
  }
}
</script>