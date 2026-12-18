throw createError({ statusCode: 500, statusMessage: 'Testing dynamic error page!' })
<script setup lang="ts">
import type { NuxtError } from '#app'

const props = defineProps<{
  error: NuxtError
}>()

const handleError = () => clearError({ redirect: '/' })
</script>

<template>
  <div class="min-h-screen bg-[#182615] text-[#fdfbf7] flex flex-col items-center justify-center p-4 text-center">
    <h1 class="text-8xl font-black text-[#a3b18a] mb-2">
      {{ error?.statusCode || 404 }}
    </h1>
    <h2 class="text-2xl font-bold mb-4">
      {{ error?.statusCode === 404 ? 'Page Not Found' : 'Something Went Wrong' }}
    </h2>
    <p class="text-[#dad7cd] mb-6 max-w-md">
      {{ error?.statusMessage || error?.message || 'The requested page could not be found.' }}
    </p>
    <button
      @click="handleError"
      class="px-6 py-2.5 bg-[#4f6f43] hover:bg-[#5c8350] text-[#fdfbf7] rounded-full text-xs font-bold uppercase transition"
    >
      Back to Home
    </button>
  </div>
</template>