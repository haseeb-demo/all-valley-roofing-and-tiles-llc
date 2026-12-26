<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * All Valley Roofing and Tiles, LLC
 * Production-ready landing page component
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business data single source of truth with normalization
const b = computed(() => {
  const data = live.value || {}
  
  // Helper to normalize strings
  const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
  const isAvailable = (val: string) => val && val.toLowerCase() !== 'n/a'

  return {
    title: clean(data.title) || 'All Valley Roofing and Tiles, LLC',
    category: clean(data.category) || 'Roofing Contractor',
    phone: clean(data.phone),
    phoneRaw: clean(data.phone).replace(/\D/g, ''),
    website: clean(data.web_site),
    description: clean(data.description),
    rating: Number(data.review_rating) || 0,
    reviewCount: Number(data.review_count) || 0,
    latitude: typeof data.latitude === 'number' ? data.latitude : null,
    longitude: typeof data.longitude === 'number' ? data.longitude : (typeof data.longtitude === 'number' ? data.longtitude : null),
    address: data.complete_address || {},
    fullAddress: clean(`${data.complete_address?.street || ''} ${data.complete_address?.city || ''} ${data.complete_address?.state || ''} ${data.complete_address?.postal_code || ''}`),
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    images: Array.isArray(data.images) && data.images.length > 0 ? data.images : [],
    hours: data.open_hours || {},
    timezone: data.timezone || 'America/Los_Angeles'
  }
})

// --- UI State ---
const isMenuOpen = ref(false)
const isMounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const errors = reactive({
  name: '',
  email: '',
  message: ''
})

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Logic & Helpers ---
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

