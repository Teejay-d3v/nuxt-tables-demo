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

    <h1 class="text-3xl font-bold mb-6 text-center text-gray-800">
      Mobile / Desktop Table
    </h1>

    <!-- SEARCH -->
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

    <!-- TABLE / CARDS -->
    <div class="bg-white rounded-xl shadow-lg border border-gray-300 overflow-x-auto">
      <!-- TABLE VIEW -->
      <table
        v-if="!isMobile"
        class="min-w-full border-collapse border border-gray-800"
      >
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
            @click="openModal(user)"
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

      <!-- MOBILE CARD VIEW -->
      <div v-else class="flex flex-col gap-4 p-2">
        <div
          v-for="user in paginatedData"
          :key="user.login.uuid"
          class="border border-gray-500 rounded-lg bg-white p-4 shadow hover:bg-blue-50 cursor-pointer transition"
          @click="openModal(user)"
        >
          <h3 class="font-semibold text-lg">{{ user.name.first }} {{ user.name.last }}</h3>
          <p class="text-gray-600 text-sm">{{ user.email }}</p>
          <p class="text-gray-600 text-sm">{{ user.location.city }}, {{ user.location.country }}</p>
        </div>
      </div>
    </div>

    <!-- PAGINATION & PAGE SIZE -->
    <div class="relative mt-6 flex items-center justify-between flex-wrap gap-2">
      <!-- LEFT: Rows per page -->
      <div class="flex items-center gap-2">
        <span class="text-gray-700 font-medium">Show</span>
        <select
          v-model.number="pageSize"
          class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-400"
        >
          <option v-for="size in [5,10,25,50]" :key="size" :value="size">{{ size }}</option>
        </select>
        <span class="text-gray-700 font-medium">entries</span>
      </div>

      <!-- CENTER: Pagination -->
      <div class="flex items-center gap-2 justify-center flex-1">
        <button
          @click="prevPage"
          :disabled="currentPage === 1"
          class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50"
        >
          Prev
        </button>

        <!-- MOBILE: current / total -->
        <span v-if="isMobile" class="px-3 py-1 text-gray-700 font-medium">
          {{ currentPage }} / {{ totalPages }}
        </span>

        <!-- DESKTOP: full page numbers -->
        <template v-else>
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
        </template>

        <button
          @click="nextPage"
          :disabled="currentPage === totalPages"
          class="px-3 py-1 rounded bg-gray-200 hover:bg-gray-300 disabled:opacity-50"
        >
          Next
        </button>
      </div>
    </div>

    <!-- MODAL COMPONENT -->
    <UserModal :user="selectedUser" @close="closeModal"/>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import UserModal from '~/components/UserModal.vue'

const router = useRouter()
const goBack = () => router.push('/')

const users = ref([])
const search = ref('')
const currentPage = ref(1)
const pageSize = ref(5)
const selectedUser = ref(null)

// MOBILE DETECTION
const isMobile = ref(false)
const updateMobile = () => isMobile.value = window.innerWidth < 768
onMounted(() => {
  updateMobile()
  window.addEventListener('resize', updateMobile)
})
onUnmounted(() => window.removeEventListener('resize', updateMobile))

const openModal = user => selectedUser.value = user
const closeModal = () => selectedUser.value = null

// FETCH DATA
onMounted(async () => {
  const res = await fetch('https://randomuser.me/api/?results=50')
  const data = await res.json()
  users.value = data.results
})

// FILTER
const filteredData = computed(() => {
  const q = search.value.trim().toLowerCase()
  if (!q) return users.value
  return users.value.filter(u => {
    return `${u.name.first} ${u.name.last} ${u.email} ${u.location.city} ${u.location.country}`.toLowerCase().includes(q)
  })
})

// PAGINATION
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
