<template>
  <div class="form-container">
    <h3>{{ editItem ? 'Редагувати запчастину' : 'Додати нову запчастину' }}</h3>
    
    <div class="form-group">
      <input 
        :value="form.name" 
        @input="handleNameInput" 
        placeholder="Назва" 
      />
      
      <input 
        v-model="form.brand" 
        placeholder="Марка" 
      />
      
      <input 
        v-model.number="form.year" 
        type="number" 
        placeholder="Рік випуску" 
      />

      <button @click="submitForm" :class="{ 'btn-edit': editItem }">
        {{ editItem ? 'Зберегти зміни' : 'Додати до списку' }}
      </button>
      
      <button v-if="editItem" @click="cancelEdit">Скасувати</button>
    </div>
  </div>
</template>

<script>
export default {
 
  props: ['editItem', 'modelModifiers'],
  emits: ['save'],

  data() {
  
    return {
      form: {
        name: '',
        brand: '',
        year: null
      }
    }
  },

  watch: {
  
    editItem: {
      immediate: true,
      handler(val) {
        if (val) {
          
          this.form = { ...val };
        } else {
          this.resetForm();
        }
      }
    }
  },

  methods: {
    
    handleNameInput(e) {
      let value = e.target.value;
      
    
      if (value.length > 0) {
        value = value.charAt(0).toUpperCase() + value.slice(1);
      }
      
      this.form.name = value;
    },

    submitForm() {
     
      if (this.form.name && this.form.brand) {
        this.$emit('save', { ...this.form });
        this.resetForm();
      } else {
        alert('Будь ласка, заповніть поля!');
      }
    },

   cancelEdit() {
      this.$emit('save', null); 
      this.resetForm();
    },

    resetForm() {
      this.form = {
        name: '',
        brand: '',
        year: null
      };
    }
  }
}
</script>

<style scoped>
.form-container {
  margin: 20px 0;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #f9f9f9;
}
.form-group input {
  margin: 5px;
  padding: 8px;
}
button {
  padding: 8px 15px;
  cursor: pointer;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
}
.btn-edit {
  background-color: #2196F3;
}
</style>