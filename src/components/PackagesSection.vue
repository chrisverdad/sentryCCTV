<script setup lang="ts">
const packages = [
  {
    name: 'Home Starter',
    price: '₱12,900 installed',
    description: 'For apartments and small homes.',
    features: ['4 × 2MP bullet cameras', '4-channel DVR + 1TB disk', 'Phone app viewing', '1-year warranty'],
  },
  {
    name: 'Business Pro',
    price: '₱34,900 installed',
    description: 'Best for shops, offices and restaurants.',
    features: ['8 × 4MP dome & bullet cameras', '8-channel NVR + 4TB disk', 'Smart person/vehicle alerts', '2-year warranty + quarterly check-up'],
  },
  {
    name: 'Enterprise',
    price: 'Custom',
    description: 'For warehouses, campuses and multi-site.',
    features: ['16+ cameras incl. 4K & PTZ', 'Central monitoring & storage', 'Dedicated account manager', 'On-site maintenance contract'],
  },
]
</script>

<template>
  <section id="plans" class="section packages-section">
    <div class="container">
      <header class="packages-heading reveal">
        <p class="eyebrow eyebrow-dark">Packages</p>
        <h2>Ready-To-Install Bundles.</h2>
      </header>
      <div class="package-grid">
        <article v-for="item in packages" :key="item.name" class="package-card reveal">
          <h3>{{ item.name }}</h3>
          <p class="package-price">{{ item.price }}</p>
          <p class="package-description">{{ item.description }}</p>
          <ul>
            <li v-for="feature in item.features" :key="feature">✓ {{ feature }}</li>
          </ul>
          <a class="button package-button" href="#quote">{{ item.name === 'Enterprise' ? 'Talk to Sales' : `Choose ${item.name.replace('Home ', '').replace('Business ', '')}` }}</a>
        </article>
      </div>
      <p class="sample-note">Sample pricing for demonstration. Final prices depend on site survey.</p>
    </div>
  </section>
</template>
