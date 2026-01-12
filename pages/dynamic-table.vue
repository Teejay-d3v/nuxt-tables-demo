<template>
  <div class="p-8 max-w-5xl mx-auto">
    <!-- BACK BUTTON -->
    <button
      @click="goBack"
      class="mb-6 inline-flex items-center gap-2 px-4 py-2
             rounded-lg border border-gray-400
             hover:bg-gray-100 transition"
    >
      ← Back to Home
    </button>

    <h1 class="text-3xl font-bold mb-6 text-center text-gray-800">User Management</h1>

    <!-- Add Form -->
    <form
      @submit.prevent="addRow"
      class="mb-6 flex flex-col md:flex-row gap-4 items-center justify-center"
    >
      <input
        v-model="newName"
        type="text"
        placeholder="Name"
        class="p-3 border border-gray-400 rounded-lg w-full md:w-64
               focus:outline-none focus:ring-2 focus:ring-blue-400 transition"
        required
      />
      <input
        v-model="newEmail"
        type="email"
        placeholder="Email"
        class="p-3 border border-gray-400 rounded-lg w-full md:w-64
               focus:outline-none focus:ring-2 focus:ring-blue-400 transition"
        required
      />
      <button
        type="submit"
        class="px-5 py-3 bg-green-500 text-white font-semibold rounded-lg hover:bg-green-600 transition"
      >
        Add User
      </button>
    </form>

    <!-- Table Container -->
    <div class="overflow-x-auto bg-white rounded-xl shadow-lg border border-gray-300">
      <table class="min-w-full border-collapse border border-gray-300">
        <thead class="bg-blue-100 sticky top-0 z-10">
          <tr>
            <th
              v-for="header in headers"
              :key="header"
              class="p-4 text-left text-gray-700 font-semibold border border-gray-300"
            >
              {{ header }}
            </th>
            <th class="p-4 text-left text-gray-700 font-semibold border border-gray-300">
              Actions
            </th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="(row, index) in rows"
            :key="row[0]"
            class="hover:bg-blue-50 transition"
          >
            <td v-for="cell in row" :key="cell" class="p-3 text-gray-800 border border-gray-300">
              {{ cell }}
            </td>
            <td class="p-3 flex gap-2 border border-gray-300">
              <button
                @click="editRow(index)"
                class="px-3 py-1 bg-yellow-400 text-white rounded-lg hover:bg-yellow-500 transition"
              >
                Edit
              </button>
              <button
                @click="confirmDelete(index)"
                class="px-3 py-1 bg-red-500 text-white rounded-lg hover:bg-red-600 transition"
              >
                Delete
              </button>
            </td>
          </tr>
          <tr v-if="rows.length === 0">
            <td colspan="4" class="text-center p-4 text-gray-500 italic border border-gray-300">
              No users found
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Edit Modal -->
    <div
      v-if="editingIndex !== null"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50"
    >
      <div class="bg-white p-6 rounded-xl shadow-2xl w-96">
        <h2 class="text-2xl font-bold mb-4 text-gray-800">Edit User</h2>
        <input
          v-model="editName"
          type="text"
          class="p-3 border rounded w-full mb-3 focus:outline-none focus:ring-2 focus:ring-blue-400 transition"
        />
        <input
          v-model="editEmail"
          type="email"
          class="p-3 border rounded w-full mb-3 focus:outline-none focus:ring-2 focus:ring-blue-400 transition"
        />
        <div class="flex justify-end gap-2">
          <button
            @click="saveEdit"
            class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition"
          >
            Save
          </button>
          <button
            @click="cancelEdit"
            class="px-4 py-2 bg-gray-300 rounded-lg hover:bg-gray-400 transition"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import Swal from 'sweetalert2'
import { useRouter } from 'vue-router'

const router = useRouter()
const headers = ['ID', 'Name', 'Email']
const rows = ref([])
let nextId = 1

const newName = ref('')
const newEmail = ref('')

const editingIndex = ref(null)
const editName = ref('')
const editEmail = ref('')

const goBack = () => {
  router.push('/')
}

// Load data from localStorage
onMounted(() => {
  const savedRows = localStorage.getItem('userTable')
  if (savedRows) {
    rows.value = JSON.parse(savedRows)
    nextId = rows.value.length ? Math.max(...rows.value.map(r => r[0])) + 1 : 1
  } else {
    rows.value = [
      [1, 'John Doe', 'john@example.com'],
      [2, 'Jane Smith', 'jane@example.com'],
      [3, 'Alice Brown', 'alice@example.com']
    ]
    nextId = 4
  }

  const savedInputs = JSON.parse(localStorage.getItem('userForm'))
  if (savedInputs) {
    newName.value = savedInputs.name || ''
    newEmail.value = savedInputs.email || ''
  }
})

// Watch rows and inputs
watch(
  rows,
  (newVal) => localStorage.setItem('userTable', JSON.stringify(newVal)),
  { deep: true }
)
watch([newName, newEmail], ([name, email]) =>
  localStorage.setItem('userForm', JSON.stringify({ name, email }))
)

// Add
function addRow() {
  rows.value.push([nextId++, newName.value, newEmail.value])
  newName.value = ''
  newEmail.value = ''
  localStorage.removeItem('userForm')
  Swal.fire('Added!', 'User added successfully', 'success')
}

// Edit
function editRow(index) {
  editingIndex.value = index
  editName.value = rows.value[index][1]
  editEmail.value = rows.value[index][2]
}
function saveEdit() {
  if (editingIndex.value !== null) {
    rows.value[editingIndex.value][1] = editName.value
    rows.value[editingIndex.value][2] = editEmail.value
    cancelEdit()
    Swal.fire('Updated!', 'User updated successfully', 'success')
  }
}
function cancelEdit() {
  editingIndex.value = null
  editName.value = ''
  editEmail.value = ''
}

// Delete
function confirmDelete(index) {
  Swal.fire({
    title: 'Are you sure?',
    text: "You won't be able to revert this!",
    icon: 'warning',
    showCancelButton: true,
    confirmButtonColor: '#ef4444',
    cancelButtonColor: '#6b7280',
    confirmButtonText: 'Yes, delete it!'
  }).then((result) => {
    if (result.isConfirmed) {
      rows.value.splice(index, 1)
      Swal.fire('Deleted!', 'User deleted successfully', 'success')
    }
  })
}
</script>
