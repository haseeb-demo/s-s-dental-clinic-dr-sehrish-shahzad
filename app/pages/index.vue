<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'S.S Dental Clinic'} | Dentist in Shah Faisal Town`
})

useSeoMeta({
  title: `${b.value?.title || 'S.S Dental Clinic'} | Dentist in Shah Faisal Town`,
  description: 'Professional dental care services by Dr Sehrish Shahzad in Shah Faisal Town. Expert dental treatments for your smile.',
  ogTitle: b.value?.title || 'S.S Dental Clinic',
  ogDescription: 'Professional dental care services by Dr Sehrish Shahzad in Shah Faisal Town.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helper functions
const cleanString = (value: unknown): string => (typeof value === 'string' ? value.trim() : '')
const safeNumber = (value: unknown) => (typeof value === 'number' ? value : null)

// State
const mobileMenuOpen = ref(false)
const todayDayName = ref<string>('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()]
})

const businessName = computed(() => b.value?.title || 'S.S Dental Clinic')

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // Honeypot
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@ssdental.com'}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name)}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand)">{{ businessName }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand)">About</a>
          <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Hours</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-4 py-2 rounded-lg text-sm font-semibold hover:bg-(--brand-dark)">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Nav -->
    <div v-if="mobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white pt-24 px-6 space-y-6">
      <a href="#about" @click="mobileMenuOpen = false" class="block text-xl font-medium">About</a>
      <a href="#hours" @click="mobileMenuOpen = false" class="block text-xl font-medium">Hours</a>
      <a href="#contact" @click="mobileMenuOpen = false" class="block text-xl font-medium">Contact</a>
    </div>

    <!-- Hero -->
    <section id="hero" class="py-20 bg-(--brand-soft)">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 text-center">
        <h1 class="text-4xl sm:text-6xl font-extrabold text-gray-900 tracking-tight text-balance">{{ businessName }}</h1>
        <p class="mt-6 text-xl text-gray-600 max-w-2xl mx-auto">Providing high-quality dental care in a comfortable and professional environment.</p>
        <div class="mt-10 flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-lg font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="bg-white text-(--brand) px-8 py-3 rounded-lg font-semibold border border-(--brand) hover:bg-(--brand-soft)">Call Now</a>
        </div>
      </div>
    </section>

    <!-- Hours & Location -->
    <section id="hours" class="py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-8">Clinic Hours</h2>
          <div class="space-y-4">
            <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between border-b pb-2" :class="day === todayDayName ? 'text-(--brand) font-bold' : ''">
              <span>{{ day }}</span>
              <span>{{ hours.join(', ') }}</span>
            </div>
          </div>
        </div>
        <div>
          <h2 class="text-3xl font-bold mb-8">Location</h2>
          <p class="text-gray-600 mb-6">{{ b?.address }}</p>
          <a :href="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" target="_blank" rel="noopener noreferrer" class="text-(--brand) font-semibold flex items-center gap-2">
            Get Directions <UIcon name="i-lucide-external-link" />
          </a>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-20 bg-gray-50">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Patient Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-gray-200'" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 italic">"{{ review.text_original }}"</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="py-20">
      <div class="mx-auto max-w-3xl px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-8 text-center">Get in Touch</h2>
        <form @submit.prevent="submitForm" class="space-y-6 bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
          <input type="text" name="website" class="hidden" tabindex="-1" v-model="contactForm.website" aria-hidden="true" />
          
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input required v-model="contactForm.name" type="text" class="w-full border rounded-lg p-3 focus:ring-2 focus:ring-(--brand) outline-hidden" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input required v-model="contactForm.email" type="email" class="w-full border rounded-lg p-3 focus:ring-2 focus:ring-(--brand) outline-hidden" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea required v-model="contactForm.message" rows="4" class="w-full border rounded-lg p-3 focus:ring-2 focus:ring-(--brand) outline-hidden"></textarea>
          </div>
          <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
          <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
          <p v-if="formStatus === 'success'" class="text-sm text-green-600 text-center">Your email app should have opened.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-gray-900 text-white">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 text-center">
        <p class="font-bold text-lg mb-2">{{ businessName }}</p>
        <p class="text-gray-400 text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-4 text-(--brand) font-semibold border-r">Call</a>
      <a :href="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" class="flex-1 text-center py-4 text-(--brand) font-semibold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
