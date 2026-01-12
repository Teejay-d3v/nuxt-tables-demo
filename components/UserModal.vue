<template>
  <div
    v-if="user"
    class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
  >
    <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md p-6 relative">
      <!-- Close Button -->
      <button
        @click="$emit('close')"
        class="absolute top-4 right-4 text-gray-500 hover:text-gray-700 text-2xl font-bold"
      >
        &times;
      </button>

      <!-- User Avatar & Name -->
      <div class="flex flex-col items-center mb-4">
        <img
          :src="user.picture.large"
          alt="User Avatar"
          class="rounded-full w-28 h-28 border-4 border-blue-200 shadow-md mb-2"
        />
        <h2 class="text-2xl font-bold text-gray-800">
          {{ user.name.first }} {{ user.name.last }}
        </h2>

        <!-- Action Buttons: Thumbs-Up & Heart -->
        <div class="flex gap-6 mt-3">
          <button
            @click="toggleLike(user)"
            class="flex items-center gap-1 transition transform hover:scale-110"
            :class="user.liked ? 'text-blue-500' : 'text-gray-500 hover:text-blue-500'"
          >
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="w-6 h-6">
              <path
                v-if="user.liked"
                fill="currentColor"
                d="M2 21h4V9H2v12zM22 10c0-1.1-.9-2-2-2h-6.31l.95-4.57.03-.32c0-.41-.17-.79-.44-1.06L13.17 2 7.59 7.59C7.22 7.95 7 8.45 7 9v9c0 1.1.9 2 2 2h7c.83 0 1.54-.5 1.84-1.22l3.02-7.05c.09-.23.14-.47.14-.73v-1z"
              />
              <path
                v-else
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                d="M2 21h4V9H2v12zM22 10c0-1.1-.9-2-2-2h-6.31l.95-4.57.03-.32c0-.41-.17-.79-.44-1.06L13.17 2 7.59 7.59C7.22 7.95 7 8.45 7 9v9c0 1.1.9 2 2 2h7c.83 0 1.54-.5 1.84-1.22l3.02-7.05c.09-.23.14-.47.14-.73v-1z"
              />
            </svg>
            <span class="font-semibold">{{ user.liked ? 'Liked' : 'Like' }}</span>
          </button>

          <button
            @click="toggleHeart(user)"
            class="flex items-center gap-1 transition transform hover:scale-110"
            :class="user.hearted ? 'text-red-500' : 'text-gray-500 hover:text-red-500'"
          >
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="w-6 h-6">
              <path
                v-if="user.hearted"
                fill="currentColor"
                d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
              />
              <path
                v-else
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
              />
            </svg>
            <span class="font-semibold">{{ user.hearted ? 'Loved' : 'Love' }}</span>
          </button>
        </div>
      </div>

      <!-- User Details -->
      <div class="space-y-3 text-gray-700 mt-4">
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-blue-500" fill="currentColor" viewBox="0 0 20 20">
            <path d="M2.003 5.884L10 9l7.997-3.116A1 1 0 0017 5H3a1 1 0 00-.997.884z"/>
            <path d="M18 8.118l-8 3.118-8-3.118V14a1 1 0 001 1h14a1 1 0 001-1V8.118z"/>
          </svg>
          <a :href="`mailto:${user.email}`" class="text-blue-600 hover:underline break-words">
            {{ user.email }}
          </a>
        </div>

        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 20 20">
            <path d="M2 5a2 2 0 012-2h3v2H4v10h3v2H4a2 2 0 01-2-2V5z"/>
            <path d="M12 3h4a2 2 0 012 2v10a2 2 0 01-2 2h-4v-2h4V5h-4V3z"/>
          </svg>
          <a :href="`tel:${user.phone}`" class="text-green-600 hover:underline">
            {{ user.phone }}
          </a>
        </div>

        <!-- Location clickable -->
        <div class="flex items-start gap-2">
          <svg class="w-5 h-5 text-yellow-500 mt-1" fill="currentColor" viewBox="0 0 20 20">
            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-11a1 1 0 10-2 0v3a1 1 0 001 1h2a1 1 0 100-2h-1V7z" clip-rule="evenodd"/>
          </svg>
          <a
            :href="`https://www.google.com/maps?q=${user.location.coordinates.latitude},${user.location.coordinates.longitude}`"
            target="_blank"
            class="text-yellow-600 hover:underline"
          >
            {{ user.location.street.number }} {{ user.location.street.name }},
            {{ user.location.city }}, {{ user.location.state }},
            {{ user.location.country }} - {{ user.location.postcode }}
          </a>
        </div>

        <div class="flex items-center gap-2">
          <svg class="w-5 h-5 text-red-500" fill="currentColor" viewBox="0 0 20 20">
            <path d="M6 2a2 2 0 00-2 2v14l6-3 6 3V4a2 2 0 00-2-2H6z"/>
          </svg>
          <span>
            Date of Birth: {{ new Date(user.dob.date).toLocaleDateString() }} ({{ user.dob.age }} yrs)
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({ user: Object })

const toggleLike = (user) => { if (user) user.liked = !user.liked }
const toggleHeart = (user) => { if (user) user.hearted = !user.hearted }
</script>
