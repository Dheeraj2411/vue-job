<script setup>
import { onMounted, ref } from 'vue'

const name = ref('Jhon Doe')
const message = ref('Hello')
const status = ref('active')
const tasks = ref(['Task One', 'Task Two', 'Task Three'])
const newTask = ref('')

const toggleStatus = () => {
  if (status.value === 'active') {
    status.value = 'pending'
  } else if (status.value === 'pending') {
    status.value = 'inactive'
  } else {
    status.value = 'active'
  }
}
const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}
const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}
onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/todos')
    const data = await res.json()
    tasks.value = data.map((task) => task.title)
  } catch (err) {
    console.log(err)
  }
})
</script>

<template>
  <h1 class="bg-slate-700 font-bold">{{ message }}</h1>
  <p v-if="status === 'active'">{{ name }} Active</p>
  <p v-else-if="status === 'pending'">{{ name }} Pending</p>
  <p v-else>{{ name }} Inactive</p>
  <form class="m-2 border-solid" @submit.prevent="addTask">
    <label for="newTask">Add Task </label>
    <input type="text" id="newTask" name="newTask" v-model="newTask" />
    <button type="submit">Submit</button>
  </form>
  <h3>Tasks:</h3>
  <ul class="p-2">
    <li v-for="(task, index) in tasks" :key="index">
      <span>{{ task }}</span> <button @click="deleteTask(index)">Delete</button>
    </li>
  </ul>
  <br />
  <button @click="toggleStatus">chnage status</button>
</template>
