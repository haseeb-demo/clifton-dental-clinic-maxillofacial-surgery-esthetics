<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Emergency Dental Service in Karachi`
})

useSeoMeta({
  description: 'Clifton Dental Clinic & Maxillofacial Surgery Esthetics provides professional dental care and oral surgery in Karachi. Expert treatment in a comfortable environment.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Karachi`,
  ogDescription: 'Professional dental care and maxillofacial surgery services in DHA Phase 7, Karachi.',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    telephone: b.value?.phone,
    address: b.value?.complete_address?.street,
    geo: { latitude: b.value?.latitude, longitude: b.value?.longitude }
  })
])

// Helpers
function cleanString(val: unknown) {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

// UI State
const mobileMenuOpen = ref(false)
const isMounted = ref(false)
onMounted(() => { isMounted.value = true })
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border rounded">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink) tracking-tight">{{ b?.title?.split('&')[0] || 'Clifton Dental' }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        </div>

        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2" aria-label="Menu" :aria-expanded="mobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden absolute w-full bg-white border-b border-gray-100 p-4 flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-16 sm:py-24 text-center">
        <h1 class="text-4xl sm:text-6xl font-bold text-gray-900 mb-6 text-balance">Professional Dental Care & Oral Surgery</h1>
        <p class="text-lg sm:text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Expert maxillofacial surgery and emergency dental services in DHA Phase 7, Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
          <UButton to="#contact" size="xl" variant="outline">Enquire Online</UButton>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg text-gray-700 leading-relaxed">
            Led by experienced oral and maxillofacial surgeons, our clinic is dedicated to providing correct diagnosis and top-quality dental care. 
            We maintain a professional, clean, and comfortable environment for all our patients in Karachi.
          </p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-10 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="p-6 border border-gray-100 rounded-2xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ review.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm line-clamp-4">{{ review.Description || review.text_original }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-gray-50">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-10">Contact Us</h2>
          <div class="bg-white p-8 rounded-2xl shadow-sm">
            <p class="mb-6">This form opens your email app with your message ready to send.</p>
            <form @submit.prevent class="grid gap-6">
              <div>
                <label for="name" class="block text-sm font-medium mb-1">Name</label>
                <input id="name" type="text" required class="w-full p-3 border rounded-md" />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium mb-1">Email</label>
                <input id="email" type="email" required class="w-full p-3 border rounded-md" />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea id="message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
              </div>
              <input type="hidden" name="website" tabindex="-1" autocomplete="off" />
              <UButton type="submit" size="lg" class="bg-(--brand) w-full">Prepare Email</UButton>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-10 text-center border-t border-gray-100 text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
      <p class="mt-2">{{ b?.complete_address?.city || 'Karachi' }}</p>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton :to="b?.link" target="_blank" variant="outline" class="flex-1">Directions</UButton>
    </div>
  </div>
</template>
