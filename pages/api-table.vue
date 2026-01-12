<template>
  <div class="max-w-7xl mx-auto p-8">
    <!-- BACK BUTTON -->
    <button
      @click="goBack"
      class="mb-4 inline-flex items-center gap-2 px-4 py-2
             rounded-lg border border-gray-300
             hover:bg-gray-100 transition"
    >
      ← Back to Home
    </button>

    <h1 class="text-3xl font-bold mb-6 text-center text-gray-800">API Data Table</h1>

    <!-- TOP CONTROLS -->
    <div class="flex justify-end mb-4">
      <input
        v-model="search"
        type="text"
        placeholder="Search name, email, or location..."
        class="w-80 p-2.5 border-2 border-gray-400 rounded-lg
               focus:outline-none focus:ring-2 focus:ring-blue-400 focus:border-blue-400
               transition"
      />
    </div>

    <!-- TABLE / LOADER -->
    <div class="bg-white rounded-xl shadow-lg border border-gray-300 overflow-x-auto">
      <!-- LOADER -->
      <div v-if="loading" class="flex items-center justify-center py-20">
        <div class="h-10 w-10 border-4 border-blue-400 border-t-transparent rounded-full animate-spin"></div>
      </div>

      <!-- TABLE -->
      <table v-else class="min-w-full border-collapse border border-gray-300">
        <thead class="bg-blue-100 sticky top-0 z-10">
          <tr>
            <th class="p-4 text-left font-semibold border border-gray-300">Name</th>
            <th class="p-4 text-left font-semibold border border-gray-300">Email</th>
            <th class="p-4 text-left font-semibold border border-gray-300">Location</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="user in paginatedData"
            :key="user.login.uuid"
            class="hover:bg-blue-50 transition"
          >
            <td class="p-4 border border-gray-300">
              {{ user.name.first }} {{ user.name.last }}
            </td>
            <td class="p-4 border border-gray-300">{{ user.email }}</td>
            <td class="p-4 border border-gray-300">
              {{ user.location.city }}, {{ user.location.country }}
            </td>
          </tr>
          <tr v-if="!loading && paginatedData.length === 0">
            <td colspan="3" class="text-center p-4 text-gray-500 italic border border-gray-300">
              No results found
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- BOTTOM CONTROLS -->
    <div class="relative mt-6 flex items-center">
      <!-- LEFT: Rows per page -->
      <div class="flex items-center gap-2">
        <span class="text-gray-700 font-medium">Show</span>
        <select
          v-model.number="pageSize"
          class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-400"
        >
          <option v-for="size in [10, 25, 50, 100]" :key="size" :value="size">
            {{ size }}
          </option>
        </select>
        <span class="text-gray-700 font-medium">entries</span>
      </div>

      <!-- CENTER: Pagination -->
      <div class="absolute left-1/2 -translate-x-1/2 flex items-center gap-2 flex-wrap justify-center">
        <button
          @click="prevPage"
          :disabled="currentPage === 1"
          class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50"
        >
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

        <button
          @click="nextPage"
          :disabled="currentPage === totalPages"
          class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50"
        >
          Next
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'

const loading = ref(true)
const users = ref([])
const search = ref('')
const currentPage = ref(1)
const pageSize = ref(10)
let searchTimeout
const router = useRouter()

const goBack = () => {
  router.push('/')
}

onMounted(async () => {
  try {
    loading.value = true
    const res = await fetch('https://randomuser.me/api/?results=1000')
    const data = await res.json()
    users.value = data.results
  } catch (error) {
    console.error('Failed to fetch users', error)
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
  const query = search.value.trim().toLowerCase()
  if (!query) return users.value

  return users.value.filter(user => {
    const text = `
      ${user.name.first}
      ${user.name.last}
      ${user.email}
      ${user.location.city}
      ${user.location.country}
    `.toLowerCase()
    return text.includes(query)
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
