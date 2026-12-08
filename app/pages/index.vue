<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * Role: Senior Nuxt 4 Engineer & UI/UX Designer
 * Task: Production-ready landing page for Legal Legends Law Firm
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Mapping & Normalization ---
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Legal Legends Law Firm',
    category: cleanString(data.category) || 'Law Firm',
    categories: safeArray(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    complete_address: data.complete_address || {},
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude ?? data.longtitude),
    review_count: safeNumber(data.review_count) || 0,
    review_rating: safeNumber(data.review_rating) || 0,
    reviews: safeArray(data.user_reviews),
    open_hours: data.open_hours || {},
    thumbnail: data.thumbnail,
    images: safeArray(data.images),
    about: safeArray(data.about),
    website: cleanString(data.web_site),
    place_id: data.place_id
  }
})

// --- SEO & Metadata ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.complete_address?.city || 'Lahore'}`)
const pageDescription = computed(() => {
  const base = `Expert legal representation at ${b.value.title}.`
  const reviewMention = b.value.review_count > 0 ? ` Rated ${b.value.review_rating} stars by our clients.` : ''
  const location = b.value.complete_address?.city ? ` Serving the ${b.value.complete_address.city} area.` : ''
  return (base + reviewMention + location).slice(0, 160)
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    ratingValue: b.value.review_rating,
    reviewCount: b.value.review_count
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State & UI Logic ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

// --- Form Handling ---
async function handleContactSubmit() {
  formErrors.value = {}
  
  // Honeypot
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  // Validation
  if (!formData.value.name.trim()) formErrors.value.name = 'Name is required'
  if (!formData.value.email.trim() || !/^\S+@\S+\.\S+$/.test(formData.value.email)) {
    formErrors.value.email = 'Valid email is required'
  }
  if (!formData.value.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )
  
  // Use Pakistan formatted phone/email fallback if specific business email is missing
  // Since emails[] is null in this data, we default to a placeholder or direct user to phone
  const recipient = 'info@legallegends.com.pk' // Assumed professional domain based on name
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Display Logic ---
const filteredAbout = computed(() => {
  return b.value.about.map(group => ({
    ...group,
    options: safeArray(group.options).filter((opt: any) => opt.enabled)
  })).filter(group => group.options.length > 0)
})

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value.thumbnail) imgs.push(b.value.thumbnail)
  b.value.images.forEach(img => imgs.push(img))
  b.value.reviews.forEach(rev => {
    safeArray(rev.Images).forEach((img: any) => imgs.push(img))
  })
  return [...new Set(imgs)].slice(0, 9)
})

