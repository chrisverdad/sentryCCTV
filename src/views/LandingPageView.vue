<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()

const goToHome = () => {
  router.push('/home')
}
</script>

<template>
  <section class="landing-page" aria-label="SentryPro welcome">
    <video
      class="landing-video"
      autoplay
      muted
      loop
      playsinline
      preload="auto"
      aria-hidden="true"
    >
      <source src="/img/videp.mp4" type="video/mp4" />
    </video>
    <div class="landing-overlay" aria-hidden="true"></div>

    <div class="container landing-grid">
      <div class="landing-copy">
        <p class="landing-brand">SENTRYPRO</p>
        <h1>Your Security.<br /><span>Our Priority.</span></h1>
        <p class="landing-description">
          Protect what matters most with reliable CCTV surveillance and intelligent security solutions.
          Discover a smarter approach to safety, monitoring, and complete peace of mind.
        </p>
        <button class="landing-cta" type="button" @click="goToHome">
          GET STARTED
          <span aria-hidden="true">→</span>
        </button>
      </div>

     
    </div>
  </section>
</template>
