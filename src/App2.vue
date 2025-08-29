<!-- Options API -->
<!-- <script>
export default {
  data() {
    return {
      name: 'John Doe',
      status: 'pending',
      tasks: ['Task One', 'Task Two', 'Task Three'],
      link: 'https://www.google.com'
    };
  },

  methods: {
    toggleStatus() {
      if (this.status === 'active') {
        this.status = 'pending';
      } else if (this.status === 'pending') {
        this.status = 'inactive';
      } else {
        this.status = 'active';
      }
    }
  },
};
</script> -->

<!-- Composition API -->
<script setup>
import { onMounted, ref } from 'vue';

const name = ref('John Doe');
const status = ref('active');
const tasks = ref(['Task One', 'Task Two', 'Task Three']);
const link = ref('https://www.google.com');

const newTask = ref('');

const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value);
    newTask.value = '';
  }
}

const deleteTask = (index) => {
  tasks.value.splice(index, 1);
}

const toggleStatus = () => {
  if (status.value === 'active') {
    status.value = 'pending';
  } else if (status.value === 'pending') {
    status.value = 'inactive';
  } else {
    status.value = 'active';
  }
}

onMounted(async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos');
    const data = await response.json();
    tasks.value = data.map((task) => task.title);
  } catch (error) {
    console.log('Error fetching tasks');
  }
})
</script>

<template>
  <div class="max-w-lg mx-auto p-6 bg-white rounded-2xl shadow-lg space-y-3">
    <!-- User Info -->
    <h1 class="text-2xl font-bold">{{ name }}</h1>
    <p v-if="status === 'active'" class="text-green-600 font-medium">User is active</p>
    <p v-else-if="status === 'pending'" class="text-yellow-600 font-medium">User is pending</p>
    <p v-else class="text-red-600 font-medium">User is inactive</p>

    <button 
      @click="toggleStatus"
      class="px-2 py-1 bg-slate-500 text-white rounded-md"
    >
        Change Status
    </button>

    <!-- Links -->
    <div class="space-y-3">
      <a :href="link" target="_blank" class="text-blue-600 hover:underline">
        Click for Google
      </a>
    </div>

    <!-- Add Task Form -->
    <form @submit.prevent="addTask" class="flex space-x-2">
      <input 
        type="text" 
        id="newTask" 
        name="newTask" 
        placeholder="New Task"
        v-model="newTask"
        class="flex-1 px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-400 focus:outline-none"
      >
      <button 
        type="submit" 
        class="px-4 py-2 bg-blue-500 text-white font-semibold rounded-lg transition"
      >
        Add
      </button>
    </form>

    <!-- Task List -->
    <div>
      <h3 class="text-lg font-semibold text-gray-700 mb-2">Tasks:</h3>
      <ul class="space-y-2">
        <li 
          v-for="(task, index) in tasks" 
          :key="task"
          class="flex justify-between items-center bg-gray-100 px-3 py-2 rounded-lg"
        >
          <span class="text-gray-800">{{ task }}</span>
          <button 
            @click="deleteTask(index)"
            class="px-3 py-1 text-md bg-red-500 text-white rounded-md transition"
          >
            x
          </button>
        </li>
      </ul>
    </div>
  </div>
</template>