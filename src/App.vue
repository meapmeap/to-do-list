<script setup>
  import { ref, reactive } from 'vue';
  const tasks = ref([
    {name: 'boodschappen doen', completed: false},
    {name: 'afwassen', completed: true},
    {name: 'hond uitlaten', completed: false}
  ])

  const toggle = (locate) => {
    tasks.value[locate].completed = !tasks.value[locate].completed
  };
</script>

<template>
  <div>
    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        {{ task.name }} {{ task.completed ? '(voltooid)':'(niet voltooid)' }}
        <button @click="toggle(index)">toggle</button>
      </li>
    </ul>
  </div>
</template>
