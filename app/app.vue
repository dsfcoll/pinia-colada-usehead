<template>
  <div>
  </div>
</template>

<script setup lang="ts">
const { data } = useQuery({
  key: ['items'],
  async query() {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos/1');
    return response.json();
  }
})

useHead({
  title: data.value?.title ?? 'fallback'
})
</script>
