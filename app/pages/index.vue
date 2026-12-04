<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: "Imperial Marquee",
  category: "Event venue",
  address: "NUST Exam Hall, Off Kashmir Highway, opp. Gate No.1, H-13, Islamabad, Pakistan",
  phone: "+92 332 8508768",
  rating: 4.3,
  review_count: 1274,
  reviews_per_rating: { "1": 57, "2": 32, "3": 143, "4": 313, "5": 729 },
  hours: {
    Friday: ["9 AM–10 PM"],
    Monday: ["9 AM–10 PM"],
    Saturday: ["9 AM–10 PM"],
    Sunday: ["9 AM–10 PM"],
    Thursday: ["9 AM–10 PM"],
    Tuesday: ["9 AM–10 PM"],
    Wednesday: ["9 AM–10 PM"]
  },
  reviews: [
    { name: "Arslan Akhtar", rating: 5, date: "July 2023", text: "I recently attended a wedding held at a marvelous marquee... The catering service provided an outstanding culinary experience... The marquee's lighting arrangement was simply breathtaking." },
    { name: "Daniyal Khan", rating: 5, date: "March 2020", text: "Best Marquee in town. With good lighting and sitting setup... Whealchair facility is available here." },
    { name: "Kamran Iqbal", rating: 4, date: "July 2018", text: "Good experience, the management n staff was good. Food was good, home made type not with the degi vibe or spicy." },
    { name: "Jamshaid Ali", rating: 4, date: "January 2022", text: "Good food quality and marquee is also very good. Huge parking space with clean washrooms and namaz space." }
  ],
  coords: { lat: 33.6444446, lng: 72.9793136 },
  attributes: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot", "Wheelchair accessible restroom"]
}

const theme = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const today = ref<string | null>(null)
onMounted(() => {
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Host your special event at ${business.title}. An event venue in H-13, Islamabad with a 4.3 rating from 1274 Google reviews. Featuring ample parking and accessibility.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900" :style="theme">
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold tracking-tight">{{ business.title }}</div>
        
        <div class="hidden md:flex items-center gap-6 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="rounded-full bg-(--brand) px-5 py-2 text-white hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden border-t p-4 flex flex-col gap-4 bg-stone-50">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <section class="relative px-4 py-20 md:py-32">
        <div class="mx-auto max-w-7xl">
          <h1 class="text-5xl md:text-7xl font-serif text-stone-950 mb-6">{{ business.title }}</h1>
          <p class="text-xl md:text-2xl text-stone-600 max-w-2xl mb-8">Professional event venue in Islamabad, offering spacious facilities for weddings and celebrations with a focus on accessibility and convenience.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="rounded-full bg-(--brand) px-8 py-3 text-white font-semibold hover:bg-(--brand-dark)">Call {{ business.phone }}</a>
            <a href="#contact" class="rounded-full border border-stone-300 px-8 py-3 font-semibold hover:bg-stone-100">Get Directions</a>
          </div>
          <div class="mt-8 flex items-center gap-2 text-sm text-stone-500">
            <UIcon name="i-lucide-star" class="text-(--brand)" />
            <span class="font-bold text-stone-900">{{ business.rating }}</span>
            <span>·</span>
            <span>{{ business.review_count }} Google reviews</span>
          </div>
        </div>
      </section>

      <section id="about" class="px-4 py-16 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-serif mb-6">About our venue</h2>
            <p class="text-lg text-stone-700 mb-6 leading-relaxed">Located at NUST Exam Hall, off Kashmir Highway, our marquee serves as a premier destination for events in Islamabad. We are dedicated to providing a comfortable and accessible environment for all our guests.</p>
            <ul class="space-y-2">
              <li v-for="attr in business.attributes" :key="attr" class="flex items-center gap-2">
                <UIcon name="i-lucide-check" class="text-(--brand)" />
                {{ attr }}
              </li>
            </ul>
          </div>
          <div class="bg-stone-200 aspect-video rounded-xl flex items-center justify-center text-stone-500">Venue Image</div>
        </div>
      </section>

      <section id="reviews" class="px-4 py-16">
        <div class="mx-auto max-w-7xl">
          <h2 class="text-3xl font-serif mb-12">Selected reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in business.reviews" :key="review.name" class="p-6 border border-stone-200 rounded-lg">
              <div class="flex items-center gap-4 mb-4">
                <div class="size-10 rounded-full bg-stone-200 flex items-center justify-center font-bold">{{ review.name[0] }}</div>
                <div>
                  <div class="font-bold">{{ review.name }}</div>
                  <div class="text-xs text-stone-500">{{ review.date }}</div>
                </div>
              </div>
              <p class="text-stone-700 leading-relaxed">{{ review.text }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="px-4 py-16 border-t border-stone-200">
        <div class="mx-auto max-w-7xl grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-serif mb-8">Visit us</h2>
            <address class="not-italic text-stone-700 space-y-4">
              <p>{{ business.address }}</p>
              <p>{{ business.phone }}</p>
              <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.coords.lat},${business.coords.lng}`" target="_blank" rel="noopener noreferrer" class="inline-block text-(--brand) font-semibold underline">Get directions on Google Maps</a>
            </address>
          </div>
          <div class="aspect-video w-full">
            <iframe 
              width="100%" height="100%" frameborder="0" style="border:0" 
              :src="`https://www.google.com/maps?q=${business.coords.lat},${business.coords.lng}&output=embed`" 
              allowfullscreen loading="lazy" :title="`Map showing ${business.title}`">
            </iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 py-12 px-4 text-center text-stone-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
