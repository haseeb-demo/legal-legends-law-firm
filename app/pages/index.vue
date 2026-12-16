<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { definePageMeta, useFetch, useSeoMeta, useHead, useSchemaOrg, defineLocalBusiness, defineWebPage, defineWebSite, defineOgImage } from '#imports'

/**
 * BRAND STYLING
 * Navy Blue & Deep Gold for a professional legal aesthetic.
 */
definePageMeta({
  colorMode: 'light'
})

// Business Data Source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Hardcoded fallback if needed, but 'live' is primary
const b = computed(() => live.value || {})

// Helper: Clean string values
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

// Helper: Safe arrays
const safeArr = <T>(arr: unknown): T[] => Array.isArray(arr) ? arr as T[] : []

// Helper: Valid numbers
const safeNum = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived Values
const businessName = computed(() => clean(b.value?.title) || 'Legal Legends Law Firm')
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')
const phone = computed(() => clean(b.value?.phone))
const address = computed(() => clean(b.value?.address))
const reviews = computed(() => {
  const r1 = safeArr(b.value?.user_reviews)
  const r2 = safeArr(b.value?.user_reviews_extended)
  const combined = [...r1, ...r2]
  // Deduplicate by review_id
  const seen = new Set()
  return combined.filter(r => {
    const id = r?.review_id || r?.Name || r?.Description
    if (seen.has(id)) return false
    seen.add(id)
    return !!(clean(r?.Description) || clean(r?.text_original))
  }).slice(0, 6)
})

// Images
const galleryImages = computed(() => {
  const imgs = safeArr<string>(b.value?.images)
  const thumb = clean(b.value?.thumbnail)
  const reviewImgs = reviews.value.flatMap(r => safeArr<string>(r?.Images)).filter(Boolean)
  const all = [...new Set([thumb, ...imgs, ...reviewImgs])].filter(i => i && typeof i === 'string')
  return all.slice(0, 9)
})

// Accessibility Attributes
const accessibilityOptions = computed(() => {
  const groups = safeArr<{ name: string, options: any[] }>(b.value?.about)
  const access = groups.find(g => g.name?.toLowerCase() === 'accessibility')
  return safeArr<{ name: string, enabled: boolean }>(access?.options).filter(o => o.enabled)
})

// Today's Day Logic
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

// Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Legal Legends`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${clean(b.value?.emails?.[0]) || 'info@legallegends.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// SEO
const seoTitle = `${businessName.value} | Expert Legal Counsel in ${city.value}`
const seoDesc = computed(() => {
  const base = `${businessName.value} is a premier ${category.value} located on Mall Road, ${city.value}.`
  const feedback = reviews.value[0]?.text_original ? ` Reviewers describe us as: "${reviews.value[0].text_original.substring(0, 100)}..."` : ''
  return (base + feedback).substring(0, 160)
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc.value,
  ogTitle: seoTitle,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessName.value }),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: phone.value,
    image: clean(b.value?.thumbnail),
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude || b.value?.longtitude)
    },
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) ? hours[0]?.split('–')[0] : '',
      closes: Array.isArray(hours) ? hours[0]?.split('–')[1] : ''
    }))
  })
])

// Mandatory OG Images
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

