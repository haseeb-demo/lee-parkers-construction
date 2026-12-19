<script setup lang="ts">
/**
 * Lee Parkers Construction - Professional Roofing Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Initial Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback data for development/safety
const staticData = {
  longitude: -119.77477309999999,
  title: "Lee Parkers Construction",
  category: "Roofing contractor",
  address: "2550 S East Ave, Fresno, CA 93706",
  phone: "(559) 246-0512",
  latitude: 36.7096541,
  timezone: "America/Los_Angeles",
  complete_address: {
    street: "2550 S East Ave",
    city: "Fresno",
    postal_code: "93706",
    state: "California",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible parking lot", enabled: true }]
    }
  ]
}

const b = computed(() => live.value || staticData)

// 2. Helper Utilities
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val : []

const formatPhone = (phone: string) => {
  const cleaned = phone.replace(/\D/g, '')
  return cleaned ? `tel:${cleaned}` : ''
}

// 3. State Management
const isMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

// 4. SEO & Metadata
const businessName = computed(() => cleanString(b.value?.title) || 'Lee Parkers Construction')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Professional ${businessCategory.value} in ${businessCity.value}`,
  description: `Top-rated ${businessCategory.value} in ${businessCity.value}, CA. Quality roof repairs, installations, and maintenance services for residential and commercial properties.`,
  ogTitle: `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`,
  ogDescription: `Looking for reliable roofing in ${businessCity.value}? ${businessName.value} specializes in expert installations and repairs. Contact us today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// 5. Structured Data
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
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: 'https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1200'
  })
])

// 6. Event Handlers
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

const handleSubmit = () => {
  if (form.website) {
    formStatus.value = 'success' // Silent honeypot rejection
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@leeparkersconstruction.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 7. Client-side Time Logic
const todayHours = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[today]
  if (hours) todayHours.value = hours
  
  const handleEsc = (e: KeyboardEvent) => {
    if (e.key === 'Escape') closeMenu()
  }
  window.addEventListener('keydown', handleEsc)
  onUnmounted(() => window.removeEventListener('keydown', handleEsc))
})

// 8. Derived Content Data
const services = [
  { name: 'Roof Installation', icon: 'i-lucide-house', description: 'Complete roofing systems for new builds and major renovations using premium materials.' },
  { name: 'Repair & Maintenance', icon: 'i-lucide-wrench', description: 'Fast, effective solutions for leaks, damaged shingles, and weather-related wear.' },
  { name: 'Professional Inspection', icon: 'i-lucide-clipboard-check', description: 'Thorough structural assessments to identify potential issues before they become costly.' },
  { name: 'Gutter Services', icon: 'i-lucide-droplets', description: 'Seamless gutter installation and cleaning to ensure proper water diversion from your foundation.' }
]

const faqs = [
  { label: 'Do you provide free estimates?', content: 'Yes, we offer professional consultations and estimates for all roofing projects in the Fresno area. Contact us to schedule an appointment.' },
  { label: 'What types of roofing do you specialize in?', content: 'As a local roofing contractor, we handle a wide range of materials including asphalt shingles, metal roofing, and flat roof systems common in California.' },
  { label: 'How long does a typical roof replacement take?', content: 'While every project varies by size and complexity, most residential roof replacements are completed within 2 to 5 business days.' },
  { label: 'Are you available for emergency repairs?', content: 'We prioritize urgent repair needs. Please call us directly at (559) 246-0512 for the fastest response to active leaks or storm damage.' }
]

const galleryImages = [
  { url: 'https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=800', alt: 'Roofing professional installing new shingles' },
  { url: 'https://images.unsplash.com/photo-1484154218962-a197022b5858?auto=format&fit=crop&q=80&w=800', alt: 'Close up of high quality roofing tiles' },
  { url: 'https://images.unsplash.com/photo-1513584684374-8bdb74838a0f?auto=format&fit=crop&q=80&w=800', alt: 'Modern suburban home with fresh roof installation' },
  { url: 'https://images.unsplash.com/photo-1505691938895-1758d7eaa511?auto=format&fit=crop&q=80&w=800', alt: 'Professional roofing crew at work' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-orange-100" style="--brand: #f97316; --brand-dark: #ea580c; --brand-soft: #fff7ed; --brand-ink: #c2410c;">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo -->
          <a href="#" class="flex items-center gap-2 group shrink-0" aria-label="Home">
            <div class="bg-(--brand) p-2 rounded-lg text-white group-hover:scale-105 transition-transform duration-200">
              <UIcon name="i-lucide-construction" class="size-6" />
            </div>
            <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
          </a>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8 font-medium">
            <a v-for="item in ['About', 'Services', 'Gallery', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-slate-600 hover:text-(--brand) transition-colors text-sm uppercase tracking-wider">
              {{ item }}
            </a>
            <a :href="formatPhone(b?.phone || '')" class="bg-(--brand) text-white px-5 py-2.5 rounded-full hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg text-sm font-semibold flex items-center gap-2">
              <UIcon name="i-lucide-phone" class="size-4" />
              Call Now
            </a>
          </nav>

          <!-- Mobile Toggle -->
          <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 hover:text-(--brand) transition-colors" :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle Menu">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="flex flex-col p-6 gap-4">
            <a v-for="item in ['About', 'Services', 'Gallery', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu" class="text-lg font-medium text-slate-900 hover:text-(--brand) transition-colors px-4 py-2 bg-slate-50 rounded-xl">
              {{ item }}
            </a>
            <a :href="formatPhone(b?.phone || '')" class="mt-2 w-full bg-(--brand) text-white text-center py-4 rounded-xl font-bold text-lg flex items-center justify-center gap-2">
              <UIcon name="i-lucide-phone" class="size-5" />
              Call Us: {{ b?.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1920" 
            alt="New roof installation overview" 
            class="w-full h-full object-cover opacity-40"
            referrerpolicy="no-referrer"
            decoding="async"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
          <div class="max-w-3xl">
            <UBadge v-if="businessCategory" color="primary" variant="solid" class="mb-6 uppercase tracking-widest px-4 py-1 text-xs font-bold rounded-full bg-(--brand)">
              {{ businessCategory }} in {{ businessCity }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white leading-tight mb-6 text-balance">
              Reliable Roofing Excellence for Every <span class="text-(--brand)">California</span> Home.
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 mb-10 leading-relaxed text-pretty">
              At {{ businessName }}, we specialize in professional roof installations, repairs, and inspections designed to withstand the Central Valley heat.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-xl font-bold text-lg hover:bg-(--brand-dark) hover:scale-105 transition-all text-center shadow-2xl shadow-orange-500/20">
                Request a Free Quote
              </a>
              <a href="#services" class="px-8 py-4 bg-white/10 text-white backdrop-blur-md border border-white/20 rounded-xl font-bold text-lg hover:bg-white/20 transition-all text-center">
                Explore Our Services
              </a>
            </div>
            
            <div class="mt-12 flex items-center gap-6">
              <div v-if="b?.complete_address?.city" class="flex items-center gap-2 text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span class="text-sm font-medium">{{ b.complete_address.city }}, {{ b.complete_address.state }}</span>
              </div>
              <div v-if="todayHours" class="flex items-center gap-2 text-slate-400 border-l border-white/10 pl-6">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span class="text-sm font-medium">Open Today: {{ todayHours }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Business Highlights (Grid) -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
            <div class="relative group">
              <div class="absolute -inset-4 bg-orange-100 rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
              <img 
                src="https://images.unsplash.com/photo-1513584684374-8bdb74838a0f?auto=format&fit=crop&q=80&w=1200" 
                alt="Finished modern roofing project" 
                class="relative rounded-2xl shadow-xl w-full h-[500px] object-cover"
                referrerpolicy="no-referrer"
                loading="lazy"
                @error="handleImageError"
              />
            </div>
            <div>
              <h2 class="text-base font-bold text-(--brand) tracking-[0.2em] uppercase mb-4">About the Contractor</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6">Expertise You Can Trust Under the Fresno Sun.</h3>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                {{ businessName }} is a dedicated roofing contractor based in Fresno, California. We understand that your roof is the first line of defense for your family and assets. That's why we bring uncompromising quality and meticulous attention to every project, whether it's a small leak repair or a full-scale residential replacement.
              </p>
              
              <div class="space-y-4">
                <div v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 bg-white p-4 rounded-xl shadow-sm border border-slate-100">
                  <div class="bg-orange-50 p-2 rounded-lg">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand)" />
                  </div>
                  <span class="font-semibold text-slate-700">{{ opt.name }}</span>
                </div>
                <div class="flex items-center gap-3 bg-white p-4 rounded-xl shadow-sm border border-slate-100">
                  <div class="bg-orange-50 p-2 rounded-lg">
                    <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand)" />
                  </div>
                  <span class="font-semibold text-slate-700">Fully Licensed & Local Experts</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Services Section -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6">Built to Last: Our Services</h2>
            <p class="text-lg text-slate-600">We provide comprehensive roofing solutions tailored to the specific needs of Central California property owners.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" class="p-8 bg-white rounded-2xl border border-slate-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group">
              <div class="bg-slate-50 size-14 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors duration-300">
                <UIcon :name="service.icon" class="size-7 text-slate-700 group-hover:text-white transition-colors duration-300" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Gallery (Illustrative Showcase) -->
      <section id="gallery" class="py-24 bg-slate-900 overflow-hidden scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-(--brand) tracking-[0.2em] uppercase mb-4">Workmanship</h2>
              <h3 class="text-3xl md:text-5xl font-extrabold text-white leading-tight">Professional Quality Standards.</h3>
            </div>
            <p class="text-slate-400 max-w-xs text-sm">Visual representations of the roofing styles and professional standards we uphold on every job site.</p>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" :class="idx === 0 ? 'col-span-2 row-span-2' : ''" class="relative group overflow-hidden rounded-2xl aspect-square bg-slate-800">
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-6">
                <p class="text-white text-sm font-medium">{{ img.alt }}</p>
              </div>
            </div>
          </div>
          <p class="text-center text-slate-500 text-xs mt-8">Note: Images are illustrative representations of our service capabilities.</p>
        </div>
      </section>

      <!-- 6. FAQ Section -->
      <section class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Got questions about your next roofing project? We've got answers.</p>
          </div>
          
          <UAccordion 
            :items="faqs" 
            variant="outline"
            :ui="{ 
              wrapper: 'bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden',
              item: { 
                padding: 'p-6',
                label: 'text-lg font-bold text-slate-800'
              },
              default: { 
                class: 'hover:bg-slate-50 transition-colors'
              }
            }" 
          />
        </div>
      </section>

      <!-- 7. Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2.5rem] shadow-2xl shadow-slate-200 overflow-hidden border border-slate-100">
            <div class="grid grid-cols-1 lg:grid-cols-2">
              
              <!-- Contact Info -->
              <div class="p-8 md:p-16 lg:bg-slate-900 lg:text-white">
                <h2 class="text-3xl md:text-5xl font-extrabold mb-8">Let's Protect Your Property.</h2>
                <p class="text-lg text-slate-500 lg:text-slate-400 mb-12">Whether you need an urgent leak repair or a comprehensive roofing quote, our team is ready to assist property owners across the Central Valley.</p>
                
                <div class="space-y-8">
                  <div class="flex gap-6 group">
                    <div class="bg-orange-50 lg:bg-white/10 size-14 rounded-2xl flex items-center justify-center shrink-0 group-hover:scale-110 transition-transform">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold uppercase tracking-widest text-slate-400 mb-1">Call Us Directly</p>
                      <a :href="formatPhone(b?.phone || '')" class="text-xl font-bold hover:text-(--brand) transition-colors">{{ b?.phone || '(559) 246-0512' }}</a>
                    </div>
                  </div>

                  <div v-if="b?.address" class="flex gap-6 group">
                    <div class="bg-orange-50 lg:bg-white/10 size-14 rounded-2xl flex items-center justify-center shrink-0 group-hover:scale-110 transition-transform">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold uppercase tracking-widest text-slate-400 mb-1">Visit Our Office</p>
                      <address class="text-xl font-bold not-italic">{{ b.address }}</address>
                    </div>
                  </div>

                  <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="mt-8 rounded-2xl overflow-hidden grayscale contrast-125 opacity-70 hover:grayscale-0 hover:opacity-100 transition-all duration-500">
                    <iframe
                      width="100%"
                      height="200"
                      frameborder="0"
                      style="border:0"
                      :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                      allowfullscreen
                      loading="lazy"
                    ></iframe>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="p-8 md:p-16 bg-white">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-500 mb-8">Fill out the form below and it will prepare an email directly to our team.</p>
                
                <form @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100" 
                        placeholder="John Doe"
                        class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254" 
                        placeholder="john@example.com"
                        class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30" 
                      placeholder="(559) 000-0000"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      rows="4" 
                      required 
                      maxlength="2000" 
                      placeholder="Tell us about your roofing project..."
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="space-y-4">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full bg-(--brand) text-white py-5 rounded-xl font-bold text-lg hover:bg-(--brand-dark) disabled:opacity-50 disabled:cursor-not-allowed transition-all shadow-xl shadow-orange-500/10 flex items-center justify-center gap-3"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                    </button>
                    
                    <p class="text-xs text-slate-500 text-center">
                      <UIcon name="i-lucide-info" class="size-3 inline mr-1" />
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex items-start gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 mt-0.5" />
                    <p class="text-sm font-medium">Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@leeparkersconstruction.com' }}.</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded-lg text-white">
                <UIcon name="i-lucide-construction" class="size-5" />
              </div>
              <span class="font-bold text-white text-xl">{{ businessName }}</span>
            </div>
            <p class="max-w-sm mb-8 leading-relaxed">
              Professional roofing solutions for the Fresno community. We take pride in building durable roofs that protect your family and enhance your property value.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 bg-white/5 rounded-lg flex items-center justify-center hover:bg-(--brand) hover:text-white transition-all" aria-label="Find us on Google">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a :href="formatPhone(b?.phone || '')" class="size-10 bg-white/5 rounded-lg flex items-center justify-center hover:bg-(--brand) hover:text-white transition-all" aria-label="Call Us">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Navigation</h4>
            <ul class="space-y-4 font-medium">
              <li><a href="#about" class="hover:text-(--brand) transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand) transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a></li>
              <li><a href="#contact" class="hover:text-(--brand) transition-colors">Request Quote</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Location</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                <span>{{ b?.address || '2550 S East Ave, Fresno, CA 93706' }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                <span>{{ b?.phone || '(559) 246-0512' }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>License #CSL-{{ b?.cid ? b.cid.slice(-6) : 'PENDING' }}</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-check-circle" class="size-3 text-green-500" /> Locally Owned</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-1/2 -translate-x-1/2 w-[90%] z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-slate-900/90 backdrop-blur-xl border border-white/10 rounded-2xl p-2 flex gap-2 shadow-2xl">
        <a :href="formatPhone(b?.phone || '')" class="grow flex items-center justify-center gap-2 bg-(--brand) text-white h-14 rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a href="#contact" class="grow flex items-center justify-center gap-2 bg-white text-slate-900 h-14 rounded-xl font-bold">
          <UIcon name="i-lucide-mail" class="size-5" />
          Enquire
        </a>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 */
:root {
  --brand: #f97316;
  --brand-dark: #ea580c;
  --brand-soft: #fff7ed;
  --brand-ink: #c2410c;
}

/* Ensure smooth section transitions */
section {
  position: relative;
}

/* Improve typography legibility */
p {
  line-height: 1.6;
}

/* Scroll padding for sticky header */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}
</style>
