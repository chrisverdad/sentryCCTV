<script setup lang="ts">
const solutions = [
  {
    title: 'Home & Condo',
    description: 'Front door, driveway and garden coverage with doorbell cameras and phone alerts, discreet enough to suit your home.',
  },
  {
    title: 'Shops & Restaurants',
    description: 'Watch the till, the floor and the stockroom. Wide-angle dome cameras with POS-linked footage for disputes.',
  },
  {
    title: 'Warehouses & Factories',
    description: 'Long-range bullet and PTZ cameras that cover yards, gates and loading bays, day and night.',
  },
]
</script>

<template>
  <section id="solutions" class="section solutions-section">
    <div class="container">
      <header class="solutions-heading reveal">
        <div>
          <p class="eyebrow eyebrow-dark">Solutions</p>
          <h2>Built For Your Space.</h2>
        </div>
        <p>Different places have different risks. Each setup is planned around yours.</p>
      </header>
      <div class="solution-grid">
        <article v-for="solution in solutions" :key="solution.title" class="solution-card reveal">
          <h3>{{ solution.title }}</h3>
          <p>{{ solution.description }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
