<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// Define page metadata for light mode
definePageMeta({
  colorMode: 'light'
})

// Business Data Source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback data from the prompt for resilience
const fallbackData = {
  "longitude": -119.77477309999999,
  "title": "Lee Parkers Construction",
  "category": "Roofing contractor",
  "address": "2550 S East Ave, Fresno, CA 93706",
  "phone": "(559) 246-0512",
  "timezone": "America/Los_Angeles",
  "complete_address": {
    "street": "2550 S East Ave",
    "city": "Fresno",
    "postal_code": "93706",
    "state": "California",
    "country": "US"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible parking lot", "enabled": true }
      ]
    }
  ]
}

const b = computed(() => live.value || fallbackData)

// SEO & Meta
const businessName = computed(() => b.value?.title || 'Lee Parkers Construction')
const businessCategory = computed(() => b.value?.category || 'Roofing Contractor')
const businessCity = computed(() => b.value?.complete_address?.city || 'Fresno')
const businessPhone = computed(() => b.value?.phone || '(559) 246-0512')

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional ${businessCategory.value.toLowerCase()} services in ${businessCity.value}. Expert roofing solutions including repairs, installations, and maintenance for homes and businesses.`,
  ogTitle: `${businessName.value} | Roofing Services in ${businessCity.value}`,
  ogDescription: `Reliable ${businessCategory.value.toLowerCase()} at ${b.value?.address || 'Fresno'}. Contact us today for professional roofing expertise.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: businessPhone.value,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])

// State Management
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const now = new Date()
  if (b.value?.timezone) {
    try {
      todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone }).format(now)
    } catch (e) {
      todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(now)
    }
  } else {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(now)
  }
})

// Helpers
const cleanString = (val: any) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const hasHours = computed(() => Object.keys(b.value?.open_hours || {}).length > 0)
const accessibleOptions = computed(() => {
  const options: string[] = []
  b.value?.about?.forEach((group: any) => {
    group.options?.forEach((opt: any) => {
      if (opt.enabled) options.push(opt.name)
    })
  })
  return options
})

