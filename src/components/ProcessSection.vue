<script setup lang="ts">
const steps = [
  ['STEP 1', 'Free Survey', 'We visit, map blind spots and plan camera positions.'],
  ['STEP 2', 'Clear Quote', 'Itemised pricing for cameras, cabling and labour.'],
  ['STEP 3', 'Installation', 'Neat, concealed cabling by certified technicians.'],
  ['STEP 4', 'Setup & Training', 'Phone app, alerts and user accounts configured.'],
  ['STEP 5', 'Ongoing Support', 'Maintenance visits and fast repair when needed.'],
]
</script>

<template>
  <section id="process" class="process-section">
    <div class="container">
      <div class="process-heading reveal">
        <p class="eyebrow">Our Installation Service</p>
        <h2>From Survey To Live Feed<br />In Five Steps.</h2>
      </div>
      <div class="process-grid">
        <article v-for="(step, index) in steps" :key="step[1]" class="process-step reveal" :style="{ '--delay': `${index * 70}ms` }">
          <span>{{ step[0] }}</span>
          <h3>{{ step[1] }}</h3>
          <p>{{ step[2] }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
