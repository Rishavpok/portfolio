<script setup>
import { onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  // Reveal animations on scroll
  const sections = document.querySelectorAll('section')
  sections.forEach((section) => {
    gsap.from(section.querySelectorAll('.section-title, .section-subtitle, .about-grid, .skills-grid, .projects-grid, .contact-grid'), {
      scrollTrigger: {
        trigger: section,
        start: 'top 80%',
        toggleActions: 'play none none none'
      },
      y: 50,
      opacity: 0,
      duration: 1,
      stagger: 0.2,
      ease: 'power3.out'
    })
  })
})
</script>

<template>
  <div class="app-wrapper">
    <Navbar />
    <main>
      <Hero />
      <About />
      <Skills />
      <Projects />
      <Contact />
    </main>
    <Footer />
  </div>
</template>

<style>
.app-wrapper {
  overflow-x: hidden;
  width: 100%;
}

main {
  width: 100%;
}
</style>
