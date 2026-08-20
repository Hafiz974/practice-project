<script setup lang="ts">
import {ref, onMounted} from 'vue'

interface DataItem {
  id: number
  name: string
  email: string
}

const items = ref<DataItem[]>([])
const isLoading = ref(false)
const hasMore = ref(true)
const page = ref(1)

async function fetchData() {
  if (isLoading.value || !hasMore.value) return

  isLoading.value = true
  // Simulate an API call with a timeout
  await new Promise(resolve => setTimeout(resolve, 500))
  // Promise is an asynchronous operation that represents a value that may not be available yet.
  // It allows you to handle asynchronous operations in a more manageable way, 
  // using .then() and .catch() methods to handle the resolved value 
  // or any errors that may occur.
  // Promise has three states: pending, fulfilled, and rejected.

  // resolve is a function that is called when the asynchronous operation 
  // is completed successfully and it returns the result of the operation.

  // reject is a function that is called when the asynchronous operation fails
  // and it returns an error object that describes the reason for the failure.

  // const prevents the variable from being reassigned, but it does not make the value immutable.
  // The value or properties of a const variable can still be modified if it is an object or an array,
  // but the variable itself cannot be reassigned to a new value.
  // In this case, newItems is an array of DataItem objects that is created using Array.from() 
  // method. 
  // The length of the array is set to 10, and each item is generated using a callback function
  // that takes the index of the item and returns a new DataItem object with an id, name, 
  // and email.
  // The id is calculated based on the current page and the index of the item,
  // the name is a string that includes the id, and the email is a string that includes the id 
  // and a domain name.
  // The newItems array is then added to the items array using the spread operator,
  // and the page number is incremented by 1.
  // The hasMore variable is set to false if the number of new items is less than 10,
  // indicating that there are no more items to load.

  const newItems: DataItem[] = Array.from({ length: 10 }, (_, i) => ({
    id: (page.value - 1) * 10 + i + 1,
    name: `User ${(page.value - 1) * 10 + i + 1}`,
    email: `user${(page.value - 1) * 10 + i + 1}@example.com`
  }))

  items.value.push(...newItems)
  page.value++

  if (page.value > 5) {
    hasMore.value = false
  }

  isLoading.value = false
}

// onMounted is a lifecycle hook that is called when the component is mounted to the DOM.
// Load initial data when the component is mounted
onMounted(() => {
  fetchData()
})

// Handle scroll event to load more data when reaching the bottom of the page
function handleScroll(event: Event) {
  const target = event.target as HTMLDivElement
  
  if (target.scrollTop >= target.scrollHeight - target.clientHeight - 100) {
    fetchData()
  }
}   

</script>

<template>
  <div class="grid-container" @scroll="handleScroll">
    <table>
        <thead>
            <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="item in items" :key="item.id">
            <td>{{ item.id }}</td>
            <td>{{ item.name }}</td>
            <td>{{ item.email }}</td>
            </tr>
        </tbody>
    </table>
  </div>
  <div v-if="isLoading" class="loading">Loading...</div>
  <div v-if="!hasMore" class="no-more">No more data to load.</div>
    
</template>

<style scoped>
h2 {
  color: #42b883;
}
.grid-container {
  height: 400px;
  overflow-y: auto;
  border: 1px solid #ccc;
  border-radius: 4px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

th {
  background-color: #f5f5f5;
  font-weight: bold;
  position: sticky;
  top: 0;
}

.loading, .end-message {
  text-align: center;
  padding: 20px;
  color: #666;
}
</style>