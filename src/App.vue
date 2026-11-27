<script setup lang="ts">
import AppToastContainer from '@/components/common/AppToastContainer.vue'
import SystemSuspendedModal from '@/components/common/SystemSuspendedModal.vue'
import { IS_SYSTEM_SUSPENDED } from '@/config/maintenance'
</script>

<template>
  <SystemSuspendedModal v-if="IS_SYSTEM_SUSPENDED" />
  <template v-else>
    <RouterView />
    <AppToastContainer />
  </template>
</template>
