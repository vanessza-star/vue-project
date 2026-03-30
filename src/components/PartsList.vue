<template>
  <ul>
    <PartItem
      v-for="part in parts"
      :key="part.id"
      :part="part"
      @edit="$emit('edit', $event)"
      @delete="$emit('delete', $event)"
    />
  </ul>
</template>

<script>
import PartItem from './PartItem.vue'

export default {
  props: ['parts'],
  components: { PartItem }
}
</script>