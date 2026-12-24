
<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// --- Technical & Data Handling ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = rawData.value || {}
  return {
    title: cleanString(data.title) || "Dr. Nada's Clinic",
    category: cleanString(data.category) || 'Medical Clinic',
    categories: safeArray<string>(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city),
    street: cleanString(data.complete_address?.street),
    postal_code: cleanString(data.complete_address?.postal_code),
    country: cleanString(data.complete_address?.country) || 'PK',
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude) ?? safeNumber(data.longtitude),
    review_rating: safeNumber(data.review_rating),
    review_count: safeNumber(data.review_count),
    open_hours: data.open_hours || {},
    images: safeArray<{ image: string; title?: string }>(data.images),
    thumbnail: cleanString(data.thumbnail),
    about: safeArray<{ name: string; options: { name: string; enabled: boolean }[] }>(data.about),
    reviews: safeArray<any>(data.user_reviews),
    timezone: cleanString(data.timezone) || 'Asia/Karachi'
  }
})

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}
function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}
function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

const navLinks = computed(() => {
  const links = [
    { label: 'About', to: '#about' },
    { label: 'Services', to: '#services' }
  ]
  if (galleryImages.value.length >= 3) links.push({ label: 'Gallery', to: '#gallery' })
  if (b.value.reviews.length > 0) links.push({ label: 'Reviews', to: '#reviews' })
  links.push({ label: 'Contact', to: '#contact' })
  return links
})

const galleryImages = computed(() => {
  const list = [...b.value.images.map(i => i.image)]
  if (b.value.thumbnail) list.unshift(b.value.thumbnail)
  b.value.reviews.forEach(r => {
    if (r.Images && Array.isArray(r.Images)) {
      r.Images.forEach((img: any) => { if (img?.url) list.push(img.url) })
    }
  })
  return [...new Set(list)].filter(Boolean).slice(0, 9)
})

const services = [
  { name: 'Dermatology & Skin Care', description: 'Advanced treatments for acne, scars, and chronic skin conditions using modern dermatological protocols.', icon: 'i-lucide-sparkles' },
  { name: 'HydraFacial', description: 'Premium medical-grade facial treatments for deep cleansing, exfoliation, and hydration.', icon: 'i-lucide-droplets' },
  { name: 'PRP Therapy', description: 'Platelet-Rich Plasma sessions for skin rejuvenation and under-eye concerns, as noted by patients.', icon: 'i-lucide-activity' },
  { name: 'Cosmetic Fillers', description: 'Professional aesthetic enhancements including lip fillers with a focus on natural, elegant results.', icon: 'i-lucide-smile' }
]

const amenities = computed(() => {
  const items: string[] = []
  b.value.about.forEach(group => {
    group.options.forEach(opt => {
      if (opt.enabled) items.push(opt.name)
    })
  })
  return items
})

const faq = computed(() => [
  { q: `Where is ${b.value.title} located?`, a: `We are located at ${b.value.address}.` },
  { q: "Do I need an appointment?", a: "Yes, appointments are required and highly recommended for all consultations and procedures." },
  { q: "What are your opening hours?", a: `Our clinic operates Monday through Saturday, with Friday hours being 2–7 PM and other days 11 AM–5 PM. We are closed on Sundays.` },
  { q: "Is the clinic wheelchair accessible?", a: "Yes, our facility includes a wheelchair accessible entrance, parking lot, and restrooms." }
])

