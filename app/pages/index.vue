<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// SEO
useSeoMeta({
  title: 'Al Ghazi Law Associates | Law firm in Lahore',
  description: 'Al Ghazi Law Associates provides professional legal services in Lahore. Experienced legal support with a commitment to excellence.',
  ogTitle: 'Al Ghazi Law Associates | Law firm in Lahore',
  ogDescription: 'Al Ghazi Law Associates provides professional legal services in Lahore. Experienced legal support with a commitment to excellence.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Al Ghazi Law Associates | Law firm in Lahore',
  twitterDescription: 'Al Ghazi Law Associates provides professional legal services in Lahore. Experienced legal support with a commitment to excellence.'
})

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

// Data
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Helpers
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const businessName = computed(() => b.value?.title || 'Al Ghazi Law Associates')
const addressString = computed(() => {
  const a = b.value?.complete_address
  if (!a) return b.value?.address || 'Lahore, Pakistan'
  return [a.street, a.borough, a.city].filter(Boolean).join(', ')
})

const isMobileMenuOpen = ref(false)

// Contact form state
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@alghazilaw.com'}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    status.value = 'success'
  }, 1000)
}

// Time
const isTodayOpen = ref(false)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  isTodayOpen.value = !!b.value?.open_hours?.[today]
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#top" class="text-2xl font-bold text-gray-900">{{ businessName }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="px-5 py-2.5 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Nav -->
      <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b p-4 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-20 md:py-32 flex flex-col items-center text-center">
        <UBadge color="blue" variant="soft" class="mb-6">Professional Law Services</UBadge>
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight text-gray-900 mb-6 text-balance">
          Dedicated Legal Support in {{ b?.complete_address?.city || 'Lahore' }}
        </h1>
        <p class="text-xl text-gray-600 max-w-2xl mb-10 text-pretty">
          Expert legal counsel tailored to your needs. Trust {{ businessName }} to navigate the complexities of the law with integrity and professional care.
        </p>
        <div class="flex gap-4">
          <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</a>
          <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-gray-100 text-gray-900 rounded-md font-semibold hover:bg-gray-200">Call {{ b?.phone }}</a>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand)">{{ b?.review_rating }}</div>
            <div class="text-sm text-gray-600">Average Rating</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand)">{{ b?.review_count }}+</div>
            <div class="text-sm text-gray-600">Happy Clients</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand)">Legal</div>
            <div class="text-sm text-gray-600">Category</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand)">{{ isTodayOpen ? 'Open' : 'Check Hours' }}</div>
            <div class="text-sm text-gray-600">Today</div>
          </div>
        </div>
      </section>

      <!-- About Content -->
      <section class="max-w-4xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-8">Professional Commitment</h2>
        <div class="prose prose-lg text-gray-600">
          <p class="mb-6">
            {{ businessName }} is a premier law firm based in {{ b?.complete_address?.city || 'Lahore' }}, Pakistan. We specialize in providing comprehensive legal guidance tailored to the unique requirements of our clients. Our practice is built on a foundation of professional integrity, clear communication, and a deep understanding of legal principles.
          </p>
          <p>
            Whether you are navigating civil matters, corporate queries, or seeking expert legal counsel, our associates are equipped to handle your case with the utmost precision. We prioritize our clients' goals, ensuring that every step of the legal process is handled with diligence and attention to detail.
          </p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" class="p-6 border border-gray-200 rounded-xl">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <div class="font-semibold">{{ review.Name }}</div>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-gray-200'" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 italic">"{{ review.text_original || review.Description }}"</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-20 border-t border-gray-100">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Reach Out to Us</h2>
            <p class="text-gray-600 mb-8">
              We are ready to assist you. Contact us via phone or use the form to send an enquiry. Our team will review your message and get back to you as soon as possible.
            </p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b?.phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ addressString }}</span>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="p-8 bg-gray-50 rounded-xl space-y-4">
            <div v-if="status === 'success'" class="p-4 bg-green-50 text-green-800 rounded-md">
              Your email app should have opened. If it did not, please contact us directly.
            </div>
            <template v-else>
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-3 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-3 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
              </div>
              <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" />
              <button type="submit" class="w-full py-3 bg-(--brand) text-white font-semibold rounded-md hover:bg-(--brand-dark)">
                {{ status === 'sending' ? 'Opening Email...' : 'Send Enquiry' }}
              </button>
            </template>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <div class="text-white font-bold text-xl mb-4">{{ businessName }}</div>
        <p class="mb-4">Professional legal services provider in {{ b?.complete_address?.city || 'Lahore' }}.</p>
        <div class="text-sm">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</div>
      </div>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 bg-(--brand) text-white rounded-md font-semibold">
        <UIcon name="i-lucide-phone" /> Call
      </a>
      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" target="_blank" class="flex-1 flex items-center justify-center gap-2 py-3 bg-gray-100 text-gray-900 rounded-md font-semibold">
        <UIcon name="i-lucide-map-pin" /> Directions
      </a>
    </div>
  </div>
</template>

<style>
.prose { max-width: 65ch; }
html { scroll-behavior: smooth; }
</style>
