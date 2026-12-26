<script setup lang="ts">
import { reactive, ref } from 'vue'

const submitted = ref(false)
const form = reactive({
  name: '',
  phone: '',
  email: '',
  package: 'Home Starter',
  location: '',
})

const submitForm = () => {
  submitted.value = true
}
</script>

<template>
  <section id="quote" class="contact-section">
    <div class="container contact-grid">
      <aside class="testimonial reveal">
        <p class="eyebrow eyebrow-dark">Testimonials</p>
        <div class="stars" aria-label="5 out of 5 stars">★★★★★</div>
        <blockquote>“They surveyed our shop on Monday and had eight cameras running by Wednesday. I can see the whole store from my phone — and the footage helped us resolve a dispute within minutes.”</blockquote>
        <div class="reviewer">
          <span>MR</span>
          <div><strong>Maria Reyes</strong><small>Owner, neighbourhood grocery</small></div>
        </div>
      </aside>

      <div class="quote-card reveal">
        <h2>Get Your Free Quote.</h2>
        <p>Tell us about your space. We'll reply within one business day.</p>
        <form v-if="!submitted" @submit.prevent="submitForm">
          <label>
            <span>Full name</span>
            <input v-model="form.name" type="text" name="name" placeholder="Full name" required />
          </label>
          <label>
            <span>Phone number</span>
            <input v-model="form.phone" type="tel" name="phone" placeholder="Phone number" required />
          </label>
          <label>
            <span>Email</span>
            <input v-model="form.email" type="email" name="email" placeholder="Email" required />
          </label>
          <label>
            <span>Package</span>
            <select v-model="form.package" name="package">
              <option>Home Starter</option>
              <option>Business Pro</option>
              <option>Enterprise</option>
              <option>Single camera / spare parts</option>
              <option>Repair or maintenance</option>
            </select>
          </label>
          <label class="full-field">
            <span>Where will the cameras go?</span>
            <textarea v-model="form.location" name="location" placeholder="Where will the cameras go?" rows="3" required></textarea>
          </label>
          <button class="button button-primary full-field" type="submit">Request Free Survey <span>→</span></button>
        </form>
        <div v-else class="form-success" role="status">
          <strong>Thank you, {{ form.name }}.</strong>
          <p>Your request is ready. We’ll contact you within one business day.</p>
        </div>
      </div>
    </div>
  </section>
</template>
