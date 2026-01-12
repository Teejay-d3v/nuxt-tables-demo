<template>
  <div class="min-h-screen bg-gradient-to-b from-gray-50 to-gray-100 flex flex-col items-center p-8">
    <!-- Hero Section -->
    <section class="text-center max-w-3xl mb-16">
      <h1 class="text-5xl font-extrabold text-gray-800 mb-4 leading-tight">
        My Interactive Tables
      </h1>
      <p class="text-gray-600 text-lg sm:text-xl leading-relaxed">
        Explore interactive tables demonstrating modern web development skills using 
        <span class="font-semibold text-blue-600">Nuxt 3</span> and 
        <span class="font-semibold text-blue-600">Tailwind CSS</span>. 
        Each table showcases dynamic, persistent, and API-driven data handling with clean UI/UX design.
      </p>
    </section>

    <!-- Table Cards -->
    <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 w-full max-w-6xl">
      
      <!-- Persistent User Table -->
      <NuxtLink
        to="/dynamic-table"
        class="group block p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transition border border-gray-200 hover:border-blue-400"
      >
        <div class="flex flex-col justify-between h-full">
          <h2 class="text-2xl font-bold mb-3 text-gray-800 group-hover:text-blue-600 transition">
            User Management Table
          </h2>
          <p class="text-gray-600 mb-4 text-sm sm:text-base">
            Add, edit, and delete users with instant feedback. Table data and input fields persist even after refreshing — perfect for demonstrating front-end state management.
          </p>
          <div class="text-blue-600 font-semibold group-hover:underline transition">
            Explore Table →
          </div>
        </div>
      </NuxtLink>

      <!-- API Data Table -->
      <NuxtLink
        to="/api-table"
        class="group block p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transition border border-gray-200 hover:border-blue-400"
      >
        <div class="flex flex-col justify-between h-full">
          <h2 class="text-2xl font-bold mb-3 text-gray-800 group-hover:text-blue-600 transition">
            API Data Table
          </h2>
          <p class="text-gray-600 mb-4 text-sm sm:text-base">
            View dynamic data fetched from an external API. Fully responsive, searchable, and paginated — ideal for showcasing modern data handling skills.
          </p>
          <div class="text-blue-600 font-semibold group-hover:underline transition">
            Explore Table →
          </div>
        </div>
      </NuxtLink>

      <!-- Modal Table -->
      <NuxtLink
        to="/modal-table"
        class="group block p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transition border border-gray-200 hover:border-blue-400"
      >
        <div class="flex flex-col justify-between h-full">
          <h2 class="text-2xl font-bold mb-3 text-gray-800 group-hover:text-blue-600 transition">
            Clickable Row Modal Table
          </h2>
          <p class="text-gray-600 mb-4 text-sm sm:text-base">
            Each row is clickable to open a detailed modal showing full information for the user. Includes search, pagination, and a clean interface — perfect for demonstrating interactivity and API integration.
          </p>
          <div class="text-blue-600 font-semibold group-hover:underline transition">
            Explore Table →
          </div>
        </div>
      </NuxtLink>

      <!-- Responsive Modal Table -->
      <NuxtLink
        to="/responsive-modal-table"
        class="group block p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transition border border-gray-200 hover:border-blue-400"
      >
        <div class="flex flex-col justify-between h-full">
          <h2 class="text-2xl font-bold mb-3 text-gray-800 group-hover:text-blue-600 transition">
            Responsive Modal Table
          </h2>
          <p class="text-gray-600 mb-4 text-sm sm:text-base">
            Fully responsive table that switches to card layout on mobile. Click any row or card to view a detailed modal. Includes search, pagination, and smooth interactions for a modern UX.
          </p>
          <div class="text-blue-600 font-semibold group-hover:underline transition">
            Explore Table →
          </div>
        </div>
      </NuxtLink>

    </section>
  </div>
</template>

<script setup>
// Nothing required for main page
</script>
