<template>
  <input
    type="text" v-model="modelValue"/>
</template>

<script>
export default {
  props: {
    modelValue: String
  },
  emits: ['update:modelValue'],
  computed: {
    formattedValue() {
      return this.formatNumber(this.modelValue || '')
    }
  },
  methods: {
    formatNumber(value) {
      return value
        .replace(/\D/g, '') 
        .replace(/\B(?=(\d{3})+(?!\d))/g, ' ') 
    },
    onInput(e) {
      const raw = e.target.value.replace(/\s/g, '')
      this.$emit('update:modelValue', raw) 
    }
  }
}
</script>