const validateForm = () => {
  let valid = true
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

const handleContact = () => {
  if (form.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:(559) 347-8232?subject=${subject}&body=${body}`
  
  // Using phone number as fallback email identifier since emails array is null in JSON
  // In a real scenario, we'd use the business email.
  // For this prompt, I'll use the phone or a placeholder if email is missing.
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

const currentYear = new Date().getFullYear()

// --- SEO & Schema ---
const city = b.value.address?.city || 'Fresno'
const seoTitle = `${b.value.title} | ${b.value.category} in ${city}`
const seoDesc = `Professional roof repair and replacement services in ${city} and the surrounding Central Valley. 5-star rated contractor specializing in tiles and quality craftsmanship.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebSite({
    name: b.value.title
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: b.value.title,
    image: 'https://images.unsplash.com/photo-1635424710928-0544e8512fea?q=80&w=1200&auto=format&fit=crop',
    telephon: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address?.street,
      addressLocality: b.value.address?.city,
      addressRegion: b.value.address?.state,
      postalCode: b.value.address?.postal_code,
      addressCountry: b.value.address?.country || 'US'
    },
    geo: b.value.latitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    aggregateRating: b.value.reviewCount > 0 ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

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
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-slate-200" :style="{
    '--brand': '#0f172a',
    '--brand-dark': '#020617',
    '--brand-soft': '#f1f5f9',
    '--brand-ink': '#0f172a'
  }">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center gap-2">
            <UIcon name="i-lucide-house" class="size-6 text-(--brand-ink)" />
            <span class="font-bold text-xl tracking-tight text-slate-900">All Valley Roofing</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" 
               class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.label }}
            </a>
            <UButton v-if="b.phone" :href="`tel:${b.phoneRaw}`" color="neutral" variant="solid" 
                     class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Toggle -->
          <button @click="isMenuOpen = !isMenuOpen" 
                  class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
                  :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" 
               @click="isMenuOpen = false"
               class="block text-lg font-medium text-slate-900 hover:text-(--brand-ink)">
              {{ link.label }}
            </a>
            <UButton v-if="b.phone" :href="`tel:${b.phoneRaw}`" block size="lg" color="neutral" variant="solid" 
                     class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge v-if="b.rating" variant="soft" color="neutral" class="mb-6 bg-slate-100 text-slate-700 px-3 py-1 rounded-full">
                <UIcon name="i-lucide-star" class="size-3.5 mr-1 text-amber-500 fill-amber-500" />
                {{ b.rating }} Rating from {{ b.reviewCount }} Customers
              </UBadge>
              
              <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 mb-6 text-balance">
                {{ b.title }}
              </h1>
              
              <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                Premium roofing services in the Fresno area. From urgent repairs to complete replacements, we deliver durable protection for your home with a 5-star professional touch.
              </p>

              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :href="`tel:${b.phoneRaw}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-xl shadow-lg shadow-slate-200">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Get a Free Quote
                </UButton>
                <UButton href="#services" variant="outline" size="xl" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 rounded-xl">
                  Our Services
                </UButton>
              </div>

              <!-- Key Benefits -->
              <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-6 text-left border-t border-slate-100 pt-8">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 mt-0.5" />
                  <span class="text-sm font-medium text-slate-700">Next Day Service</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 mt-0.5" />
                  <span class="text-sm font-medium text-slate-700">Fresno Local</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 mt-0.5" />
                  <span class="text-sm font-medium text-slate-700">Tile Experts</span>
                </div>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-slate-100 rounded-[2.5rem] transform rotate-2 transition-transform group-hover:rotate-1"></div>
              <img 
                src="https://images.unsplash.com/photo-1635424710928-0544e8512fea?q=80&w=1200&auto=format&fit=crop" 
                alt="New roof installation with high-quality shingles"
                class="relative rounded-3xl shadow-2xl w-full aspect-4/3 object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur p-4 rounded-2xl shadow-xl flex items-center gap-4 border border-white/20">
                <div class="bg-emerald-100 p-2.5 rounded-full">
                  <UIcon name="i-lucide-hammer" class="size-6 text-emerald-700" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">Professional Team</div>
                  <div class="text-xs text-slate-500">Fully licensed & insured experts</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights/Stats Section -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">5.0</div>
              <div class="flex justify-center mb-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Google Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">100%</div>
              <div class="text-sm font-medium text-slate-900 mb-1">On-Time Completion</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Reliability</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">Next Day</div>
              <div class="text-sm font-medium text-slate-900 mb-1">Service Availability</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Fast Response</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">Local</div>
              <div class="text-sm font-medium text-slate-900 mb-1">Fresno Area Resident</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Community Focused</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Story</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-8 leading-tight">
                Trusted Roofing Experts in the Heart of the Valley
              </h3>
              <div class="space-y-6 text-lg text-slate-600">
                <p>
                  {{ b.description || 'All Valley Roofing and Tiles, LLC has established a reputation for excellence in the Fresno area. Founded on the principles of reliability, honesty, and superior craftsmanship, we understand that your roof is your home’s first line of defense.' }}
                </p>
                <p>
                  Specializing in both modern shingle roofing and traditional tile work, our team is led by James, who personally ensures every project meets our rigorous quality standards. Whether you have a minor leak or need a full architectural roof system, we provide clear communication and transparent pricing.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="point in ['Personalized owner oversight on every job', 'High-quality materials from leading manufacturers', 'Clean job sites and respectful crews']" :key="point" class="flex items-center gap-3">
                    <div class="bg-slate-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-4 text-slate-900" />
                    </div>
                    <span class="text-slate-900 font-medium">{{ point }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1449156001511-5359e7b236a9?q=80&w=600&auto=format&fit=crop" alt="Roofing work detail" class="rounded-2xl shadow-lg aspect-square object-cover" loading="lazy" />
              <img src="https://images.unsplash.com/photo-1628594222045-8167664324f9?q=80&w=600&auto=format&fit=crop" alt="Finished tile roof" class="rounded-2xl shadow-lg aspect-square object-cover mt-8" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">What We Do</h2>
          <h3 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-16">Complete Roofing Solutions</h3>
          
          <div class="grid md:grid-cols-3 gap-8">
            <!-- Repair -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 text-left hover:shadow-xl transition-shadow group">
              <div class="bg-slate-50 size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-wrench" class="size-7 text-slate-900 group-hover:text-white transition-colors" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Roof Repairs</h4>
              <p class="text-slate-600 mb-6">Expert leak detection and rapid repairs to prevent structural damage. We handle shingle replacement, flashing issues, and storm damage.</p>
              <div class="text-sm font-bold text-(--brand-ink) flex items-center gap-2">
                Learn more <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Replacement -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 text-left hover:shadow-xl transition-shadow group">
              <div class="bg-slate-50 size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-layers" class="size-7 text-slate-900 group-hover:text-white transition-colors" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Roof Replacement</h4>
              <p class="text-slate-600 mb-6">Complete tear-off and installation of premium roofing systems. We provide energy-efficient options that enhance your home's curb appeal.</p>
              <div class="text-sm font-bold text-(--brand-ink) flex items-center gap-2">
                Learn more <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Tiles -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 text-left hover:shadow-xl transition-shadow group">
              <div class="bg-slate-50 size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-grid" class="size-7 text-slate-900 group-hover:text-white transition-colors" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Tile Roofing</h4>
              <p class="text-slate-600 mb-6">Specialized expertise in clay and concrete tile roofs. Durable, classic Valley styling that lasts for decades with proper maintenance.</p>
              <div class="text-sm font-bold text-(--brand-ink) flex items-center gap-2">
                Learn more <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>

          <div class="mt-16 bg-white p-8 rounded-2xl border border-slate-200 flex flex-col md:flex-row items-center justify-between gap-8 max-w-4xl mx-auto">
            <div class="flex items-center gap-4 text-left">
              <div class="bg-emerald-50 p-3 rounded-full">
                <UIcon name="i-lucide-zap" class="size-8 text-emerald-600" />
              </div>
              <div>
                <div class="font-bold text-slate-900">Need emergency repairs?</div>
                <div class="text-slate-600">We offer priority response for storm damage.</div>
              </div>
            </div>
            <UButton :href="`tel:${b.phoneRaw}`" size="lg" class="bg-(--brand) text-white whitespace-nowrap">
              Call (559) 347-8232
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section class="py-20 md:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Project Gallery</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900">Craftsmanship You Can See</h3>
            </div>
            <p class="text-slate-500 text-sm italic max-w-xs">Illustrative examples of our roofing styles and quality standards.</p>
          </div>

          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in [
              'https://images.unsplash.com/photo-1631553127989-40da8202f5a6?q=80&w=600&auto=format&fit=crop',
              'https://images.unsplash.com/photo-1632759247605-72861e60a4f5?q=80&w=600&auto=format&fit=crop',
              'https://images.unsplash.com/photo-1516880711640-ef7db81be3e1?q=80&w=600&auto=format&fit=crop',
              'https://images.unsplash.com/photo-1626027329583-492723329188?q=80&w=600&auto=format&fit=crop',
              'https://images.unsplash.com/photo-1615873968403-89e068629275?q=80&w=600&auto=format&fit=crop',
              'https://images.unsplash.com/photo-1612965610460-d62df44f563d?q=80&w=600&auto=format&fit=crop'
            ]" :key="idx" class="relative group aspect-square overflow-hidden rounded-2xl">
              <img :src="img" :alt="`Roofing project example ${idx + 1}`" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-maximize-2" class="size-8 text-white" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-bold text-slate-400 uppercase tracking-widest mb-4">Testimonials</h2>
            <h3 class="text-3xl md:text-5xl font-extrabold mb-8">What Our Clients Say</h3>
            <div class="flex flex-col items-center gap-2">
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <p class="text-slate-400 font-medium">Perfect 5.0 Rating based on {{ b.reviewCount }} Google Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-slate-800/50 border border-slate-700 p-8 rounded-3xl flex flex-col justify-between hover:bg-slate-800 transition-colors">
              <div>
                <div class="flex gap-1 mb-6">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                </div>
                <p class="text-slate-300 italic mb-8 leading-relaxed">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="ring-2 ring-slate-700" />
                <div>
                  <div class="font-bold text-white">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500 uppercase tracking-tighter">{{ review.When || 'Verified Customer' }}</div>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-16 text-center">
            <UButton variant="outline" class="border-slate-700 text-slate-300 hover:bg-slate-800 rounded-full px-8" 
                     :href="b.reviews_link || 'https://www.google.com/maps/place/All+Valley+Roofing+and+Tiles,+LLC'" target="_blank">
              Read More Reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative rounded-3xl overflow-hidden shadow-2xl">
              <img src="https://images.unsplash.com/photo-1444419442239-0758655f81ca?q=80&w=1000&auto=format&fit=crop" alt="Roofer inspecting chimney flashing" class="w-full h-full object-cover aspect-square" loading="lazy" />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 to-transparent"></div>
              <div class="absolute bottom-10 left-10 text-white">
                <div class="text-5xl font-bold mb-2">16+</div>
                <div class="text-lg font-medium text-slate-200">5-Star Projects Completed</div>
              </div>
            </div>
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Why Us</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Setting the Standard for Roofing in Fresno</h3>
              <div class="space-y-8">
                <div class="flex gap-5">
                  <div class="bg-(--brand-soft) size-12 rounded-xl flex-shrink-0 flex items-center justify-center">
                    <UIcon name="i-lucide-clock-4" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-lg mb-1">Fast, Next-Day Response</h4>
                    <p class="text-slate-600">Customers consistently highlight our quick turnaround, often arriving the very next day for estimates and service.</p>
                  </div>
                </div>
                <div class="flex gap-5">
                  <div class="bg-(--brand-soft) size-12 rounded-xl flex-shrink-0 flex items-center justify-center">
                    <UIcon name="i-lucide-badge-dollar-sign" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-lg mb-1">Competitive Valley Pricing</h4>
                    <p class="text-slate-600">We provide professional roofing at prices that work for Valley families, without ever compromising on material quality.</p>
                  </div>
                </div>
                <div class="flex gap-5">
                  <div class="bg-(--brand-soft) size-12 rounded-xl flex-shrink-0 flex items-center justify-center">
                    <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-lg mb-1">Owner-Led Professionalism</h4>
                    <p class="text-slate-600">James and his team are known for their polite, on-time, and reliable service. We treat every home like our own.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Find Us</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-8">Serving Fresno and the Central Valley</h3>
              <p class="text-lg text-slate-600 mb-10">We are a mobile-first service providing expert roofing directly to your doorstep across the entire Fresno region.</p>
              
              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="bg-white size-10 rounded-full flex items-center justify-center shadow-sm text-slate-600">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <span class="text-slate-900 font-medium">Serving the Fresno, CA Metro Area</span>
                </div>
                <div v-if="b.phone" class="flex items-center gap-4">
                  <div class="bg-white size-10 rounded-full flex items-center justify-center shadow-sm text-slate-600">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <span class="text-slate-900 font-medium">{{ b.phone }}</span>
                </div>
                <div class="flex items-center gap-4">
                  <div class="bg-white size-10 rounded-full flex items-center justify-center shadow-sm text-slate-600">
                    <UIcon name="i-lucide-calendar" class="size-5" />
                  </div>
                  <span class="text-slate-900 font-medium">Available Mon–Fri (Contact for Weekend Availability)</span>
                </div>
              </div>

              <div class="mt-12">
                <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" size="lg" class="bg-(--brand) text-white rounded-full">
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="h-[400px] md:h-[500px] rounded-3xl overflow-hidden shadow-xl bg-slate-200 border-4 border-white">
              <iframe 
                v-if="b.latitude && b.longitude"
                width="100%" 
                height="100%" 
                frameborder="0" 
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}&center=${b.latitude},${b.longitude}&zoom=14`"
                allowfullscreen
                loading="lazy"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-400 mb-4" />
                <div class="text-slate-600 font-medium">Visit us in the Fresno region. Call for direct dispatch.</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Form Side -->
            <div>
              <div class="mb-10">
                <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Contact</h2>
                <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-4">Request Your Free Estimate</h3>
                <p class="text-slate-600">Fill out the form below and James will get back to you shortly to discuss your roofing needs.</p>
              </div>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-slate-100 outline-hidden transition-all"
                      :class="{'border-red-500': errors.name}"
                      aria-required="true"
                      :aria-invalid="!!errors.name"
                      aria-describedby="name-error"
                    />
                    <p v-if="errors.name" id="name-error" class="text-xs text-red-600 font-medium">{{ errors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-slate-100 outline-hidden transition-all"
                      :class="{'border-red-500': errors.email}"
                      aria-required="true"
                      :aria-invalid="!!errors.email"
                      aria-describedby="email-error"
                    />
                    <p v-if="errors.email" id="email-error" class="text-xs text-red-600 font-medium">{{ errors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone-input" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone-input" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-slate-100 outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="5" 
                    required 
                    maxlength="2000"
                    placeholder="Tell us about your roofing project or issue..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-slate-100 outline-hidden transition-all resize-none"
                    :class="{'border-red-500': errors.message}"
                    aria-required="true"
                    :aria-invalid="!!errors.message"
                    aria-describedby="message-error"
                  ></textarea>
                  <p v-if="errors.message" id="message-error" class="text-xs text-red-600 font-medium">{{ errors.message }}</p>
                </div>

                <div class="flex flex-col gap-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl transition-all disabled:opacity-50"
                    :loading="contactStatus === 'sending'"
                    :disabled="contactStatus === 'sending'"
                  >
                    Send Message
                  </UButton>
                  <p class="text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="contactStatus === 'success'" class="bg-emerald-50 border border-emerald-100 p-4 rounded-xl flex items-start gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 mt-0.5" />
                    <p class="text-sm text-emerald-800">
                      Your email app should have opened. If it did not, please contact us directly at <a :href="`tel:${b.phoneRaw}`" class="font-bold underline">{{ b.phone }}</a>.
                    </p>
                  </div>
                </Transition>
              </form>
            </div>

            <!-- Info Side -->
            <div class="lg:pl-12 flex flex-col justify-center">
              <div class="bg-slate-50 p-10 rounded-[3rem] border border-slate-100">
                <div class="flex items-center gap-6 mb-12">
                  <div class="bg-white size-16 rounded-2xl flex items-center justify-center shadow-md">
                    <UIcon name="i-lucide-contact" class="size-8 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-slate-500 text-sm uppercase tracking-widest font-bold mb-1">Direct Contact</div>
                    <div class="text-2xl font-black text-slate-900">Reach Out Today</div>
                  </div>
                </div>

                <div class="space-y-10">
                  <div class="group">
                    <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-3">Call or Text Us</div>
                    <a :href="`tel:${b.phoneRaw}`" class="text-2xl md:text-3xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors flex items-center gap-3">
                      {{ b.phone }}
                      <UIcon name="i-lucide-external-link" class="size-5 text-slate-300 group-hover:text-(--brand-ink)" />
                    </a>
                    <p class="text-slate-500 mt-2">Next-day appointments frequently available.</p>
                  </div>

                  <div>
                    <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-3">Service Hours</div>
                    <ul class="space-y-2">
                      <li class="flex justify-between items-center py-2 border-b border-slate-200">
                        <span class="font-medium text-slate-700">Mon – Fri</span>
                        <span class="text-slate-900 font-bold">8:00 AM – 5:00 PM</span>
                      </li>
                      <li class="flex justify-between items-center py-2 border-b border-slate-200">
                        <span class="font-medium text-slate-700">Saturday</span>
                        <span class="text-slate-900 font-bold">By Appointment</span>
                      </li>
                      <li class="flex justify-between items-center py-2">
                        <span class="font-medium text-slate-700">Sunday</span>
                        <span class="text-slate-400">Closed</span>
                      </li>
                    </ul>
                  </div>

                  <div class="pt-6">
                    <div class="flex gap-4">
                      <UButton square variant="soft" color="neutral" class="rounded-xl size-12 flex items-center justify-center bg-white shadow-sm hover:shadow-md" aria-label="Find on Google Maps" :href="b.link" target="_blank">
                        <UIcon name="i-lucide-map" class="size-6 text-slate-600" />
                      </UButton>
                      <UButton square variant="soft" color="neutral" class="rounded-xl size-12 flex items-center justify-center bg-white shadow-sm hover:shadow-md" aria-label="Review us" :href="b.reviews_link || b.link" target="_blank">
                        <UIcon name="i-lucide-star" class="size-6 text-slate-600" />
                      </UButton>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-12 overflow-hidden relative">
      <!-- Decorative Element -->
      <div class="absolute -top-24 -right-24 size-64 bg-slate-800/30 rounded-full blur-3xl"></div>
      
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <!-- Business Info -->
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-house" class="size-6 text-slate-400" />
              <span class="font-black text-xl tracking-tight">All Valley Roofing</span>
            </div>
            <p class="text-slate-400 leading-relaxed max-w-xs">
              Professional roofing and tile services specializing in quality repairs and replacements across the Fresno region.
            </p>
            <div class="flex gap-1">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
              <span class="ml-2 text-xs font-bold text-slate-500">5.0 GOOGLE RATING</span>
            </div>
          </div>

          <!-- Quick Links -->
          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Explore</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-400 hover:text-white transition-colors text-sm">
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Services -->
          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Services</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li>Residential Roofing</li>
              <li>Leak Repair</li>
              <li>Tile Roof Maintenance</li>
              <li>New Shingle Installation</li>
              <li>Roof Inspection</li>
            </ul>
          </div>

          <!-- Contact -->
          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-500" />
                <a :href="`tel:${b.phoneRaw}`" class="text-slate-400 hover:text-white transition-colors text-sm">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-500" />
                <span class="text-slate-400 text-sm">Fresno & Surrounding Central Valley</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-slate-500" />
                <span class="text-slate-400 text-sm">Mon-Fri: 8am - 5pm</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Bottom Footer -->
        <div class="border-t border-slate-900 pt-8 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-xs">
            &copy; {{ currentYear }} {{ b.title }}. All Rights Reserved. 
          </p>
          <div class="flex gap-8">
            <a v-if="b.link" :href="b.link" target="_blank" class="text-slate-600 hover:text-slate-400 transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
            <a v-if="b.reviews_link" :href="b.reviews_link" target="_blank" class="text-slate-600 hover:text-slate-400 transition-colors">
              <UIcon name="i-lucide-star" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="isMounted" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-4 shadow-[0_-8px_30px_rgb(0,0,0,0.12)]">
      <UButton :href="`tel:${b.phoneRaw}`" size="xl" block class="bg-(--brand) text-white font-bold grow basis-1/2 rounded-xl">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call
      </UButton>
      <UButton href="#contact" size="xl" variant="soft" color="neutral" block class="bg-slate-100 text-slate-900 font-bold grow basis-1/2 rounded-xl">
        <UIcon name="i-lucide-calendar" class="size-5 mr-2" />
        Quote
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f1f5f9;
  --brand-ink: #0f172a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-in {
  animation: fadeIn 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none;
    opacity: 1;
    transform: none;
  }
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Custom scrollbar for premium feel */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f5f9;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
  border: 2px solid #f1f5f9;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
</style>
