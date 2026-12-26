<script setup lang="ts">
import { onBeforeUnmount, onMounted } from 'vue'
import Navbar from '../components/Navbar.vue'
import HeroSection from '../components/HeroSection.vue'
import ProductsSection from '../components/ProductsSection.vue'
import FeatureSection from '../components/FeatureSection.vue'
import SolutionsSection from '../components/SolutionsSection.vue'
import ProcessSection from '../components/ProcessSection.vue'
import StatsSection from '../components/StatsSection.vue'
import PackagesSection from '../components/PackagesSection.vue'
import ContactSection from '../components/ContactSection.vue'
import FooterSection from '../components/FooterSection.vue'

let revealObserver: IntersectionObserver | undefined

onMounted(() => {
  revealObserver = new IntersectionObserver(
    (entries) => entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
        revealObserver?.unobserve(entry.target)
      }
    }),
    { threshold: 0.12, rootMargin: '0px 0px -40px' },
  )
  document.querySelectorAll('.reveal').forEach((element) => revealObserver?.observe(element))
})

onBeforeUnmount(() => revealObserver?.disconnect())
</script>

<template>
  <Navbar />
  <main>
    <HeroSection />
    <section class="trust-strip" aria-label="Trusted industries">
      <div class="container trust-grid">
        <p>Trusted by homes, retailers &amp; warehouses</p>
        <div class="trust-items">
          <span>Retail Stores</span>
          <span>Condominiums</span>
          <span>Warehouses</span>
          <span>Schools</span>
          <span>Restaurants</span>
        </div>
      </div>
    </section>
    <ProductsSection />
    <FeatureSection />
    <SolutionsSection />
    <ProcessSection />
    <StatsSection />
    <PackagesSection />
    <ContactSection />
  </main>
  <FooterSection />
</template>
