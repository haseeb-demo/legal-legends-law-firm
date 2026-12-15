<script setup lang="ts">
// pages/index.vue (or any page / layout)
import type { OgImageVariant } from '../../app.config'

const appConfig = useAppConfig()

// optional per-page overrides, keyed by variant key
// e.g. { story: { ctaText: 'Swipe up' } }
const overrides: Record<string, Record<string, unknown>> = {}

// Nuxt's generated AppConfig type can collapse arrays to `{}`, so cast explicitly
const defaults = (appConfig.ogImageDefaults ?? {}) as Record<string, unknown>
const variants = ((appConfig.ogImages ?? []) as unknown as OgImageVariant[])
  .filter(v => v.enabled !== false)

for (const v of variants) {
  const props = {
    ...defaults,
    ...(v.props ?? {}),
    ...(overrides[v.key] ?? {}),
    // the components read their canvas size from these props
    width: v.width,
    height: v.height
  }

  // nuxt-og-image v5 signature: (component, props, options).
  // The key keeps each variant as its own og:image entry.
  defineOgImage(v.component, props, {
    key: v.key,
    width: v.width,
    height: v.height
  })
}
</script>

<template>
  <div>
    <h1>Page content</h1>
  </div>
</template>
