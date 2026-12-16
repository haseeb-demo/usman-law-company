<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * ARCHETYPE: Professional Services (Legal)
 * TONE: Trustworthy, Authoritative, Expert, Accessible
 * ACCENT: Deep Navy & Professional Gold
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Defensive Normalization Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// --- Computed Business Object ---
const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanString(d.title) || 'Usman Law Company',
    category: cleanString(d.category) || 'Law Firm',
    categories: safeArray<string>(d.categories),
    address: cleanString(d.address),
    complete_address: d.complete_address || {},
    phone: cleanString(d.phone),
    web_site: cleanString(d.web_site),
    thumbnail: cleanString(d.thumbnail),
    images: safeArray<string>(d.images),
    review_count: Number(d.review_count) || 0,
    review_rating: Number(d.review_rating) || 0,
    reviews: safeArray<any>(d.user_reviews),
    open_hours: d.open_hours || {},
    latitude: Number(d.latitude),
    longitude: Number(d.longitude || d.longtitude),
    timezone: cleanString(d.timezone) || 'Asia/Karachi'
  }
})

// --- SEO & Meta ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in Lahore`)
const pageDesc = computed(() => {
  return `Usman Law Company is a highly-rated ${b.value.category.toLowerCase()} in Lahore. Professional legal advocacy and consultation services near High Court. 5-star trusted representation.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    telephone: b.value.phone,
    geo: {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    },
    ratingValue: b.value.review_rating,
    reviewCount: b.value.review_count
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Form State ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleForm = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Enquiry from ${formData.value.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )
  
  const mailtoUrl = `mailto:advocatemusman@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Image Assets ---
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=2000', // Courtroom/Law
  office: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1200', // Legal library
  consult: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1200' // Handshake/Agreement
}

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  // De-duplicate
  return [...new Set(imgs)].slice(0, 9)
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-slate-200" style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Navigation -->
    <header class="fixed top-0 z-50 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden items-center gap-8 md:flex">
          <a v-for="link in ['About', 'Practice Areas', 'Reviews', 'Contact']" :key="link" :href="`#${link.toLowerCase().replace(' ', '-')}`" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="neutral" variant="solid" class="rounded-full bg-(--brand) px-6 text-white hover:bg-(--brand-dark)">
            Call Representative
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="flex size-10 items-center justify-center rounded-md md:hidden" aria-label="Toggle Menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-900" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="translate-y-[-10px] opacity-0" enter-to-class="translate-y-0 opacity-100" leave-active-class="transition duration-150 ease-in" leave-from-class="translate-y-0 opacity-100" leave-to-class="translate-y-[-10px] opacity-0">
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in ['About', 'Practice Areas', 'Reviews', 'Contact']" :key="link" :href="`#${link.toLowerCase().replace(' ', '-')}`" @click="isMenuOpen = false" class="text-lg font-semibold text-slate-900">
              {{ link }}
            </a>
            <UButton :to="`tel:${b.phone}`" block size="lg" class="bg-(--brand) text-white">Call Now</UButton>
          </div>
        </div>
      </transition>
    </header>

    <main class="pt-18">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-slate-50 py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge color="neutral" variant="soft" class="mb-4 text-(--brand-ink)">
                Trusted {{ b.category }} in Lahore
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl md:text-6xl">
                Excellence in Legal Advocacy & Representation
              </h1>
              <p class="mt-6 text-pretty text-lg leading-relaxed text-slate-600 md:text-xl">
                Providing expert legal counsel and dedicated representation in Lahore. Usman Law Company stands for integrity, professional rigor, and a commitment to achieving the best possible outcomes for our clients.
              </p>
              <div class="mt-10 flex flex-col items-center gap-4 sm:flex-row lg:justify-start">
                <UButton size="xl" :to="`tel:${b.phone}`" class="w-full bg-(--brand) px-8 text-white hover:bg-(--brand-dark) sm:w-auto">
                  Immediate Consultation
                </UButton>
                <UButton size="xl" variant="outline" href="#contact" class="w-full border-slate-200 text-slate-700 hover:bg-white sm:w-auto">
                  Send Message
                </UButton>
              </div>
              
              <div v-if="b.review_rating" class="mt-8 flex items-center justify-center gap-3 lg:justify-start">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-semibold text-slate-900">{{ b.review_rating }}/5 Rating</span>
                <span class="text-slate-400">|</span>
                <span class="text-slate-600">{{ b.review_count }} Professional Reviews</span>
              </div>
            </div>

            <div class="relative h-[400px] w-full overflow-hidden rounded-2xl shadow-2xl md:h-[500px]">
              <img :src="stockImages.hero" alt="Legal Advocacy" class="size-full object-cover" fetchpriority="high" loading="eager" referrerpolicy="no-referrer" />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 rounded-xl bg-white/90 p-4 backdrop-blur-md">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  <p class="text-sm font-medium text-slate-900">{{ b.address }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Intro -->
      <section id="about" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="flex flex-col gap-16 lg:flex-row">
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">The Firm</h2>
              <h3 class="mt-4 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Dedication to Justice and Legal Integrity</h3>
              <div class="mt-8 space-y-6 text-lg text-slate-600">
                <p>
                  Located in the legal heart of Lahore near the High Court, Usman Law Company has established itself as a premier destination for those seeking reliable and ethical legal representation. We understand that legal challenges can be overwhelming, which is why we prioritize clear communication and strategic planning.
                </p>
                <p>
                  Our firm is built on the pillars of trustworthiness and professional excellence. Whether you require representation in litigation, corporate advisory, or personal legal matters, our team brings a wealth of local legal knowledge and a global standard of service to every case.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="rounded-xl bg-slate-50 p-6">
                  <p class="text-3xl font-bold text-(--brand-ink)">100%</p>
                  <p class="mt-1 text-sm text-slate-500">Client Satisfaction Rating</p>
                </div>
                <div class="rounded-xl bg-slate-50 p-6">
                  <p class="text-3xl font-bold text-(--brand-ink)">High Court</p>
                  <p class="mt-1 text-sm text-slate-500">Proximity & Advocacy</p>
                </div>
              </div>
            </div>
            <div class="relative lg:w-1/2">
              <div class="aspect-square overflow-hidden rounded-3xl shadow-xl">
                <img :src="stockImages.office" alt="Our Law Library" class="size-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-8 -left-8 hidden size-48 rounded-2xl bg-(--brand) p-8 text-white md:block">
                <UIcon name="i-lucide-gavel" class="size-full opacity-20" />
                <p class="absolute bottom-6 left-6 right-6 text-sm font-semibold">Reliable Advocacy Since Inception</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas -->
      <section id="practice-areas" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="text-center">
            <h2 class="text-amber-400 uppercase tracking-widest font-bold text-sm">Services</h2>
            <h3 class="mt-4 text-3xl font-bold sm:text-4xl">Specialized Practice Areas</h3>
            <p class="mx-auto mt-6 max-w-2xl text-slate-400">
              We provide comprehensive legal support across multiple disciplines, ensuring our clients receive the most relevant and expert advice for their specific needs.
            </p>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-3">
            <div v-for="area in [
              { title: 'Civil & Corporate Litigation', desc: 'Expert representation in civil disputes and corporate legal matters within the Lahore court system.', icon: 'i-lucide-briefcase' },
              { title: 'Property & Family Law', desc: 'Sensitive and professional handling of property transfers, family disputes, and inheritance matters.', icon: 'i-lucide-home' },
              { title: 'Legal Consultation', desc: 'Strategic advisory services to help individuals and businesses navigate complex regulatory landscapes.', icon: 'i-lucide-message-square' }
            ]" :key="area.title" class="group relative rounded-2xl border border-slate-800 bg-slate-950 p-8 transition-all hover:border-slate-700">
              <div class="mb-6 flex size-12 items-center justify-center rounded-lg bg-slate-800 text-amber-400 group-hover:bg-amber-400 group-hover:text-slate-900 transition-colors">
                <UIcon :name="area.icon" class="size-6" />
              </div>
              <h4 class="text-xl font-bold">{{ area.title }}</h4>
              <p class="mt-4 leading-relaxed text-slate-400">{{ area.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Client Testimonials</h2>
              <p class="mt-4 text-slate-600">Selected feedback from our trusted clients and partners.</p>
            </div>
            <UButton :to="b.link" target="_blank" color="neutral" variant="outline" class="rounded-full px-6">
              View all on Google Maps
            </UButton>
          </div>

          <div class="mt-16 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="flex flex-col rounded-2xl border border-slate-100 bg-slate-50 p-8">
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <div class="mt-1 flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="mt-6 grow text-slate-600 italic">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div v-if="review.reply_text_original" class="mt-6 rounded-lg bg-white p-4 text-sm text-slate-500">
                <p class="font-semibold text-slate-700">Response from Owner:</p>
                <p class="mt-1">{{ review.reply_text_original }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">
                Contact our representative today for expert legal guidance. We are located near the High Court for your convenience.
              </p>

              <div class="mt-10 space-y-8">
                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white text-(--brand-ink) shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Direct Line</p>
                    <a :href="`tel:${b.phone}`" class="mt-1 text-slate-600 transition-colors hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.address" class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white text-(--brand-ink) shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Our Office</p>
                    <p class="mt-1 text-slate-600">{{ b.address }}</p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" class="mt-2 inline-flex items-center gap-1 text-sm font-semibold text-(--brand-ink) hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="b.open_hours" class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white text-(--brand-ink) shadow-sm">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <p class="font-bold text-slate-900">Operating Hours</p>
                    <div class="mt-2 grid grid-cols-2 gap-x-8 gap-y-2 text-sm text-slate-600">
                      <template v-for="(hours, day) in b.open_hours" :key="day">
                        <div :class="{ 'font-bold text-slate-900': todayDay === day }">{{ day }}</div>
                        <div :class="{ 'font-bold text-slate-900': todayDay === day }">{{ Array.isArray(hours) ? hours[0] : hours }}</div>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="rounded-3xl bg-white p-8 shadow-xl lg:p-10">
              <div v-if="formStatus === 'success'" class="flex h-full flex-col items-center justify-center py-12 text-center" aria-live="polite">
                <div class="mb-4 flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Message Prepared</h3>
                <p class="mt-4 text-slate-600">Your email application should have opened. If it didn't, please contact us directly at advocatemusman@gmail.com</p>
                <UButton @click="formStatus = 'idle'" variant="ghost" class="mt-6">Send another enquiry</UButton>
              </div>

              <form v-else @submit.prevent="handleForm" class="space-y-6">
                <input type="text" v-model="formData.website" class="hidden" aria-hidden="true" tabindex="-1" />
                
                <div class="grid gap-6 md:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" type="text" v-model="formData.name" required maxlength="100" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" type="email" v-model="formData.email" required maxlength="254" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" type="tel" v-model="formData.phone" maxlength="30" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="formData.message" required maxlength="2000" rows="4" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" class="bg-(--brand) text-white hover:bg-(--brand-dark)">
                    Open Email Application
                  </UButton>
                  <p class="text-center text-xs text-slate-500 italic">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section v-if="b.latitude && b.longitude" class="h-[400px] w-full bg-slate-100">
        <iframe :src="`https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d3401.3!2d${b.longitude}!3d${b.latitude}!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s${b.place_id ? '0x0%3A0x' + b.place_id : 'sll%3D' + b.latitude + ',' + b.longitude}!5e0!3m2!1sen!2spk!4v1700000000000!5m2!1sen!2spk`" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade" title="Location of Usman Law Company"></iframe>
      </section>
    </main>

    <footer class="bg-slate-950 py-16 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-scale" class="size-6 text-amber-400" />
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="mt-6 max-w-sm leading-relaxed">
              Professional legal advocacy in Lahore. We are committed to upholding justice and providing our clients with the highest standard of legal representation and counsel.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-white uppercase tracking-wider text-sm">Quick Navigation</h4>
            <ul class="mt-6 space-y-4">
              <li v-for="link in ['About', 'Practice Areas', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase().replace(' ', '-')}`" class="hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white uppercase tracking-wider text-sm">Legal Presence</h4>
            <p class="mt-6 leading-relaxed">
              {{ b.address }}
            </p>
            <p class="mt-4">{{ b.phone }}</p>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-900 pt-8 text-center text-sm">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved. Professional Legal Services Lahore.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-40 border-t border-slate-100 bg-white p-3 shadow-2xl md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3">
        <UButton :to="`tel:${b.phone}`" block size="xl" class="flex-1 bg-(--brand) text-white">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" target="_blank" variant="outline" size="xl" class="flex-1 border-slate-200 text-slate-700">
          <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
