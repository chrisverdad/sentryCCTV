<script setup lang="ts">
import { computed, ref } from 'vue'

type ProductCategory = 'All' | 'Indoor' | 'Outdoor' | 'Wireless' | 'Recorders'

const activeCategory = ref<ProductCategory>('All')

const products = [
  { name: 'Dome Camera', category: 'Indoor', label: 'Indoor · Discreet', description: 'Low-profile and tamper-resistant. Ideal for shops, offices and hallways.', features: ['4MP Full HD', '20m night vision', 'Vandal-resistant'], price: '₱2,490', image: 'https://images.pexels.com/photos/7508684/pexels-photo-7508684.jpeg' },
  { name: 'Bullet Camera', category: 'Outdoor', label: 'Outdoor · Long range', description: 'Weatherproof and highly visible, a strong deterrent for gates and perimeters.', features: ['IP67 weatherproof', '30m night vision', 'Colour night mode'], price: '₱2,990', image: 'https://images.pexels.com/photos/18124167/pexels-photo-18124167.jpeg' },
  { name: 'PTZ Camera', category: 'Outdoor', label: 'Pan · Tilt · Zoom', description: 'Cover a whole yard or lot with one camera. Auto-tracking follows movement.', features: ['4K, 25× zoom', 'Auto-tracking', '360° rotation'], price: '₱14,900', image: 'https://images.pexels.com/photos/96612/pexels-photo-96612.jpeg' },
  { name: 'Wireless Wi-Fi Camera', category: 'Wireless', label: 'Plug & play', description: 'No cabling needed. Perfect for homes, rentals and quick setups.', features: ['2-way audio', 'Phone alerts', 'Micro-SD or cloud'], price: '₱1,690', image: 'https://images.pexels.com/photos/24783389/pexels-photo-24783389.jpeg' },
  { name: 'Solar 4G Camera', category: 'Wireless', label: 'Off-grid', description: 'Works without power or Wi-Fi: farms, construction sites and remote lots.', features: ['Solar powered', '4G SIM ready', 'Person detection'], price: '₱7,490', image: 'https://images.pexels.com/photos/37591155/pexels-photo-37591155.jpeg' },
  { name: 'DVR / NVR Recorders', category: 'Recorders', label: '4 · 8 · 16 · 32 channel', description: 'The brain of your system. Reliable storage with secure remote playback.', features: ['Up to 16TB', 'H.265+ compression', 'Smart search'], price: '₱4,900', image: 'https://images.pexels.com/photos/30576172/pexels-photo-30576172.jpeg' },
  { name: 'Doorbell Camera', category: 'Indoor', label: 'Front door', description: 'See and talk to visitors from anywhere and get alerts when someone arrives.', features: ['HD video', '2-way talk', 'Chime included'], price: '₱3,290', image: 'https://images.pexels.com/photos/17104555/pexels-photo-17104555.jpeg' },
  { name: 'Dahua / Hikvision Kits', category: 'Recorders', label: 'Complete kits', description: 'Cameras, recorder, disk and cables in one box. Add installation if you like.', features: ['4 or 8 camera kits', 'Pre-configured', 'Free installation advice'], price: '₱9,900', image: 'https://images.pexels.com/photos/5966513/pexels-photo-5966513.jpeg' },
]

const categories: ProductCategory[] = ['All', 'Indoor', 'Outdoor', 'Wireless', 'Recorders']
const filteredProducts = computed(() =>
  activeCategory.value === 'All'
    ? products
    : products.filter((product) => product.category === activeCategory.value),
)
</script>

<template>
  <section id="products" class="section products-section">
    <div class="container">
      <header class="section-heading reveal">
        <div>
          <p class="eyebrow eyebrow-dark">Our Cameras</p>
          <h2>Every Kind of CCTV,<br />One Trusted Supplier.</h2>
        </div>
        <p>Choose by where it goes and what it needs to see. Not sure? We'll recommend the right mix after a free site survey.</p>
      </header>

      <div class="product-filters reveal" role="tablist" aria-label="Filter cameras">
        <button
          v-for="category in categories"
          :key="category"
          type="button"
          role="tab"
          :aria-selected="activeCategory === category"
          :class="{ active: activeCategory === category }"
          @click="activeCategory = category"
        >{{ category }}</button>
      </div>

      <div class="product-grid">
        <article v-for="(product, index) in filteredProducts" :key="product.name" class="product-card reveal" :style="{ '--delay': `${index * 55}ms` }">
          <div class="product-image">
            <img :src="product.image" :alt="product.name" loading="lazy" />
          </div>
          <div class="product-content">
            <p class="product-label">{{ product.label }}</p>
            <h3>{{ product.name }}</h3>
            <p>{{ product.description }}</p>
            <ul>
              <li v-for="feature in product.features" :key="feature">✓ {{ feature }}</li>
            </ul>
            <div class="product-footer">
              <strong>from {{ product.price }}</strong>
              <a href="#quote">Inquire <span>→</span></a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
