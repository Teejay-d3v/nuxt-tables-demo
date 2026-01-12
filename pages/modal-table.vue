<template>
  <div class="max-w-7xl mx-auto p-8">
    <!-- BACK BUTTON -->
    <button @click="goBack" class="mb-4 inline-flex items-center gap-2 px-4 py-2
           rounded-lg border border-gray-300 hover:bg-gray-100 transition">
      ← Back to Home
    </button>

    <h1 class="text-3xl font-bold mb-6 text-center text-gray-800">Clickable Table row</h1>

    <!-- TOP CONTROLS -->
    <div class="flex justify-end mb-4">
      <input
        v-model="search"
        type="text"
        placeholder="Search name, email, or location..."
        class="w-80 p-2.5 border-2 border-gray-400 rounded-lg
               focus:outline-none focus:ring-2 focus:ring-blue-400 focus:border-blue-400 transition"
      />
    </div>

    <!-- TABLE -->
    <div class="bg-white rounded-xl shadow-lg border border-gray-300 overflow-x-auto">
      <!-- LOADER -->
      <div v-if="loading" class="flex items-center justify-center py-20">
        <div class="h-10 w-10 border-4 border-blue-400 border-t-transparent rounded-full animate-spin"></div>
      </div>

      <!-- TABLE -->
      <table v-else class="min-w-full border-collapse border border-gray-800">
        <thead class="bg-blue-300 sticky top-0 z-10">
          <tr>
            <th class="p-4 text-left font-semibold border border-gray-800">Name</th>
            <th class="p-4 text-left font-semibold border border-gray-800">Email</th>
            <th class="p-4 text-left font-semibold border border-gray-800">Location</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="user in paginatedData"
            :key="user.login.uuid"
            class="border border-gray-300 bg-white cursor-pointer hover:bg-blue-50 transition"
            @click="selectedUser = user"
          >
            <td class="p-4 border-r border-gray-300">{{ user.name.first }} {{ user.name.last }}</td>
            <td class="p-4 border-r border-gray-300">{{ user.email }}</td>
            <td class="p-4">{{ user.location.city }}, {{ user.location.country }}</td>
          </tr>
          <tr v-if="paginatedData.length === 0">
            <td colspan="3" class="text-center p-4 text-gray-500 italic">No data found</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- MODAL COMPONENT -->
    <UserModal :user="selectedUser" @close="selectedUser = null" />

    <!-- BOTTOM CONTROLS -->
    <div class="relative mt-6 flex items-center">
      <!-- LEFT: Rows per page -->
      <div class="flex items-center gap-2">
        <span class="text-gray-700 font-medium">Show</span>
        <select v-model.number="pageSize" class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-400">
          <option v-for="size in [5, 10, 25, 50]" :key="size" :value="size">{{ size }}</option>
        </select>
        <span class="text-gray-700 font-medium">entries</span>
      </div>

      <!-- CENTER: Pagination -->
      <div class="absolute left-1/2 -translate-x-1/2 flex items-center gap-2 flex-wrap justify-center">
        <button @click="prevPage" :disabled="currentPage === 1" class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50">
          Prev
        </button>

        <button
          v-for="(page, index) in visiblePages"
          :key="index"
          @click="page !== '...' && (currentPage = page)"
          :disabled="page === '...'"
          class="px-3 py-1 rounded border"
          :class="{
            'bg-blue-500 text-white': page === currentPage,
            'hover:bg-blue-50': page !== currentPage && page !== '...',
            'text-gray-400 cursor-default': page === '...'
          }"
        >
          {{ page }}
        </button>

        <button @click="nextPage" :disabled="currentPage === totalPages" class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50">
          Next
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import UserModal from '~/components/UserModal.vue'

const router = useRouter()
const goBack = () => router.push('/')

const users = ref([])
const search = ref('')
const currentPage = ref(1)
const pageSize = ref(5)
const loading = ref(true)
let searchTimeout

const selectedUser = ref(null)

onMounted(async () => {
  loading.value = true
  try {
    const res = await fetch('https://randomuser.me/api/?results=50')
    const data = await res.json()
    users.value = data.results
  } catch (err) {
    console.error(err)
  } finally {
    loading.value = false
  }
})

watch(search, () => {
  clearTimeout(searchTimeout)
  searchTimeout = setTimeout(() => {
    currentPage.value = 1
  }, 300)
})

const filteredData = computed(() => {
  const q = search.value.trim().toLowerCase()
  if (!q) return users.value
  return users.value.filter(u => {
    return `
      ${u.name.first} ${u.name.last}
      ${u.email}
      ${u.location.city} ${u.location.country}
    `.toLowerCase().includes(q)
  })
})

const totalPages = computed(() => Math.ceil(filteredData.value.length / pageSize.value))

const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value
  return filteredData.value.slice(start, start + pageSize.value)
})

const prevPage = () => currentPage.value > 1 && currentPage.value--
const nextPage = () => currentPage.value < totalPages.value && currentPage.value++

const visiblePages = computed(() => {
  const pages = []
  const delta = 2
  const total = totalPages.value
  const current = currentPage.value

  pages.push(1)
  if (current - delta > 2) pages.push('...')
  for (let i = Math.max(2, current - delta); i <= Math.min(total - 1, current + delta); i++) {
    pages.push(i)
  }
  if (current + delta < total - 1) pages.push('...')
  if (total > 1) pages.push(total)
  return pages
})
</script>