// SEO
useSeoMeta({
  title: `${b.value.title} | Dermatologist & Medical Clinic in ${b.value.city || 'Islamabad'}`,
  description: `Experience professional skincare at ${b.value.title}. Specializing in HydraFacials, PRP, fillers, and advanced dermatology. Rated ${b.value.review_rating}/5 by ${b.value.review_count} patients.`,
  ogTitle: `${b.value.title} - Advanced Skin Care`,
  ogDescription: `Top-rated medical clinic in ${b.value.city}. Specializing in aesthetic and medical dermatology.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: b.value.postal_code,
      addressCountry: b.value.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.review_rating,
    reviewCount: b.value.review_count,
    openingHours: [
      "Mo-Th 11:00-17:00",
      "Fr 14:00-19:00",
      "Sa 11:00-17:00"
    ]
  })
])

// Form Logic
const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  if (!form.name || !form.email || !form.message) return
  
  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.name} - ${b.value.title}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = "nada_clinic@example.com" // Placeholder since no email provided in JSON
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#10b981',
    '--brand-dark': '#059669',
    '--brand-soft': '#ecfdf5',
    '--brand-ink': '#064e3b'
  }">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md shadow-lg">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-zinc-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="size-9 bg-linear-to-br from-(--brand) to-(--brand-dark) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </span>
          <span class="font-bold text-xl tracking-tight">{{ b.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
          <UButton v-if="b.phone" :href="`tel:${b.phone}`" color="emerald" variant="solid" size="md" class="rounded-full px-6 font-semibold shadow-sm hover:shadow-md transition-all">
            Call Clinic
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-zinc-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" class="absolute top-18 inset-x-0 bg-white border-b border-zinc-100 shadow-xl md:hidden">
          <nav class="flex flex-col p-4 gap-2">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="px-4 py-3 text-lg font-medium text-zinc-700 hover:bg-zinc-50 rounded-lg transition-colors">{{ link.label }}</a>
            <div class="pt-4 border-t border-zinc-100 mt-2">
              <UButton v-if="b.phone" :href="`tel:${b.phone}`" color="emerald" block size="lg" class="rounded-xl py-4 text-lg">
                Call {{ b.phone }}
              </UButton>
            </div>
          </nav>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="absolute inset-0 -z-10 bg-linear-to-b from-(--brand-soft) to-transparent opacity-50"></div>
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8 animate-in fade-in slide-in-from-left-4 duration-700">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white border border-emerald-100 rounded-full shadow-xs">
              <span class="flex h-2 w-2 rounded-full bg-emerald-500 animate-pulse"></span>
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-800">{{ b.category }}</span>
            </div>
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-zinc-900 leading-[1.1] text-balance">
              Expert Skin Care with <span class="text-(--brand-dark)">Personalized Precision</span>
            </h1>
            
            <p class="text-lg md:text-xl text-zinc-600 leading-relaxed text-pretty max-w-xl">
              Located in the heart of Islamabad, Dr. Nada's Clinic offers high-quality medical and aesthetic dermatology. Trusted by hundreds for natural, elegant results in aesthetic procedures.
            </p>

            <div class="flex flex-wrap items-center gap-6">
              <div class="flex items-center gap-1" v-if="b.review_rating">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-zinc-900 ml-1">{{ b.review_rating }}</span>
                <span class="text-zinc-500 text-sm">({{ b.review_count }} Reviews)</span>
              </div>
              <div class="flex items-center gap-2 text-zinc-500 text-sm">
                <UIcon name="i-lucide-map-pin" class="size-4 text-emerald-500" />
                <span>{{ b.city || 'Islamabad' }}</span>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b.phone" :href="`tel:${b.phone}`" color="emerald" size="xl" class="rounded-2xl px-10 py-5 font-bold text-lg shadow-lg hover:shadow-xl hover:-translate-y-0.5 transition-all">
                Book Consultation
              </UButton>
              <UButton href="#services" variant="ghost" color="neutral" size="xl" class="rounded-2xl px-10 py-5 font-bold text-lg">
                View Services
              </UButton>
            </div>
          </div>

          <div class="relative lg:block">
            <div class="aspect-4/5 md:aspect-square rounded-3xl overflow-hidden shadow-2xl bg-zinc-100">
              <img v-if="b.thumbnail" :src="b.thumbnail" :alt="b.title" fetchpriority="high" referrerpolicy="no-referrer" class="w-full h-full object-cover" />
              <div v-else class="w-full h-full bg-linear-to-br from-emerald-50 to-teal-50 flex items-center justify-center p-12">
                <UIcon name="i-lucide-stethoscope" class="size-32 text-emerald-100" />
              </div>
            </div>
            <!-- Floating Achievement -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-zinc-100 hidden sm:block animate-in fade-in zoom-in duration-1000 delay-300">
              <div class="flex items-center gap-4">
                <div class="size-12 bg-emerald-100 rounded-full flex items-center justify-center text-emerald-700">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <div>
                  <div class="text-2xl font-bold text-zinc-900">4.7/5</div>
                  <div class="text-xs text-zinc-500 uppercase font-bold tracking-widest">Patient Rating</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-16 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-zinc-100 text-center">
              <div class="text-3xl font-bold text-zinc-900 mb-1">925+</div>
              <div class="text-sm text-zinc-500 font-medium">Patients Treated</div>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-zinc-100 text-center">
              <div class="text-3xl font-bold text-zinc-900 mb-1">F-10/4</div>
              <div class="text-sm text-zinc-500 font-medium">Prime Location</div>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-zinc-100 text-center">
              <div class="text-3xl font-bold text-emerald-600 mb-1">5 ★</div>
              <div class="text-sm text-zinc-500 font-medium">800+ Top Reviews</div>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-zinc-100 text-center">
              <div class="text-3xl font-bold text-zinc-900 mb-1">Modern</div>
              <div class="text-sm text-zinc-500 font-medium">Clean & Calm</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Attributes -->
      <section class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Patient-Centric Specialized Care</h2>
            <p class="text-lg text-zinc-600 mb-8 leading-relaxed">
              Dr. Nada is widely recognized for her professionalism, gentle approach, and detailed attention to patient concerns. Whether you are visiting for chronic skin conditions like severe acne and stubborn scars or seeking aesthetic enhancements like natural lip fillers, our clinic ensures every treatment is explained clearly and executed with precision.
            </p>
            
            <div class="space-y-4">
              <h3 class="font-bold text-zinc-900">Clinic Features & Accessibility</h3>
              <div class="flex flex-wrap gap-3">
                <span v-for="item in amenities" :key="item" class="inline-flex items-center gap-1.5 px-4 py-2 bg-zinc-100 text-zinc-700 text-sm font-semibold rounded-full border border-zinc-200">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" />
                  {{ item }}
                </span>
              </div>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-4">
            <div class="bg-emerald-50 p-8 rounded-3xl space-y-4">
              <UIcon name="i-lucide-heart-pulse" class="size-8 text-emerald-600" />
              <h4 class="font-bold text-zinc-900">Caring Approach</h4>
              <p class="text-sm text-zinc-600 leading-relaxed">Reviewers frequently highlight Dr. Nada's genuine care and patience, ensuring no appointment is rushed.</p>
            </div>
            <div class="bg-zinc-50 p-8 rounded-3xl space-y-4">
              <UIcon name="i-lucide-shield-check" class="size-8 text-zinc-600" />
              <h4 class="font-bold text-zinc-900">High Standard</h4>
              <p class="text-sm text-zinc-600 leading-relaxed">Our clinical environment is kept meticulously clean and calm for patient comfort.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-zinc-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="mb-16 text-center max-w-2xl mx-auto">
            <h2 class="text-3xl md:text-5xl font-bold mb-6">Specialized Services</h2>
            <p class="text-zinc-400 text-lg">We combine clinical expertise with aesthetic artistry to help you achieve your skin goals.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" class="group bg-white/5 p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all hover:-translate-y-1">
              <div class="size-14 bg-emerald-500 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.name }}</h3>
              <p class="text-zinc-400 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Clinic Gallery</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="img" class="group relative aspect-square rounded-2xl overflow-hidden bg-zinc-100" :class="idx === 0 ? 'col-span-2 row-span-2' : ''">
              <img :src="img" alt="Gallery image" loading="lazy" referrerpolicy="no-referrer" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-4">Patient Experiences</h2>
              <p class="text-zinc-600 text-lg">Hear directly from those who have entrusted their skin to Dr. Nada's expertise.</p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-sm border border-zinc-100">
              <div class="text-4xl font-black text-zinc-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                </div>
                <div class="text-xs font-bold text-zinc-500 uppercase tracking-tighter">{{ b.review_count }} Verified Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-zinc-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-zinc-100 text-zinc-400" />
                <div>
                  <div class="font-bold text-zinc-900">{{ review.Name }}</div>
                  <div class="text-xs text-zinc-400 font-medium">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3.5 fill-current" :class="i > review.Rating ? 'text-zinc-200' : ''" />
              </div>
              <p class="text-zinc-600 text-sm leading-relaxed line-clamp-6 italic grow">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <!-- Opening Hours -->
          <div>
            <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-clock" class="text-emerald-500" />
              Opening Hours
            </h2>
            <div class="space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" class="flex justify-between items-center py-3 border-b border-zinc-100" :class="day === todayDay ? 'bg-emerald-50 -mx-4 px-4 rounded-lg font-bold text-emerald-900' : ''">
                <span class="text-zinc-900">{{ day }}</span>
                <span class="text-sm px-3 py-1 rounded-full" :class="hours[0] === 'Closed' ? 'bg-zinc-100 text-zinc-400' : 'bg-white border border-zinc-200 text-zinc-600'">
                  {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                </span>
              </div>
            </div>
          </div>

          <!-- Directions -->
          <div class="bg-zinc-900 rounded-3xl p-8 text-white flex flex-col justify-between">
            <div>
              <h2 class="text-3xl font-bold mb-6 flex items-center gap-3">
                <UIcon name="i-lucide-navigation" class="text-emerald-500" />
                Find Us
              </h2>
              <p class="text-zinc-400 mb-8 leading-relaxed">
                We are conveniently located in F-10/4, Islamabad. Free parking is available for patients.
              </p>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-emerald-500 shrink-0" />
                  <div>
                    <div class="font-bold mb-1">Our Address</div>
                    <div class="text-sm text-zinc-400">{{ b.address }}</div>
                  </div>
                </div>
                <div v-if="b.phone" class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-emerald-500 shrink-0" />
                  <div>
                    <div class="font-bold mb-1">Call Us</div>
                    <div class="text-sm text-zinc-400">{{ b.phone }}</div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="mt-12">
              <UButton v-if="b.latitude && b.longitude" :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" color="emerald" block size="xl" class="rounded-2xl py-4 font-bold">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-zinc-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="item in faq" :key="item.q" class="group bg-white border border-zinc-100 rounded-2xl shadow-sm overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-zinc-900 list-none">
                {{ item.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-400" />
              </summary>
              <div class="px-6 pb-6 text-zinc-600 leading-relaxed">
                {{ item.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Send an Enquiry</h2>
            <p class="text-lg text-zinc-600 mb-8">
              Have a question about a treatment? Fill out the form below and it will open in your email application ready to send.
            </p>
            
            <div class="bg-emerald-50 p-6 rounded-2xl border border-emerald-100 mb-8">
              <h4 class="font-bold text-emerald-900 mb-2 flex items-center gap-2">
                <UIcon name="i-lucide-info" />
                Note on Form Submission
              </h4>
              <p class="text-sm text-emerald-800/80">
                This form opens your email app with your message ready to send. Opening your email app confirms your intent to contact us directly.
              </p>
            </div>
          </div>

          <form @submit.prevent="handleContact" class="space-y-6 bg-white p-8 md:p-10 rounded-3xl border border-zinc-100 shadow-xl">
            <!-- Honeypot -->
            <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
            
            <div class="grid md:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label for="name" class="text-sm font-bold text-zinc-700">Full Name *</label>
                <input v-model="form.name" id="name" type="text" required maxlength="100" class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="John Doe" />
              </div>
              <div class="space-y-2">
                <label for="email" class="text-sm font-bold text-zinc-700">Email Address *</label>
                <input v-model="form.email" id="email" type="email" required maxlength="254" class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="john@example.com" />
              </div>
            </div>

            <div class="space-y-2">
              <label for="phone" class="text-sm font-bold text-zinc-700">Phone Number (Optional)</label>
              <input v-model="form.phone" id="phone" type="tel" maxlength="30" class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="+92 3XX XXXXXXX" />
            </div>

            <div class="space-y-2">
              <label for="message" class="text-sm font-bold text-zinc-700">Message *</label>
              <textarea v-model="form.message" id="message" required rows="4" maxlength="2000" class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none" placeholder="How can we help you?"></textarea>
            </div>

            <UButton type="submit" :disabled="formStatus === 'sending' || formStatus === 'success'" color="emerald" block size="xl" class="rounded-2xl py-4 font-bold text-lg shadow-lg">
              <span v-if="formStatus === 'idle'">Open Email Application</span>
              <span v-else-if="formStatus === 'sending'">Preparing Email...</span>
              <span v-else-if="formStatus === 'success'">Email Ready to Send!</span>
            </UButton>

            <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 rounded-xl text-sm text-center font-medium animate-in fade-in slide-in-from-top-2">
              Your email app should have opened. If it didn't, please email us directly at <strong>nada_clinic@example.com</strong>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-50 border-t border-zinc-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <span class="size-8 bg-linear-to-br from-(--brand) to-(--brand-dark) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-stethoscope" class="size-4" />
              </span>
              <span class="font-bold text-xl">{{ b.title }}</span>
            </div>
            <p class="text-zinc-500 max-w-sm mb-6 leading-relaxed">
              Dr. Nada's Clinic is a premier medical and aesthetic dermatology clinic in Islamabad, dedicated to natural beauty and healthy skin.
            </p>
            <div class="flex gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 bg-white border border-zinc-200 rounded-full flex items-center justify-center text-zinc-600 hover:text-emerald-600 hover:border-emerald-200 transition-all shadow-xs" aria-label="Call">
                <UIcon name="i-lucide-phone" />
              </a>
              <a v-if="b.latitude" :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" target="_blank" class="size-10 bg-white border border-zinc-200 rounded-full flex items-center justify-center text-zinc-600 hover:text-emerald-600 hover:border-emerald-200 transition-all shadow-xs" aria-label="Map">
                <UIcon name="i-lucide-map" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-zinc-900 mb-6 uppercase text-xs tracking-widest">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm text-zinc-500 hover:text-emerald-600 transition-colors">{{ link.label }}</a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold text-zinc-900 mb-6 uppercase text-xs tracking-widest">Visit Us</h4>
            <div class="text-sm text-zinc-500 space-y-4">
              <p>{{ b.address }}</p>
              <p class="font-bold text-zinc-900">{{ b.phone }}</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-zinc-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span v-if="b.category">{{ b.category }}</span>
            <span v-if="b.city">{{ b.city }}, PK</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden bg-white/95 backdrop-blur-md border-t border-zinc-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-8px_24px_-12px_rgba(0,0,0,0.1)] flex gap-3">
      <UButton v-if="b.phone" :href="`tel:${b.phone}`" color="emerald" block size="xl" class="rounded-xl grow flex-1 h-14 font-bold shadow-lg">
        <template #leading>
          <UIcon name="i-lucide-phone" />
        </template>
        Call Clinic
      </UButton>
      <UButton v-if="b.latitude" :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" variant="soft" color="neutral" size="xl" class="rounded-xl grow flex-1 h-14 font-bold">
        <template #leading>
          <UIcon name="i-lucide-map-pin" />
        </template>
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}

/* Ensure no horizontal scroll on tiny screens */
body {
  overflow-x: hidden;
  width: 100%;
}

/* Custom shadow for brand feel */
.shadow-brand {
  box-shadow: 0 10px 25px -5px rgba(16, 185, 129, 0.1), 0 8px 10px -6px rgba(16, 185, 129, 0.1);
}

/* Better focus states */
a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
