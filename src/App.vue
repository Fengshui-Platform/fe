<script setup lang="ts">
import AppToastContainer from '@/components/common/AppToastContainer.vue'
import SystemSuspendedModal from '@/components/common/SystemSuspendedModal.vue'
import { IS_SYSTEM_SUSPENDED } from '@/config/maintenance'
</script>

<template>
  <div :inert="IS_SYSTEM_SUSPENDED || undefined">
    <RouterView />
    <AppToastContainer />
  </div>
  <SystemSuspendedModal v-if="IS_SYSTEM_SUSPENDED" />
</template>
