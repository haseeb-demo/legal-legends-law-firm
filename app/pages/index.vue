<script setup lang="ts">
// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (result && result.toLowerCase() !== 'n/a') ? result : ''
}

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Page metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Legal Firm'} | Law Firm in ${b.value?.complete_address?.city || 'Lahore'}`,
  description: 'Professional legal services with dedication and competence. Contact Legal Legends Law Firm in Lahore for expert legal counsel.',
  ogTitle: `${b.value?.title || 'Legal Firm'}`,
  ogDescription: 'Professional legal services in Lahore. Experienced team dedicated to your case.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

definePageMeta({ colorMode: 'light' })

const isMenuOpen = ref(false)
const today = ref(new Date().getDay())

const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

const contactMethods = computed(() => {
  const methods = []
  if (b.value?.phone) methods.push({ label: 'Phone', value: b.value.phone, icon: 'i-lucide-phone', href: `tel:${b.value.phone.replace(/\s/g, '')}` })
  if (b.value?.emails?.[0]) methods.push({ label: 'Email', value: b.value.emails[0], icon: 'i-lucide-mail', href: `mailto:${b.value.emails[0]}` })
  return methods
})

// Form state
const form = reactive({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  const mailto = `mailto:${b.value?.emails?.[0] || ''}?subject=${encodeURIComponent('Enquiry from ' + form.name)}&body=${encodeURIComponent(`Name: ${form.name}\nPhone: ${form.phone}\n\n${form.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <!-- Navigation -->
    <header class="fixed top-0 z-50 w-full border-b border-gray-100 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4">
        <a href="#top" class="text-xl font-bold text-(--brand)">{{ b?.title || 'Law Firm' }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md">Contact Us</a>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen"><UIcon name="i-lucide-menu" /></button>
      </nav>
    </header>

    <main class="pt-20">
      <!-- Hero -->
      <section id="top" class="mx-auto max-w-7xl px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-4xl md:text-6xl font-bold tracking-tight mb-6">Expert Legal Counsel in {{ b?.complete_address?.city || 'Lahore' }}</h1>
          <p class="text-lg text-gray-600 mb-8">Dedicated team providing competent legal representation. We handle your case with the utmost professional dedication.</p>
          <div class="flex gap-4">
            <a href="#contact" class="bg-(--brand) text-white px-6 py-3 rounded-md font-semibold">Get Legal Advice</a>
          </div>
        </div>
        <div class="h-64 md:h-96 bg-gray-100 rounded-2xl overflow-hidden">
          <img src="https://images.unsplash.com/photo-1589829545856-d44105260172?q=80&w=1600" alt="Professional Law Office" class="w-full h-full object-cover" />
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">Our Commitment</h2>
          <p class="text-gray-700 leading-relaxed">Legal Legends Law Firm is committed to delivering exceptional legal services. Our core team operates with full dedication and competence, ensuring that every client receives high-quality professional representation tailored to their unique legal needs.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in b?.user_reviews" :key="review.review_id" class="border p-6 rounded-lg">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 italic">"{{ review.text_original }}"</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="mx-auto max-w-7xl px-4 py-16">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8">Reach out for professional assistance. We are available Monday through Saturday.</p>
            <div class="space-y-4">
              <a v-for="method in contactMethods" :key="method.label" :href="method.href" class="flex items-center gap-3 text-(--brand)">
                <UIcon :name="method.icon" />
                <span>{{ method.value }}</span>
              </a>
              <p class="text-gray-600">{{ address }}</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="border p-6 rounded-lg space-y-4">
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-1"><label class="text-sm font-medium">Name</label><input v-model="form.name" required class="w-full border p-2 rounded" /></div>
              <div class="space-y-1"><label class="text-sm font-medium">Phone</label><input v-model="form.phone" type="tel" class="w-full border p-2 rounded" /></div>
            </div>
            <div class="space-y-1"><label class="text-sm font-medium">Email</label><input v-model="form.email" type="email" required class="w-full border p-2 rounded" /></div>
            <div class="space-y-1"><label class="text-sm font-medium">Message</label><textarea v-model="form.message" required class="w-full border p-2 rounded h-32" /></div>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md">Open in Email App</button>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t bg-gray-50 py-12 px-4 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Law Firm' }}. All rights reserved.</p>
    </footer>
  </div>
</template>