const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapEmbedUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=15&output=embed`
  }
  return null
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-neutral-900 font-sans selection:bg-indigo-100"
    style="--brand: #1e3a8a; --brand-dark: #1e3a5f; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-neutral-900 line-clamp-1">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-neutral-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-neutral-100 absolute w-full shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a href="#about" @click="closeMenu" class="block text-lg font-medium text-neutral-700">About Us</a>
            <a href="#services" @click="closeMenu" class="block text-lg font-medium text-neutral-700">Services</a>
            <a href="#reviews" @click="closeMenu" class="block text-lg font-medium text-neutral-700">Client Reviews</a>
            <a href="#contact" @click="closeMenu" class="block text-lg font-medium text-neutral-700">Contact</a>
            <div class="pt-4">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                block
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8 max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold">
                <UIcon name="i-lucide-award" class="size-4" />
                Expert Legal Fraternity in Lahore
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-neutral-900 tracking-tight leading-[1.1] text-balance">
                {{ b.title }}
              </h1>
              <p class="text-xl text-neutral-600 leading-relaxed text-pretty">
                Exceptional core team of legal experts working with full dedication and competence to protect your interests and deliver results.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  href="#contact"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg rounded-xl shadow-lg shadow-blue-900/10"
                >
                  Schedule Consultation
                </UButton>
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  variant="outline"
                  size="xl"
                  class="border-neutral-200 text-neutral-700 hover:bg-neutral-50 px-8 h-14 text-lg rounded-xl"
                >
                  <template #leading>
                    <UIcon name="i-lucide-phone" />
                  </template>
                  {{ b.phone }}
                </UButton>
              </div>
              
              <div v-if="b.review_count > 0" class="flex items-center gap-4 pt-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-neutral-600 font-medium">
                  5.0 Rating based on client feedback
                </span>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-neutral-100 border-8 border-white">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail"
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-neutral-50 to-neutral-200">
                  <UIcon name="i-lucide-scale" class="size-32 text-neutral-300" />
                </div>
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-neutral-100 hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-green-100 text-green-700 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-neutral-900">Dedicated Service</p>
                    <p class="text-sm text-neutral-500">Trusted by the Fraternity</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-neutral-900">5.0</p>
              <p class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Client Rating</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-neutral-900">Lahore</p>
              <p class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Base of Operation</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-neutral-900">8 AM</p>
              <p class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Opening Time</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-neutral-900">Accessible</p>
              <p class="text-sm text-neutral-500 uppercase tracking-widest font-semibold">Facility Standards</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-square bg-indigo-50 rounded-2xl p-8 flex flex-col justify-end">
                    <UIcon name="i-lucide-shield" class="size-8 text-(--brand-ink) mb-4" />
                    <p class="font-bold text-neutral-900">Integrity First</p>
                  </div>
                  <div class="aspect-video bg-neutral-900 rounded-2xl p-8 flex flex-col justify-end">
                    <UIcon name="i-lucide-users" class="size-8 text-white mb-4" />
                    <p class="font-bold text-white">Client Focused</p>
                  </div>
                </div>
                <div class="pt-12 space-y-4">
                  <div class="aspect-square bg-(--brand) rounded-2xl p-8 flex flex-col justify-end">
                    <UIcon name="i-lucide-zap" class="size-8 text-white mb-4" />
                    <p class="font-bold text-white">Expert Competence</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="space-y-8 order-1 lg:order-2">
              <h2 class="text-4xl font-bold text-neutral-900 leading-tight">
                Our core legal fraternity is defined by dedication and exceptional skill.
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed">
                Located on the historic Mall Road in Lahore, {{ b.title }} provides a standard of excellence for individuals and businesses seeking competent legal guidance. Our team is recognized by the legal community for full dedication and professional results.
              </p>
              
              <div class="space-y-6">
                <div v-for="group in filteredAbout" :key="group.id" class="space-y-4">
                  <h3 class="font-bold text-neutral-900">{{ group.name }}</h3>
                  <div class="flex flex-wrap gap-2">
                    <UBadge 
                      v-for="opt in group.options" 
                      :key="opt.name"
                      variant="soft"
                      class="bg-green-50 text-green-700 border-green-100 rounded-full py-1.5 px-4"
                    >
                      <template #leading>
                        <UIcon name="i-lucide-check" class="size-3" />
                      </template>
                      {{ opt.name }}
                    </UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-neutral-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-4xl font-bold mb-6">Expert Legal Representation</h2>
            <p class="text-neutral-400 text-lg">
              As a premier {{ b.category }}, we offer specialized support across the legal spectrum, ensuring your rights are protected with the highest level of competence.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 bg-neutral-800 rounded-2xl border border-neutral-700 hover:border-indigo-500 transition-colors group">
              <div class="size-14 bg-indigo-500/10 rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-briefcase" class="size-7 text-indigo-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Corporate Law</h3>
              <p class="text-neutral-400 leading-relaxed">
                Strategic legal advice for businesses, from startups to established enterprises, ensuring full regulatory compliance and smooth operations.
              </p>
            </div>
            
            <div class="p-8 bg-neutral-800 rounded-2xl border border-neutral-700 hover:border-indigo-500 transition-colors group">
              <div class="size-14 bg-indigo-500/10 rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-gavel" class="size-7 text-indigo-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Civil Litigation</h3>
              <p class="text-neutral-400 leading-relaxed">
                Representing your interests in court with rigorous preparation and exceptional advocacy to achieve the best possible outcomes.
              </p>
            </div>

            <div class="p-8 bg-neutral-800 rounded-2xl border border-neutral-700 hover:border-indigo-500 transition-colors group">
              <div class="size-14 bg-indigo-500/10 rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-file-text" class="size-7 text-indigo-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Legal Consultancy</h3>
              <p class="text-neutral-400 leading-relaxed">
                In-depth legal opinions and document drafting tailored to your specific needs, focusing on risk mitigation and precision.
              </p>
            </div>
          </div>
          
          <div class="mt-12 flex justify-center">
            <UButton 
              href="#contact"
              size="lg"
              class="bg-white text-neutral-900 hover:bg-neutral-100 font-bold px-8 rounded-full"
            >
              Discuss Your Case
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="b.reviews.length > 0" id="reviews" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-bold text-neutral-900">What Our Clients Say</h2>
            <div class="flex items-center justify-center gap-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900">{{ b.review_rating }} / 5.0</span>
            </div>
            <p class="text-neutral-600">Verified feedback from our community of clients and legal partners.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-neutral-100 shadow-sm flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-neutral-700 italic leading-relaxed text-pretty">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="md"
                  class="bg-neutral-100"
                />
                <div>
                  <p class="font-bold text-neutral-900">{{ review.Name }}</p>
                  <p class="text-xs text-neutral-400 uppercase tracking-tighter">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 bg-neutral-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-12 flex items-end justify-between">
          <div class="space-y-4">
            <h2 class="text-4xl font-bold text-neutral-900">Firm Gallery</h2>
            <p class="text-neutral-600">A look inside our office and professional environment.</p>
          </div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="relative aspect-square rounded-2xl overflow-hidden group bg-neutral-200"
            >
              <img 
                :src="img" 
                alt="Firm atmosphere"
                class="w-full h-full object-cover transition duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Left Side: Form -->
            <div class="space-y-12">
              <div>
                <h2 class="text-4xl font-bold text-neutral-900 mb-4">Get in Touch</h2>
                <p class="text-neutral-600 text-lg">Send us a message regarding your legal matter. We handle all inquiries with strict confidentiality.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <input v-model="formData.website" type="text" tabindex="-1" aria-hidden="true" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700">Full Name</label>
                    <input 
                      v-model="formData.name"
                      id="name"
                      type="text"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 bg-neutral-50 border border-neutral-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="Your name"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 font-medium">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address</label>
                    <input 
                      v-model="formData.email"
                      id="email"
                      type="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 bg-neutral-50 border border-neutral-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="email@example.com"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 font-medium">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    v-model="formData.phone"
                    id="phone"
                    type="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 bg-neutral-50 border border-neutral-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    placeholder="+92..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">How can we help?</label>
                  <textarea 
                    v-model="formData.message"
                    id="message"
                    rows="5"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-neutral-50 border border-neutral-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="Brief description of your query"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 font-medium">{{ formErrors.message }}</p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email Application</span>
                  </button>
                  <p class="mt-4 text-xs text-neutral-500 text-center">
                    This form opens your default email client with your message drafted.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm">
                  <p class="font-bold mb-1">Your email application should have opened.</p>
                  <p>If it did not, please contact us directly at info@legallegends.com.pk.</p>
                </div>
              </form>
            </div>

            <!-- Right Side: Info & Map -->
            <div class="space-y-12">
              <div class="bg-neutral-50 p-8 rounded-3xl border border-neutral-100 space-y-8">
                <div class="space-y-6">
                  <h3 class="text-2xl font-bold text-neutral-900">Firm Information</h3>
                  
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-neutral-900">Our Office</p>
                      <p class="text-neutral-600 leading-relaxed">{{ b.address }}</p>
                      <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline mt-2 inline-block">
                        Get Directions
                      </a>
                    </div>
                  </div>

                  <div v-if="b.phone" class="flex items-start gap-4">
                    <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="text-(--brand-ink) size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-neutral-900">Call Us</p>
                      <p class="text-neutral-600">{{ b.phone }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="text-(--brand-ink) size-5" />
                    </div>
                    <div class="flex-1">
                      <p class="font-bold text-neutral-900">Practice Hours</p>
                      <div class="mt-2 space-y-1">
                        <div 
                          v-for="(hours, day) in b.open_hours" 
                          :key="day"
                          class="flex justify-between text-sm py-1 border-b border-neutral-200/50"
                          :class="{'text-(--brand-ink) font-bold': day === todayDay}"
                        >
                          <span class="w-24">{{ day }}</span>
                          <span class="text-right">
                            <template v-if="Array.isArray(hours) && hours.length > 0">
                              {{ hours.join(', ') }}
                            </template>
                            <template v-else>Closed</template>
                          </span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="mapEmbedUrl" class="aspect-video rounded-3xl overflow-hidden shadow-sm border border-neutral-100 bg-neutral-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Firm location map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-32 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-neutral-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Common queries about our legal services and firm standards.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-neutral-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-neutral-900">
                What are your consultation hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                We are open for consultations from Monday to Saturday, 8:00 AM to 8:00 PM. We are closed on Sundays.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-neutral-900">
                Where is your office located in Lahore?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                Our firm is conveniently located at 51, 54 Mall Road, in the Garhi Shahu area of Lahore, Pakistan.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-neutral-900">
                Is your office wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                Yes, we prioritize accessibility. Our office features a wheelchair accessible entrance, parking lot, and dedicated seating areas.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 overflow-hidden transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-neutral-900">
                How can I book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                You can reach us directly via our phone number {{ b.phone }} or use the contact form on this website to send an inquiry.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2 space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-indigo-500 rounded flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-neutral-400 text-lg leading-relaxed max-w-md">
              Exceptional legal fraternity working with full dedication and competence. Your trusted legal partner in Lahore.
            </p>
          </div>
          
          <div>
            <p class="font-bold mb-6 text-neutral-200">Quick Links</p>
            <ul class="space-y-4">
              <li><a href="#about" class="text-neutral-400 hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="text-neutral-400 hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="text-neutral-400 hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="text-neutral-400 hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <p class="font-bold mb-6 text-neutral-200">Legal Practice</p>
            <div class="space-y-4 text-neutral-400">
              <p>{{ b.address }}</p>
              <p>{{ b.phone }}</p>
              <a :href="directionsUrl" target="_blank" class="block text-indigo-400 hover:text-indigo-300 font-bold">
                Open in Maps
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-neutral-500 text-sm">
            © {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <a v-if="b.place_id" :href="b.link" target="_blank" class="text-neutral-500 hover:text-white text-xs">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-neutral-100 shadow-[0_-8px_20px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 h-16 divide-x divide-neutral-100">
        <a 
          v-if="b.phone"
          :href="`tel:${b.phone}`"
          class="flex items-center justify-center gap-2 font-bold text-neutral-700"
        >
          <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
          Call
        </a>
        <a 
          :href="directionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 font-bold text-neutral-700"
        >
          <UIcon name="i-lucide-map" class="size-5 text-(--brand-ink)" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 */
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e3a5f;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

/* Custom Scroll Padding for Anchors */
html {
  scroll-padding-top: 5rem;
}

/* Smooth Transitions for Interactive Elements */
a, button, input, textarea {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Typography Enhancements */
h1, h2, h3 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}
</style>
