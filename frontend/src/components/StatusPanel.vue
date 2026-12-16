<script setup lang="ts">
import { computed } from 'vue'
import type { SelfInfo, UserInfo } from '@/composables/useStatus'

const props = defineProps<{
  self: SelfInfo | null | undefined
  user: UserInfo | null | undefined
  state: string
}>()

const AUTH_STATES = new Set(['NoState', 'NeedsLogin', 'NeedsMachineAuth'])
const displayState = computed(() =>
  AUTH_STATES.has(props.state) ? 'NeedsAuthentication' : props.state
)
</script>

<template>
  <div>
    <div class="flex items-center gap-3 mb-4">
      <div
        class="w-2.5 h-2.5 rounded-full shrink-0"
        :class="displayState === 'Running' ? 'bg-green-500 shadow-[0_0_8px_rgba(34,197,94,0.4)]' : displayState === 'NeedsAuthentication' ? 'bg-amber-500' : 'bg-red-500'"
      />
      <span class="text-base font-semibold">{{ displayState }}</span>
    </div>
    <div class="grid grid-cols-[auto_1fr] gap-x-3 gap-y-1 text-sm">
      <span class="text-muted-foreground">Network</span>
      <span class="font-mono break-all">{{ user?.DisplayName || '—' }}</span>
      <span class="text-muted-foreground">Hostname</span>
      <span class="font-mono break-all">{{ self?.HostName || '—' }}</span>
      <span class="text-muted-foreground">Node Name</span>
      <span class="font-mono break-all">{{ self?.DNSName || '—' }}</span>
      <span class="text-muted-foreground">Node ID</span>
      <span class="font-mono break-all">{{ self?.ID || '—' }}</span>
      <span class="text-muted-foreground">IPs</span>
      <span class="font-mono break-all">{{ self?.TailscaleIPs?.join(', ') || '—' }}</span>
    </div>
  </div>
</template>
