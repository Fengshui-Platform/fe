<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'

let prevBodyOverflow = ''
let prevHtmlOverflow = ''

onMounted(() => {
  prevBodyOverflow = document.body.style.overflow
  prevHtmlOverflow = document.documentElement.style.overflow
  document.body.style.overflow = 'hidden'
  document.documentElement.style.overflow = 'hidden'
})

onUnmounted(() => {
  document.body.style.overflow = prevBodyOverflow
  document.documentElement.style.overflow = prevHtmlOverflow
})
</script>

<template>
  <main
    role="dialog"
    aria-modal="true"
    aria-labelledby="system-suspended-title"
    class="min-h-screen w-full flex items-center justify-center p-4 select-none relative overflow-hidden"
  >
    <!-- Ambient backdrop -->
    <div class="fixed inset-0 bg-bg-base/75 backdrop-blur-sm pointer-events-none" />

    <!-- Modal panel -->
    <div
      class="relative z-10 w-full max-w-md imperial-card bg-bg-card/95 rounded-2xl shadow-glow-mystic p-8 sm:p-10 text-center"
    >
      <div class="flex justify-center mb-5">
        <div class="w-16 h-16 seal-badge bg-bg-surface/80">
          <span class="text-2xl text-gold animate-shimmer-gold" aria-hidden="true">✦</span>
        </div>
      </div>

      <p class="celestial-tag mb-4">Thông báo hệ thống</p>

      <h1
        id="system-suspended-title"
        class="font-serif text-2xl sm:text-3xl font-semibold gradient-text-gold leading-snug mb-4"
      >
        Hệ thống sẽ ngưng hoạt động
      </h1>

      <p class="text-text-secondary text-sm sm:text-base leading-relaxed">
        Hệ thống hiện đang tạm ngưng hoạt động.
        Mong quý khách thông cảm vì sự bất tiện này.
      </p>
    </div>
  </main>
</template>
