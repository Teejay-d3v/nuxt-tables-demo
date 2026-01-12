<template>
  <!-- Root wrapper -->
  <div class="min-h-screen flex flex-col">
    <!-- Header -->
    <header class="bg-blue-600 text-white p-4 shadow">
      <div class="container mx-auto flex justify-between items-center">
        <!-- Clickable title + home icon -->
        <div
          @click="goHome"
          class="flex items-center gap-2 cursor-pointer hover:opacity-80 transition"
        >
          <h1 class="text-xl font-bold">Data Table Project</h1>
        </div>
      </div>
    </header>

    <!-- Main content -->
    <main class="flex-1">
      <NuxtPage />
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-gray-300 p-4 text-center">
      © 2026 Data Table Project. All rights reserved.
    </footer>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goHome = () => {
  router.push('/') // Redirects to index.vue
}
</script>
