<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`,
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care at ${b.value?.title || 'our clinic'}. ${b.value?.complete_address?.city || 'Karachi'} based dental services with a focus on patient care.`,
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: 'Professional dental care services provided with care and expertise.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helper functions
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => b.value?.title || 'Munsab Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const address = computed(() => b.value?.address || 'Saddar, Karachi')

const navOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl text-(--brand-ink)">{{ businessName }}</span>
        
        <div class="hidden md:flex gap-6">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b.value?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="navOpen = !navOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="navOpen" class="md:hidden border-t p-4 flex flex-col gap-4 bg-white">
        <a href="#about" @click="navOpen = false">About</a>
        <a href="#reviews" @click="navOpen = false">Reviews</a>
        <a href="#contact" @click="navOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 px-4 sm:px-6 bg-(--brand-soft)">
        <div class="max-w-3xl mx-auto text-center">
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tighter mb-6 text-gray-950">{{ businessName }}</h1>
          <p class="text-xl text-gray-600 mb-10 text-balance">Professional and cooperative dental care in the heart of {{ city }}.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8">Book an Appointment</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
          <p class="text-lg text-gray-600 leading-relaxed mb-4">We provide quality dental care with a focus on patient comfort and cooperation. Our team is dedicated to maintaining your oral health with professional service.</p>
        </div>
        <div class="rounded-2xl overflow-hidden shadow-xl">
          <img src="https://images.unsplash.com/photo-1588776814546-1ff5372bf0a7?auto=format&fit=crop&w=800&q=80" alt="Modern dental clinic" class="w-full h-auto" loading="lazy" />
        </div>
      </section>

      <section id="reviews" class="py-20 bg-gray-50 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div v-if="b?.user_reviews?.length" class="space-y-6">
            <div v-for="rev in b.user_reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-sm text-gray-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-gray-700 italic">"{{ rev.text_original || rev.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
          <p class="mb-8 text-gray-600">Have questions? Reach out to us via phone or use the form to send an enquiry directly to our team.</p>
          <div class="space-y-4">
            <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</div>
            <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ address }}</div>
          </div>
        </div>
        
        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border shadow-sm space-y-4">
          <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
          </div>
          <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
          <p v-if="status === 'success'" class="text-sm text-(--brand-ink) mt-4">Your email app should have opened with your message ready.</p>
        </form>
      </section>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500 border-t">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-gray-900">Enquire</UButton>
    </div>
  </div>
</template>
<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
