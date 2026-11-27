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
  <Teleport to="body">
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="system-suspended-title"
      class="fixed inset-0 z-[9999] flex items-center justify-center p-4 select-none"
    >
      <!-- Backdrop -->
      <div class="absolute inset-0 bg-bg-base/85 backdrop-blur-md" />

      <!-- Modal panel -->
      <div
        class="relative z-10 w-full max-w-md imperial-card bg-bg-card/95 rounded-2xl shadow-glow-mystic p-8 sm:p-10 text-center"
      >
        <div class="mx-auto mb-6 w-16 h-16 seal-badge bg-bg-surface/80">
          <span class="text-2xl text-gold animate-shimmer-gold" aria-hidden="true">✦</span>
        </div>

        <p class="celestial-tag mb-4">Thông báo hệ thống</p>

        <h2
          id="system-suspended-title"
          class="font-serif text-2xl sm:text-3xl font-semibold gradient-text-gold leading-snug mb-4"
        >
          Hệ thống sẽ ngưng hoạt động
        </h2>

        <p class="text-text-secondary text-sm sm:text-base leading-relaxed">
          Hệ thống hiện đang tạm ngưng hoạt động.
          Mong quý khách thông cảm vì sự bất tiện này.
        </p>
      </div>
    </div>
  </Teleport>
</template>
