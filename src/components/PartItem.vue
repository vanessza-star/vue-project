<template>
  <li>
    {{ part.name }} | {{ part.brand }} | {{ part.year }}

    <button @click="$emit('edit', part)">Edit</button>
    <button @click="$emit('delete', part.id)">Delete</button>
  </li>
</template>

<script>
export default {
  props: ['part']
}
</script>