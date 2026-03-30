<template>
  <div>
    <label>{{ selectorTitle }}</label>

      <select v-model="modelValue">
      <option disabled value="">Оберіть...</option>

      <option 
        v-for="item in options" 
        :key="item.id" 
        :value="item.title"
      >
        {{ item.title }}
      </option>
    </select>
  </div>
</template>

<script>
export default {
  props: {
    selectorTitle: String,
    options: Array,
    modelValue: String
  },

  emits: ['update:modelValue'],

  methods: {
    updateValue(event) {
      this.$emit('update:modelValue', event.target.value)
    }
  }
}
</script>