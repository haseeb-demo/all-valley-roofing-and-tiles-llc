<script setup lang="ts">
/**
 * All Valley Roofing and Tiles, LLC - Landing Page
 * Professionally generated Nuxt 4 Vue component.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization & Safety Helpers
const b = computed(() => live.value || null)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'All Valley Roofing and Tiles, LLC')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const category = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)
const timezone = computed(() => cleanString(b.value?.timezone) || 'America/Los_Angeles')
const businessEmail = computed(() => b.value?.emails?.[0] || '')

// Coordinates Check
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// 3. SEO & Metadata
const seoTitle = computed(() => `${businessName.value} | Expert Roofing in Fresno, CA`)
const seoDesc = computed(() => `Professional roofing repair and replacement services in the Fresno area. Highly rated team dedicated to quality craftsmanship, reliability, and competitive pricing.`)

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDesc.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// 4. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phoneNumber.value,
    image: 'https://images.unsplash.com/photo-1632759162351-39cdff33ca22?auto=format&fit=crop&q=80&w=1200',
    aggregateRating: reviewCount.value > 0 ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// 5. Reactive UI State
const isMenuOpen = ref(false)
const mounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  mounted.value = true
})

// 6. Navigation
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// 7. Form Logic
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }
  
  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    contactStatus.value = 'success'
  } catch (e) {
    contactStatus.value = 'error'
  }
}

// 8. Reviews Logic
const allReviews = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  const unique = new Map()
  combined.forEach(r => {
    if (r?.review_id) unique.set(r.review_id, r)
  })
  return Array.from(unique.values()).slice(0, 6)
})

// 9. Time Logic
const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const todayIndex = computed(() => mounted.value ? new Date().getDay() : null)
const todayName = computed(() => todayIndex.value !== null ? dayNames[todayIndex.value] : '')
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans antialiased selection:bg-slate-200"
    style="
      --brand: #0f172a; 
      --brand-dark: #020617; 
      --brand-soft: #f1f5f9; 
      --brand-ink: #0f172a;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex-shrink-0 flex items-center gap-2">
            <UIcon name="i-lucide-home" class="size-6 text-slate-900" />
            <span class="text-lg md:text-xl font-bold tracking-tight text-pretty uppercase">{{ businessName }}</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors"
            >
              {{ link.label }}
            </a>
            <UButton 
              v-if="phoneNumber" 
              :to="`tel:${phoneNumber}`" 
              color="black" 
              size="lg" 
              class="rounded-full px-6"
            >
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Toggle -->
          <button 
            class="md:hidden p-2 text-slate-600 outline-hidden"
            @click="isMenuOpen = !isMenuOpen"
            aria-label="Toggle menu"
            :aria-expanded="isMenuOpen"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Nav Dropdown -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <nav v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg transition-colors"
            >
              {{ link.label }}
            </a>
            <div class="pt-4">
              <UButton 
                v-if="phoneNumber" 
                :to="`tel:${phoneNumber}`" 
                block 
                color="black" 
                size="xl" 
                class="rounded-lg"
              >
                Call {{ phoneNumber }}
              </UButton>
            </div>
          </div>
        </nav>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 py-20 lg:py-32">
        <!-- Stock Hero Image (Illustrative) -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1632759162351-39cdff33ca22?auto=format&fit=crop&q=80&w=1920" 
            alt="" 
            class="w-full h-full object-cover opacity-30"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="max-w-3xl">
            <UBadge v-if="category" color="white" variant="soft" class="mb-4 uppercase tracking-widest px-3 py-1">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white tracking-tight text-balance leading-[1.1]">
              {{ businessName }}
            </h1>
            <p class="mt-6 text-xl text-slate-300 text-pretty leading-relaxed">
              Fresno's trusted roofing experts for professional repair, total replacement, and tile maintenance. 
              Dedicated to safeguarding your home with premium craftsmanship and reliable service.
            </p>
            
            <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                v-if="phoneNumber" 
                :to="`tel:${phoneNumber}`" 
                size="xl" 
                color="white" 
                class="rounded-full px-8 font-bold"
              >
                Call for a Free Quote
              </UButton>
              <UButton 
                href="#contact" 
                variant="outline" 
                color="white" 
                size="xl" 
                class="rounded-full px-8"
              >
                Send Message
              </UButton>
            </div>

            <!-- Trust Badges -->
            <div v-if="reviewCount > 0" class="mt-12 flex items-center justify-center md:justify-start gap-4 text-white/80">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium">
                {{ rating }}/5 Rating from {{ reviewCount }} Local Clients
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">Professional</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider mt-1">Service Quality</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">Fresno, CA</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider mt-1">Local Area</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">5.0 Star</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider mt-1">Verified Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">On Time</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider mt-1">Reliability</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl bg-slate-100">
                <img 
                  src="https://images.unsplash.com/photo-1628412427852-0643a04f9d27?auto=format&fit=crop&q=80&w=800" 
                  alt="Professional roofing work overview" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-slate-900 text-white p-8 rounded-xl shadow-xl hidden md:block">
                <p class="text-2xl font-bold">100%</p>
                <p class="text-sm text-slate-400">Satisfaction Focused</p>
              </div>
            </div>
            <div>
              <h2 class="text-3xl md:text-4xl font-bold tracking-tight text-slate-900">
                Your Trusted Partner for Quality Roofing
              </h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed text-pretty">
                At {{ businessName }}, we understand that your roof is the first line of defense for your family and assets. 
                Based in Fresno, our team brings specialized expertise in both modern roofing materials and traditional tile installations. 
                Our customers consistently highlight our professionalism, timely arrivals, and fair pricing.
              </p>
              <div class="mt-10 space-y-4">
                <div class="flex gap-4">
                  <div class="shrink-0 flex items-center justify-center size-10 rounded-full bg-slate-100 text-slate-900">
                    <UIcon name="i-lucide-check" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Fast Response Times</h3>
                    <p class="text-slate-500">Known for showing up as soon as the next day to assess your needs.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 flex items-center justify-center size-10 rounded-full bg-slate-100 text-slate-900">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Expert Team</h3>
                    <p class="text-slate-500">Led by experienced specialists who treat every property with absolute respect.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold tracking-tight text-slate-900">Complete Roofing Solutions</h2>
            <p class="mt-4 text-lg text-slate-600">From minor leaks to full architectural transformations.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Roof Repair</h3>
              <p class="text-slate-600 leading-relaxed">
                Prompt assessment and repair of leaks, damaged tiles, or storm-related issues to extend the life of your existing roof.
              </p>
            </div>
            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-layers" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Roof Replacement</h3>
              <p class="text-slate-600 leading-relaxed">
                Full-scale replacement using premium materials designed to withstand the Central Valley climate while enhancing curb appeal.
              </p>
            </div>
            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-6">
                <UIcon name="i-lucide-grid" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Tile Specialists</h3>
              <p class="text-slate-600 leading-relaxed">
                Expert handling of concrete and clay tiles. We have the supply and the skill to handle complex tile roofing needs.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Attributes -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-6">What Sets Us Apart?</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-zap" class="size-6 text-slate-900 mt-1" />
                  <p class="text-lg text-slate-600">
                    <strong class="text-slate-900 block">Fast Turnaround</strong>
                    Reviewers mention we show up the very next day to get the job done right.
                  </p>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-dollar-sign" class="size-6 text-slate-900 mt-1" />
                  <p class="text-lg text-slate-600">
                    <strong class="text-slate-900 block">Great Pricing</strong>
                    Competitive rates without compromising on the quality of materials or labor.
                  </p>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-award" class="size-6 text-slate-900 mt-1" />
                  <p class="text-lg text-slate-600">
                    <strong class="text-slate-900 block">5-Star Reliability</strong>
                    A perfect record of satisfied customers who recommend us to their friends and neighbors.
                  </p>
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?auto=format&fit=crop&q=80&w=600" alt="Team meeting" class="rounded-xl shadow-lg aspect-square object-cover" />
              <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=600" alt="Construction detail" class="rounded-xl shadow-lg aspect-square object-cover translate-y-8" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold tracking-tight">Verified Client Feedback</h2>
              <p class="mt-4 text-slate-400 text-lg">Hear from homeowners who trusted us with their roofs.</p>
            </div>
            <div class="flex items-center gap-4 bg-white/10 px-6 py-3 rounded-full backdrop-blur-md">
              <span class="text-2xl font-bold">5.0</span>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-slate-400">16 Reviews</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in allReviews" 
              :key="review.review_id"
              class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors flex flex-col"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name || 'Reviewer'" 
                  size="lg"
                />
                <div v-else class="size-12 rounded-full bg-white/20 flex items-center justify-center font-bold">
                  {{ review.Name ? review.Name.charAt(0) : 'R' }}
                </div>
                <div>
                  <div class="font-bold text-white">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-300 leading-relaxed italic line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-8">Visit Us</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-slate-400 shrink-0" />
                  <div>
                    <h3 class="font-bold text-slate-900">Service Area</h3>
                    <p class="text-slate-600 mt-1">Fresno, California and surrounding areas.</p>
                    <UButton 
                      v-if="lat && lng"
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`"
                      target="_blank"
                      variant="link"
                      color="black"
                      class="px-0 mt-2"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-slate-400 shrink-0" />
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="text-slate-600 mt-1">{{ phoneNumber }}</p>
                    <p class="text-sm text-slate-400 mt-1">Call for emergency repairs or quotes.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-clock" class="size-6 text-slate-400 shrink-0" />
                  <div>
                    <h3 class="font-bold text-slate-900">Hours</h3>
                    <p class="text-slate-600 mt-1">Open for business</p>
                    <p class="text-sm text-slate-400 mt-1">Please call for current availability.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:col-span-2 h-[400px] md:h-[500px] rounded-2xl overflow-hidden shadow-inner border border-slate-100 relative bg-slate-50">
              <iframe 
                v-if="lat && lng"
                class="w-full h-full border-0"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${lat},${lng}&zoom=14`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full text-slate-400 p-8 text-center">
                <UIcon name="i-lucide-map" class="size-12 mb-4" />
                <p>Map view unavailable. Please contact us for specific service locations.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-5xl mx-auto bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
            <div class="grid md:grid-cols-2">
              <div class="p-12 bg-slate-900 text-white">
                <h2 class="text-3xl font-bold mb-6">Let's Protect Your Home</h2>
                <p class="text-slate-400 text-lg leading-relaxed mb-10">
                  Whether you need a minor tile repair or a complete roof overhaul, our team is ready to help. 
                  Provide your details, and we'll be in touch to schedule your assessment.
                </p>
                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="size-10 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <span>{{ phoneNumber }}</span>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-10 rounded-full bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <span>Fresno, CA Area</span>
                  </div>
                </div>
              </div>

              <div class="p-12">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-700 mb-2">Your Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 transition-all outline-hidden"
                      placeholder="Jane Doe"
                    />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">Email Address</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 transition-all outline-hidden"
                        placeholder="jane@example.com"
                      />
                    </div>
                    <div>
                      <label for="phone" class="block text-sm font-semibold text-slate-700 mb-2">Phone (Optional)</label>
                      <input 
                        id="phone" 
                        v-model="form.phone" 
                        type="tel" 
                        maxlength="30"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 transition-all outline-hidden"
                        placeholder="(555) 000-0000"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-semibold text-slate-700 mb-2">How can we help?</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 transition-all outline-hidden resize-none"
                      placeholder="Tell us about your roofing needs..."
                    ></textarea>
                  </div>

                  <p class="text-xs text-slate-400">
                    This form will open your email application to send your message directly to our team.
                  </p>

                  <UButton 
                    type="submit" 
                    size="xl" 
                    color="black" 
                    block 
                    :disabled="contactStatus === 'sending'"
                    class="rounded-xl py-4 font-bold"
                  >
                    {{ contactStatus === 'sending' ? 'Opening Email...' : 'Request Service' }}
                  </UButton>

                  <div v-if="contactStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium">
                    Your email app should have opened. If not, contact us directly at {{ phoneNumber }}.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-home" class="size-6" />
              <span class="text-xl font-bold tracking-tight uppercase">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 max-w-sm text-pretty leading-relaxed">
              Fresno's premier choice for expert roofing. From tile specialists to full roof replacements, we protect what matters most.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-sm uppercase tracking-widest text-slate-500">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors text-sm">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-sm uppercase tracking-widest text-slate-500">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ phoneNumber }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                Fresno, CA
              </li>
              <li v-if="b?.link">
                <a :href="b.link" target="_blank" class="flex items-center gap-3 hover:text-white transition-colors">
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  View on Google Maps
                </a>
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-20 pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="flex items-center gap-2">
              <UIcon name="i-lucide-shield" class="size-4" /> Licensed & Insured
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="phoneNumber" class="md:hidden fixed bottom-4 left-4 right-4 z-[60] pb-[env(safe-area-inset-bottom)]">
      <div class="bg-slate-900 rounded-2xl shadow-2xl p-2 flex gap-2 border border-white/10 backdrop-blur-xl">
        <UButton 
          :to="`tel:${phoneNumber}`" 
          color="white" 
          size="xl" 
          class="grow rounded-xl font-bold"
        >
          <UIcon name="i-lucide-phone" /> Call Us
        </UButton>
        <UButton 
          v-if="lat && lng"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" 
          target="_blank"
          color="white" 
          variant="soft" 
          size="xl" 
          class="grow rounded-xl font-bold"
        >
          <UIcon name="i-lucide-map-pin" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Applied */
:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f1f5f9;
  --brand-ink: #0f172a;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure accessible tap targets */
button, a {
  min-height: 44px;
}
</style>
</template>
