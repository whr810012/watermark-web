<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { hardenHistoryUrlForUstat } from '../utils/ustatHistoryGuard'

/** UStat 公开统计脚本（可被 VITE_USTAT_SCRIPT_URL 覆盖） */
const DEFAULT_USTAT_SRC =
  'https://019fabc0-87bd-7e89-a06c-cb7ed14b0ff3.spst2.com/ustat.js'

const envSrc = (import.meta.env.VITE_USTAT_SCRIPT_URL as string | undefined)?.trim()
const scriptSrc = envSrc || (import.meta.env.PROD ? DEFAULT_USTAT_SRC : undefined)

let scriptEl: HTMLScriptElement | null = null

onMounted(() => {
  if (!scriptSrc || typeof document === 'undefined') return

  const existing = document.querySelector<HTMLScriptElement>(`script[src="${scriptSrc}"]`)
  if (existing) {
    hardenHistoryUrlForUstat()
    return
  }

  scriptEl = document.createElement('script')
  scriptEl.async = true
  scriptEl.src = scriptSrc
  scriptEl.addEventListener('load', () => hardenHistoryUrlForUstat(), { once: true })
  document.head.appendChild(scriptEl)
})

onUnmounted(() => {
  scriptEl?.remove()
  scriptEl = null
})
</script>

<template>
  <span class="site-analytics" aria-hidden="true" />
</template>