// Contact Form Logic
const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'leeparkersconstruction@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Navigation Links
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-orange-100 selection:text-orange-900 scroll-smooth"
    style="--brand: #f97316; --brand-dark: #ea580c; --brand-soft: #fff7ed; --brand-ink: #9a3412;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-hammer" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-neutral-900 truncate">{{ businessName }}</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
            <UButton :to="`tel:${businessPhone}`" color="orange" size="lg" class="rounded-full px-6 font-semibold shadow-sm">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-neutral-600 hover:text-neutral-900 outline-hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Toggle menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-neutral-100 absolute w-full left-0 shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="block text-lg font-medium text-neutral-900">
              {{ link.name }}
            </a>
            <div class="pt-4 flex flex-col gap-3">
              <UButton :to="`tel:${businessPhone}`" block color="orange" size="xl" class="rounded-xl">
                Call {{ businessPhone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl text-center lg:text-left">
              <UBadge color="orange" variant="soft" size="lg" class="mb-6 rounded-full px-4 py-1">
                {{ businessCategory }} in {{ businessCity }}
              </UBadge>
              <h1 class="text-4xl sm:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance leading-tight mb-6">
                Premium Roofing Solutions for Your Peace of Mind
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 mb-10 text-pretty leading-relaxed">
                Trusted craftsmanship and durable materials to protect your home. Serving Fresno and surrounding areas with professional construction expertise.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton size="xl" color="orange" :to="`tel:${businessPhone}`" class="px-8 rounded-xl font-bold shadow-md">
                  Request a Quote
                </UButton>
                <UButton size="xl" variant="outline" color="neutral" href="#services" class="px-8 rounded-xl font-bold">
                  Our Services
                </UButton>
              </div>
              <div class="mt-12 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-neutral-100 flex items-center justify-center overflow-hidden">
                    <UAvatar :src="`https://i.pravatar.cc/150?u=${i}`" size="sm" alt="User" />
                  </div>
                </div>
                <div class="text-sm text-neutral-600">
                  <span class="font-bold text-neutral-900">Local choice</span> in Fresno County
                </div>
              </div>
            </div>
            <div class="relative lg:block">
              <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-neutral-100">
                <img 
                  src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1200" 
                  alt="Professional roofing work in progress" 
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block border border-neutral-100">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-orange-100 text-(--brand-ink) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-8" />
                  </div>
                  <div>
                    <div class="font-bold text-neutral-900">Fully Licensed</div>
                    <div class="text-sm text-neutral-500">Professional Contractor</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <!-- Abstract Background Shape -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 w-1/2 h-full bg-linear-to-bl from-orange-50/50 to-transparent rounded-full blur-3xl -z-10"></div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-50 border-y border-neutral-100 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
              <span class="text-xs font-bold uppercase tracking-widest text-neutral-400">Location</span>
              <span class="font-semibold text-neutral-900">{{ businessCity }}, {{ b.value?.complete_address?.state || 'CA' }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
              <span class="text-xs font-bold uppercase tracking-widest text-neutral-400">Category</span>
              <span class="font-semibold text-neutral-900">{{ businessCategory }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
              <span class="text-xs font-bold uppercase tracking-widest text-neutral-400">Accessibility</span>
              <span class="font-semibold text-neutral-900">{{ accessibleOptions[0] || 'Fully Accessible' }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
              <span class="text-xs font-bold uppercase tracking-widest text-neutral-400">Phone</span>
              <a :href="`tel:${businessPhone}`" class="font-semibold text-(--brand-ink) hover:underline">{{ businessPhone }}</a>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="aspect-video rounded-3xl overflow-hidden shadow-lg bg-neutral-100">
                <img 
                  src="https://images.unsplash.com/photo-1480074568708-e7b720bb3f09?auto=format&fit=crop&q=80&w=800" 
                  alt="Residential home with a high-quality roof" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6">Expert Craftsmanship at Your Service</h2>
              <p class="text-lg text-neutral-600 mb-6 leading-relaxed">
                Lee Parkers Construction has established itself as a reliable name in Fresno for high-quality roofing and construction services. We understand that your roof is your home's first line of defense, which is why we never compromise on quality or safety.
              </p>
              <p class="text-lg text-neutral-600 mb-8 leading-relaxed">
                From simple repairs to complete roof replacements, our team brings precision and professional attention to every project. We are proud to serve our local community from our location at 2550 S East Ave.
              </p>
              <ul class="space-y-4 mb-10">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <span class="text-neutral-700 font-medium">Licensed and insured professional team</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <span class="text-neutral-700 font-medium">High-quality materials for long-lasting results</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <span class="text-neutral-700 font-medium">Dedicated to customer satisfaction in Fresno</span>
                </li>
              </ul>
              <div class="flex flex-wrap gap-4">
                <UButton size="lg" color="orange" :to="`tel:${businessPhone}`" class="rounded-xl px-6">
                  Talk to an Expert
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-3xl sm:text-4xl font-bold mb-6">Our Roofing Expertise</h2>
            <p class="text-neutral-400 text-lg">
              We offer comprehensive roofing solutions tailored to the specific needs of California homes and commercial properties.
            </p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-neutral-800/50 backdrop-blur-sm p-8 rounded-3xl border border-neutral-700 hover:border-orange-500/50 transition-colors group">
              <div class="size-14 bg-orange-500/10 text-orange-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Residential Roofing</h3>
              <p class="text-neutral-400 mb-6">
                Complete installation and replacement services for family homes, using durable shingles and weather-resistant materials.
              </p>
              <img src="https://images.unsplash.com/photo-1628177142898-93e36e4e3a50?auto=format&fit=crop&q=80&w=600" 
                alt="Residential roofing project" class="w-full h-40 object-cover rounded-xl grayscale opacity-40 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-500" />
            </div>

            <!-- Service 2 -->
            <div class="bg-neutral-800/50 backdrop-blur-sm p-8 rounded-3xl border border-neutral-700 hover:border-orange-500/50 transition-colors group">
              <div class="size-14 bg-orange-500/10 text-orange-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-building-2" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Commercial Roofing</h3>
              <p class="text-neutral-400 mb-6">
                Specialized roofing solutions for businesses, warehouses, and industrial complexes across the Fresno area.
              </p>
              <img src="https://images.unsplash.com/photo-1516714819001-8ee7a13b71d7?auto=format&fit=crop&q=80&w=600" 
                alt="Commercial building roof" class="w-full h-40 object-cover rounded-xl grayscale opacity-40 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-500" />
            </div>

            <!-- Service 3 -->
            <div class="bg-neutral-800/50 backdrop-blur-sm p-8 rounded-3xl border border-neutral-700 hover:border-orange-500/50 transition-colors group">
              <div class="size-14 bg-orange-500/10 text-orange-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roof Repairs</h3>
              <p class="text-neutral-400 mb-6">
                Fast and effective repair services for leaks, missing shingles, and storm damage to maintain your roof's integrity.
              </p>
              <div class="mt-6 flex flex-wrap gap-2">
                <span class="px-3 py-1 bg-neutral-700 text-xs rounded-full">Shingle Repair</span>
                <span class="px-3 py-1 bg-neutral-700 text-xs rounded-full">Leak Detection</span>
                <span class="px-3 py-1 bg-neutral-700 text-xs rounded-full">Storm Damage</span>
              </div>
            </div>
          </div>
          
          <div class="mt-16 bg-linear-to-r from-orange-600 to-orange-400 p-8 sm:p-12 rounded-3xl text-center">
            <h3 class="text-2xl sm:text-3xl font-bold mb-6">Need a Custom Inspection?</h3>
            <p class="text-orange-50 text-lg mb-10 max-w-2xl mx-auto">
              Our experts can evaluate your current roof condition and provide a detailed report on necessary maintenance or upgrades.
            </p>
            <UButton size="xl" color="neutral" variant="solid" :to="`tel:${businessPhone}`" class="bg-white text-orange-600 hover:bg-orange-50 px-10 rounded-xl font-bold">
              Call {{ businessPhone }}
            </UButton>
          </div>
        </div>
        <!-- Decorative Grid -->
        <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 40px 40px;"></div>
      </section>

      <!-- Why Us Section -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-start">
            <div class="lg:w-1/3">
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6">Why Homeowners Trust Lee Parkers</h2>
              <p class="text-neutral-600 leading-relaxed mb-8">
                Building trust through transparency and quality. We are committed to providing the best value for your construction investment.
              </p>
              <div class="p-6 bg-orange-50 rounded-2xl border border-orange-100">
                <div class="font-bold text-(--brand-ink) mb-2">Service Area</div>
                <div class="text-neutral-700">Providing expert services to all residential and commercial areas in Fresno, California.</div>
              </div>
            </div>
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-8">
              <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-orange-500 mb-6">
                  <UIcon name="i-lucide-user-check" class="size-7" />
                </div>
                <h3 class="text-xl font-bold mb-3">Local Expertise</h3>
                <p class="text-neutral-600">Based in Fresno, we understand the local climate challenges and building codes perfectly.</p>
              </div>
              <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-orange-500 mb-6">
                  <UIcon name="i-lucide-gem" class="size-7" />
                </div>
                <h3 class="text-xl font-bold mb-3">Quality Materials</h3>
                <p class="text-neutral-600">We use only industry-leading materials that offer durability and visual appeal for your property.</p>
              </div>
              <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-orange-500 mb-6">
                  <UIcon name="i-lucide-clock" class="size-7" />
                </div>
                <h3 class="text-xl font-bold mb-3">Timely Delivery</h3>
                <p class="text-neutral-600">We respect your schedule and work efficiently to complete projects within the agreed timeframe.</p>
              </div>
              <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-orange-500 mb-6">
                  <UIcon name="i-lucide-accessibility" class="size-7" />
                </div>
                <h3 class="text-xl font-bold mb-3">Accessible Facilities</h3>
                <p class="text-neutral-600">Our location features a wheelchair accessible parking lot for the convenience of all visitors.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-neutral-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-neutral-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Find quick answers about our roofing and construction services.</p>
          </div>
          
          <div class="space-y-4">
            <UAccordion
              variant="soft"
              color="neutral"
              size="xl"
              :items="[
                { label: 'Where is Lee Parkers Construction located?', content: `We are located at ${b.value?.address || '2550 S East Ave, Fresno, CA 93706'}. Visit us for a consultation or give us a call.` },
                { label: 'What types of roofing do you handle?', content: 'We specialize in both residential and commercial roofing, including shingle replacement, leak repairs, and full installations.' },
                { label: 'How can I request a quote for my project?', content: `You can call us directly at ${businessPhone} or use our contact form at the bottom of the page to send us an enquiry.` },
                { label: 'Is your location wheelchair accessible?', content: 'Yes, our premises include a wheelchair accessible parking lot to ensure all our clients can visit us comfortably.' }
              ]"
              class="bg-white border border-neutral-200 rounded-2xl overflow-hidden shadow-sm"
            />
          </div>
        </div>
      </section>

      <!-- Location & Contact Section -->
      <section id="location" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Form Column -->
            <div id="contact" class="scroll-mt-24">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-100">
                <h2 class="text-3xl font-bold text-neutral-900 mb-4">Send an Enquiry</h2>
                <p class="text-neutral-600 mb-8">
                  Have a question about a project? Fill out the form below and we'll be in touch.
                </p>
                
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="name" class="block text-sm font-semibold text-neutral-700 mb-2">Full Name *</label>
                      <input 
                        id="name" v-model="form.name" required type="text" maxlength="100"
                        class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-hidden transition-all"
                        placeholder="John Doe"
                      />
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-semibold text-neutral-700 mb-2">Email Address *</label>
                      <input 
                        id="email" v-model="form.email" required type="email" maxlength="254"
                        class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-hidden transition-all"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>
                  
                  <div>
                    <label for="phone" class="block text-sm font-semibold text-neutral-700 mb-2">Phone Number</label>
                    <input 
                      id="phone" v-model="form.phone" type="tel" maxlength="30"
                      class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-hidden transition-all"
                      placeholder="(555) 000-0000"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-semibold text-neutral-700 mb-2">Your Message *</label>
                    <textarea 
                      id="message" v-model="form.message" required rows="4" maxlength="2000"
                      class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-hidden transition-all"
                      placeholder="Tell us about your roofing needs..."
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex items-start gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-6 shrink-0" />
                    <div>
                      <p class="font-bold">Your email app should have opened.</p>
                      <p class="text-sm">If it did not, please email us directly at leeparkersconstruction@gmail.com</p>
                    </div>
                  </div>

                  <UButton 
                    type="submit" size="xl" color="orange" block 
                    class="rounded-xl font-bold py-4" 
                    :loading="formStatus === 'sending'"
                    :disabled="formStatus === 'sending'"
                  >
                    Open Email Application
                  </UButton>
                  
                  <p class="text-xs text-neutral-500 text-center italic">
                    This form opens your email app with your message ready to send.
                  </p>
                </form>
              </div>
            </div>

            <!-- Info & Map Column -->
            <div class="space-y-12">
              <div>
                <h3 class="text-2xl font-bold text-neutral-900 mb-6">Contact Information</h3>
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-neutral-100 rounded-full flex items-center justify-center text-orange-500 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Address</div>
                      <address class="not-italic text-neutral-600">{{ b.value?.address || '2550 S East Ave, Fresno, CA 93706' }}</address>
                      <UButton 
                        variant="link" color="orange" :padded="false" size="sm" 
                        class="mt-1 font-bold"
                        :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value?.address || '2550 S East Ave, Fresno, CA 93706')}`"
                        target="_blank" rel="noopener noreferrer"
                      >
                        Get Directions
                      </UButton>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-neutral-100 rounded-full flex items-center justify-center text-orange-500 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Phone</div>
                      <a :href="`tel:${businessPhone}`" class="text-neutral-600 hover:text-(--brand-ink)">{{ businessPhone }}</a>
                      <div class="text-xs text-neutral-400 mt-1">Available for calls during business hours</div>
                    </div>
                  </div>

                  <div v-if="hasHours" class="flex items-start gap-4">
                    <div class="size-10 bg-neutral-100 rounded-full flex items-center justify-center text-orange-500 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div class="flex-1">
                      <div class="font-bold text-neutral-900 mb-2">Operating Hours</div>
                      <div class="grid grid-cols-2 gap-x-8 gap-y-1 text-sm">
                        <template v-for="(hours, day) in b.value.open_hours" :key="day">
                          <span :class="{'font-bold text-orange-600': day === todayDay}" class="text-neutral-500">{{ day }}</span>
                          <span :class="{'font-bold text-orange-600': day === todayDay}" class="text-neutral-900 text-right">{{ hours }}</span>
                        </template>
                      </div>
                    </div>
                  </div>
                  <div v-else class="flex items-start gap-4">
                    <div class="size-10 bg-neutral-100 rounded-full flex items-center justify-center text-orange-500 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Operating Hours</div>
                      <div class="text-neutral-600 italic">Please contact us for our current hours of operation.</div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="aspect-video rounded-3xl overflow-hidden border border-neutral-200 shadow-sm bg-neutral-100 relative">
                <iframe
                  v-if="b.value?.latitude && (b.value?.longitude || b.value?.longtitude)"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY&q=${b.value.latitude},${b.value.longitude || b.value.longtitude}`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business location map"
                  class="grayscale contrast-110"
                ></iframe>
                <!-- Simple Fallback UI if no API Key or for demonstration -->
                <div class="w-full h-full flex flex-col items-center justify-center p-8 text-center gap-4 bg-neutral-100">
                  <UIcon name="i-lucide-map" class="size-12 text-neutral-300" />
                  <div>
                    <p class="font-bold text-neutral-900">Find us in Fresno</p>
                    <p class="text-sm text-neutral-500 mb-4">{{ b.value?.address }}</p>
                    <UButton 
                      color="neutral" variant="solid" class="rounded-xl shadow-sm"
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value?.address || '2550 S East Ave, Fresno, CA 93706')}`"
                      target="_blank"
                    >
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-16 pb-24 md:pb-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-orange-500 rounded flex items-center justify-center">
                <UIcon name="i-lucide-hammer" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-neutral-400 text-lg max-w-sm mb-6 leading-relaxed">
              Professional roofing and construction services dedicated to quality, safety, and customer satisfaction in Fresno, California.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-white mb-6 uppercase text-sm tracking-widest">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-neutral-400 hover:text-orange-400 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold text-white mb-6 uppercase text-sm tracking-widest">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-neutral-400">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-neutral-500" />
                <a :href="`tel:${businessPhone}`" class="hover:text-white">{{ businessPhone }}</a>
              </li>
              <li class="flex items-start gap-3 text-neutral-400">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-neutral-500" />
                <span>{{ businessCity }}, {{ b.value?.complete_address?.state }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-neutral-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-neutral-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>{{ businessCategory }} in Fresno</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-accessibility" class="size-4" /> Wheelchair Accessible</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 md:hidden bg-white border-t border-neutral-100 px-4 py-3 pb-[calc(env(safe-area-inset-bottom)+12px)] flex gap-3 shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${businessPhone}`" block color="orange" size="xl" class="grow rounded-xl font-bold">
        <template #leading>
          <UIcon name="i-lucide-phone" class="size-5" />
        </template>
        Call
      </UButton>
      <UButton 
        :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value?.address || '2550 S East Ave, Fresno, CA 93706')}`"
        target="_blank"
        block color="neutral" variant="solid" size="xl" class="grow rounded-xl font-bold bg-neutral-900 text-white"
      >
        <template #leading>
          <UIcon name="i-lucide-map-pin" class="size-5" />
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

/* Base styles for standard Tailwind v4 */
@theme {
  --font-sans: 'Inter', ui-sans-serif, system-ui, sans-serif;
}

body {
  font-family: var(--font-sans);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 300ms;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
