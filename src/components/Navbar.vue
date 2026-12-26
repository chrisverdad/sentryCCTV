<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const menuOpen = ref(false)
const activeSection = ref('top')

const links = [
  { label: 'Cameras', id: 'products' },
  { label: 'Solutions', id: 'solutions' },
  { label: 'Installation', id: 'process' },
  { label: 'Packages', id: 'plans' },
  { label: 'Contact', id: 'quote' },
]

const closeMenu = () => {
  menuOpen.value = false
}

let observer: IntersectionObserver | undefined

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      const visible = entries
        .filter((entry) => entry.isIntersecting)
        .sort((a, b) => b.intersectionRatio - a.intersectionRatio)[0]
      if (visible?.target.id) activeSection.value = visible.target.id
    },
    { rootMargin: '-35% 0px -55%', threshold: [0.05, 0.25, 0.5] },
  )

  links.forEach(({ id }) => {
    const section = document.getElementById(id)
    if (section) observer?.observe(section)
  })
})

onBeforeUnmount(() => observer?.disconnect())
</script>

<template>
  <header class="navbar" :class="{ 'menu-open': menuOpen }">
    <a class="brand" href="#top" aria-label="SentryPro home" @click="closeMenu">
      <span class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 24 24"><path d="M7 7h10v7H10l-3 3V7Z"/><path d="M10 10h4v2h-4z" class="brand-cut"/></svg>
      </span>
      <span>SentryPro</span>
    </a>

    <button
      class="menu-toggle"
      type="button"
      :aria-expanded="menuOpen"
      aria-controls="primary-navigation"
      aria-label="Toggle navigation"
      @click="menuOpen = !menuOpen"
    >
      <span></span><span></span>
    </button>

    <nav id="primary-navigation" class="nav-links" aria-label="Primary navigation">
      <a
        v-for="link in links"
        :key="link.id"
        :href="`#${link.id}`"
        :class="{ active: activeSection === link.id }"
        @click="closeMenu"
      >{{ link.label }}</a>
    </nav>

    <a class="nav-cta" href="#quote" @click="closeMenu">Get a Free Quote</a>
  </header>
</template>