// Stock Image Helpers
const getStock = (q: string) => `https://images.unsplash.com/photo-${q}?auto=format&fit=crop&q=80&w=1200`
const heroStock = getStock('1505664194762-8d97a9760836') // Professional law office
const servicesStock = getStock('1589829545856-d10d557cf95f') // Scales of justice
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
       style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a; --brand-gold: #a85700;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8" aria-label="Main navigation">
        <div class="flex justify-between h-20 items-center">
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl font-bold tracking-tight text-(--brand-ink) uppercase flex items-center gap-2">
              <UIcon name="i-lucide-gavel" class="size-6 text-(--brand-gold)" />
              {{ businessName }}
            </span>
          </div>
          
          <!-- Desktop Nav -->
          <div class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-lg text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-md">
              Contact Us
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button @click="toggleMenu" class="md:hidden p-2 rounded-md text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <div v-show="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100">
        <div class="px-4 pt-2 pb-6 space-y-2">
          <a href="#about" @click="isMenuOpen = false" class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">About Our Firm</a>
          <a href="#services" @click="isMenuOpen = false" class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Legal Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Success Stories</a>
          <a href="#contact" @click="isMenuOpen = false" class="block px-3 py-3 text-base font-bold text-(--brand-ink)">Contact Counsel</a>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 overflow-hidden lg:min-h-[85vh] flex items-center">
        <div class="absolute inset-0 z-0">
          <img :src="clean(b?.thumbnail) || heroStock" 
               alt="Legal Legends Law Firm Office" 
               class="w-full h-full object-cover opacity-30 grayscale-[0.5]" 
               loading="eager" 
               fetchpriority="high"
               referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 lg:py-32">
          <div class="max-w-3xl">
            <UBadge color="white" variant="subtle" class="mb-6 px-3 py-1 text-xs uppercase tracking-widest font-bold">
              Established Excellence in Lahore
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-white leading-tight mb-8 text-balance">
              Expert Advocacy, <br/>
              <span class="text-blue-400">Legends</span> of Justice.
            </h1>
            <p class="text-xl text-slate-300 mb-10 text-pretty leading-relaxed">
              {{ businessName }} delivers exceptional legal representation across {{ city }}. Our dedicated core team combines decades of competence with a relentless commitment to protecting your rights and achieving legendary results.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="flex items-center justify-center px-8 py-4 bg-(--brand) text-white rounded-xl font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-xl">
                Free Consultation
              </a>
              <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center px-8 py-4 bg-white/10 text-white border border-white/20 backdrop-blur-md rounded-xl font-bold text-lg hover:bg-white/20 transition-all">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                {{ phone }}
              </a>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5', i <= Math.round(b.review_rating) ? 'fill-current' : 'opacity-30']" />
              </div>
              <span class="text-sm font-medium tracking-wide">
                {{ b.review_rating }}/5 Rating from verified clients
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-center gap-4">
              <div class="size-12 bg-blue-50 rounded-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Location</p>
                <p class="text-sm font-semibold text-slate-900">{{ city }}</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 bg-blue-50 rounded-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Availability</p>
                <p class="text-sm font-semibold text-slate-900">
                  {{ today && b?.open_hours?.[today] ? b.open_hours[today][0] : 'Open Monday–Saturday' }}
                </p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 bg-blue-50 rounded-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Team</p>
                <p class="text-sm font-semibold text-slate-900">Exceptional Core Team</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 bg-blue-50 rounded-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-accessibility" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Access</p>
                <p class="text-sm font-semibold text-slate-900">Wheelchair Accessible</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="relative mb-12 lg:mb-0">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
                <img :src="heroStock" 
                     alt="Our Professional Legal Environment" 
                     class="w-full h-full object-cover"
                     loading="lazy"
                     referrerpolicy="no-referrer">
              </div>
              <div class="absolute -bottom-8 -right-8 bg-white p-8 rounded-2xl shadow-xl hidden sm:block border border-slate-100">
                <p class="text-4xl font-black text-(--brand-ink) mb-1">5.0</p>
                <p class="text-sm font-bold text-slate-500 uppercase">Client Rating</p>
              </div>
            </div>
            
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8">
                A Legacy of Dedication and Legal Competence
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we believe that every legal challenge requires a legendary response. Based in the heart of {{ city }} on Mall Road, our firm has built a reputation for meticulous advocacy and unwavering dedication to our clients' best interests.
                </p>
                <p>
                  Our team is recognized by the legal fraternity for their exceptional competence. We don't just provide counsel; we provide strategic partnerships that navigate the complexities of Pakistani law with precision and integrity.
                </p>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-8">
                  <li v-for="option in accessibilityOptions" :key="option.name" class="flex items-center gap-3 text-sm font-bold text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="text-green-600 size-5" />
                    {{ option.name }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-3xl sm:text-5xl font-bold text-slate-900 mb-6">Comprehensive Legal Solutions</h2>
            <p class="text-lg text-slate-600">
              Our multidisciplinary approach allows us to serve individuals and corporations across a wide spectrum of legal needs.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100 hover:shadow-lg transition-all group">
              <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-briefcase" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Corporate Law</h3>
              <p class="text-slate-600 mb-6">Strategic advice for businesses, from incorporation and governance to complex contract negotiations and compliance.</p>
            </div>
            
            <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100 hover:shadow-lg transition-all group">
              <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-scale" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Civil Litigation</h3>
              <p class="text-slate-600 mb-6">Expert representation in civil disputes, property litigation, and recovery matters within the Pakistani court system.</p>
            </div>

            <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100 hover:shadow-lg transition-all group">
              <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-users" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Family Law</h3>
              <p class="text-slate-600 mb-6">Compassionate and confidential guidance for sensitive family matters, ensuring your rights and future are secured.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Attributes -->
      <section class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-linear-to-l from-white/5 to-transparent"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:flex lg:items-center lg:justify-between gap-16">
            <div class="lg:w-1/2 mb-16 lg:mb-0">
              <h2 class="text-3xl sm:text-5xl font-bold mb-10 leading-tight">Why Clients Trust Our Legends</h2>
              <div class="space-y-12">
                <div class="flex gap-6">
                  <div class="flex-shrink-0 size-12 rounded-full bg-blue-500/20 flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-users-2" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Dedication to Justice</h4>
                    <p class="text-slate-400">Our core team works with full dedication, treating every case as their primary focus until success is achieved.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="flex-shrink-0 size-12 rounded-full bg-blue-500/20 flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-zap" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Proven Competence</h4>
                    <p class="text-slate-400">We maintain an exceptional standard of legal fraternity competence, navigating complex procedures with ease.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="flex-shrink-0 size-12 rounded-full bg-blue-500/20 flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-map" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">Mall Road Accessibility</h4>
                    <p class="text-slate-400">Centrally located with wheelchair accessibility, ensuring every client can consult with us comfortably.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl border border-white/10 relative">
                <img :src="servicesStock" 
                     alt="Justice and Integrity" 
                     class="w-full h-full object-cover opacity-60"
                     loading="lazy"
                     referrerpolicy="no-referrer">
                <div class="absolute inset-0 flex items-center justify-center p-12 text-center">
                  <p class="text-3xl font-serif italic text-blue-100 leading-relaxed">
                    "Exceptional core team... working with full dedication and competence."
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div>
              <h2 class="text-3xl sm:text-5xl font-bold text-slate-900 mb-4">Client Testimonials</h2>
              <p class="text-lg text-slate-600">Hear directly from those we've successfully represented.</p>
            </div>
            <div v-if="b?.review_count" class="bg-slate-50 p-6 rounded-2xl flex items-center gap-6 border border-slate-100">
              <div class="text-center">
                <p class="text-3xl font-bold text-slate-900">{{ b.review_rating }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div>
                <p class="text-sm font-bold text-slate-900 uppercase tracking-wide">Perfect Rating</p>
                <p class="text-xs text-slate-500">{{ b.review_count }} Verified Google Reviews</p>
              </div>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 bg-slate-50 rounded-3xl border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <div class="flex text-yellow-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 italic leading-relaxed grow">
                "{{ clean(review.text_original || review.Description) }}"
              </p>
              <p class="mt-6 text-xs font-bold text-slate-400 uppercase tracking-widest">{{ review.When || 'Recently' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center uppercase tracking-widest">Gallery & Firm Environment</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-2xl overflow-hidden shadow-sm group">
              <img :src="img" 
                   :alt="`Gallery Image ${idx + 1}`" 
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                   loading="lazy"
                   referrerpolicy="no-referrer">
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Consultation Hours</h2>
              <p class="text-slate-600 mb-8 leading-relaxed">
                We are available for professional consultations at our Mall Road chambers. Please note our timings to ensure our legal experts are ready to assist you.
              </p>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     :class="['flex justify-between items-center py-3 border-b border-slate-50', today === day ? 'text-(--brand-ink) font-bold' : 'text-slate-600']">
                  <span class="flex items-center gap-3">
                    <UIcon v-if="today === day" name="i-lucide-arrow-right" class="size-4" />
                    {{ day }}
                  </span>
                  <span>{{ hours[0] }}</span>
                </div>
              </div>
            </div>

            <!-- Location Details -->
            <div v-if="address" class="space-y-8">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Chambers</h2>
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <div class="flex gap-4 mb-6">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0" />
                  <p class="text-lg font-medium text-slate-700 leading-tight">
                    {{ address }}
                  </p>
                </div>
                <div class="flex gap-4 mb-8">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" />
                  <p class="text-lg font-bold text-slate-900 tracking-tight">
                    {{ phone }}
                  </p>
                </div>
                
                <div v-if="safeNum(b?.latitude) && safeNum(b?.longitude || b?.longtitude)" class="aspect-video w-full rounded-2xl overflow-hidden border border-slate-200">
                  <iframe 
                    width="100%" 
                    height="100%" 
                    frameborder="0" 
                    scrolling="no" 
                    marginheight="0" 
                    marginwidth="0" 
                    loading="lazy"
                    :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                  ></iframe>
                </div>
                
                <a :href="clean(b?.link) || `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" 
                   target="_blank" 
                   rel="noopener noreferrer"
                   class="mt-8 flex items-center justify-center gap-2 w-full py-4 bg-white border border-slate-200 rounded-xl font-bold text-slate-900 hover:bg-slate-50 transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Get Driving Directions
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-5 mb-16 lg:mb-0">
              <h2 class="text-3xl sm:text-5xl font-bold text-slate-900 mb-8">Initiate Your Case</h2>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Contact the legends of legal advocacy today. Use the form to provide a brief overview of your legal needs, and our office will coordinate a consultation with our core team.
              </p>
              
              <div class="space-y-6">
                <div v-if="phone" class="flex items-center gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-xs flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone-call" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Immediate Response</p>
                    <p class="text-lg font-bold text-slate-900">{{ phone }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-xs flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email Enquiries</p>
                    <p class="text-lg font-bold text-slate-900">{{ clean(b?.emails?.[0]) || 'contact@legallegends.example' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-12 rounded-3xl shadow-xl border border-slate-100">
              <form v-if="formStatus !== 'success'" @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Legal Name *</label>
                    <input id="name" v-model="form.name" required type="text" autocomplete="name" maxlength="100"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-100 focus:border-(--brand) outline-hidden transition-all">
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" autocomplete="email" maxlength="254"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-100 focus:border-(--brand) outline-hidden transition-all">
                  </div>
                </div>
                <div>
                  <label for="tel" class="block text-sm font-bold text-slate-700 mb-2">Phone Number (Optional)</label>
                  <input id="tel" v-model="form.phone" type="tel" autocomplete="tel" maxlength="30"
                         class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-100 focus:border-(--brand) outline-hidden transition-all">
                </div>
                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Brief Case Overview *</label>
                  <textarea id="message" v-model="form.message" required rows="5" maxlength="2000"
                            class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-100 focus:border-(--brand) outline-hidden transition-all"></textarea>
                </div>
                
                <p class="text-xs text-slate-500 italic">
                  Note: This form prepares an email in your default application. You must click 'Send' in your app to finalize the enquiry.
                </p>

                <button type="submit" :disabled="formStatus === 'sending'" 
                        class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg disabled:opacity-50 flex items-center justify-center gap-3">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Schedule Case Review' }}
                </button>
              </form>

              <div v-else class="text-center py-12 px-6">
                <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-8">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Submission Prepared</h3>
                <p class="text-slate-600 mb-8 max-w-md mx-auto">
                  Your email application should have opened with your enquiry ready. If not, please reach us directly at {{ clean(b?.emails?.[0]) || 'contact@legallegends.example' }}.
                </p>
                <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">
                  Return to form
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 pb-16 border-b border-white/5">
          <div class="col-span-2">
            <span class="text-2xl font-bold text-white uppercase tracking-tighter block mb-6">
              {{ businessName }}
            </span>
            <p class="max-w-md text-slate-400 leading-relaxed mb-8">
              Exceptional legal advocacy and core-team dedication on Mall Road, {{ city }}. We are your legends of justice, protecting your rights through proven legal competence.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="hover:text-white transition-colors">Our Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Counsel</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Find Us</h4>
            <p class="text-sm leading-relaxed">
              {{ address }}<br/>
              {{ city }}, {{ b?.complete_address?.postal_code }}<br/>
              Pakistan
            </p>
          </div>
        </div>
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Privileged & Confidential</span>
            <a :href="clean(b?.link)" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 flex gap-3 shadow-[0_-10px_30px_-15px_rgba(0,0,0,0.1)] pb-[calc(12px+env(safe-area-inset-bottom))]">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 flex items-center justify-center gap-2 py-3.5 bg-(--brand) text-white rounded-xl font-bold text-sm">
        <UIcon name="i-lucide-phone" class="size-4" />
        Call Now
      </a>
      <a v-if="address" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" class="flex-1 flex items-center justify-center gap-2 py-3.5 bg-slate-900 text-white rounded-xl font-bold text-sm">
        <UIcon name="i-lucide-navigation" class="size-4" />
        Directions
      </a>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>
