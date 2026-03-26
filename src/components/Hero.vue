<script setup>
import { onMounted, ref } from 'vue'
import gsap from 'gsap'
import { ArrowRight, Github, Linkedin, Mail } from 'lucide-vue-next'
import portfolioData from '../data/portfolio.json'

const heroTitle = ref(null)
const heroSub = ref(null)
const heroAction = ref(null)

onMounted(() => {
  const tl = gsap.timeline({ defaults: { ease: 'power3.out' } })
  
  tl.from('.hero-content > *', {
    y: 50,
    opacity: 0,
    duration: 1,
    stagger: 0.2
  })
})
</script>

<template>
  <section id="hero" class="hero">
    <div class="container">
      <div class="hero-content">
        <span class="badge">Available for Remote Opportunities</span>
        <h1 ref="heroTitle" class="hero-title">
          Hi, I'm <span class="text-gradient">{{ portfolioData.personal.name }}</span>
        </h1>
        <p ref="heroSub" class="hero-subtitle">
          A <span class="highlight">{{ portfolioData.personal.title }}</span> passionately crafting 
          high-performance web and mobile experiences.
        </p>
        <div ref="heroAction" class="hero-actions">
          <a href="#projects" class="btn btn-primary">
            View My Projects
            <ArrowRight :size="18" />
          </a>
          <div class="social-links">
            <a :href="portfolioData.personal.github" target="_blank" class="social-link" title="GitHub">
              <Github :size="24" />
            </a>
            <a :href="portfolioData.personal.linkedin" target="_blank" class="social-link" title="LinkedIn">
              <Linkedin :size="24" />
            </a>
            <a :href="'mailto:' + portfolioData.personal.email" class="social-link" title="Email">
              <Mail :size="24" />
            </a>
          </div>
        </div>
      </div>
    </div>
    
    <div class="hero-bg">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding-top: 80px;
}

.hero-content {
  position: relative;
  z-index: 10;
  max-width: 800px;
}

.badge {
  display: inline-block;
  padding: 6px 16px;
  background-color: var(--primary);
  color: white;
  border-radius: 100px;
  font-size: 0.875rem;
  font-weight: 600;
  margin-bottom: 24px;
}

.hero-title {
  font-size: clamp(3rem, 8vw, 5rem);
  margin-bottom: 1.5rem;
  letter-spacing: -2px;
}

.hero-subtitle {
  font-size: clamp(1.1rem, 3vw, 1.5rem);
  color: var(--text-secondary);
  margin-bottom: 2.5rem;
  max-width: 600px;
}

.highlight {
  color: var(--text-primary);
  font-weight: 600;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 32px;
  flex-wrap: wrap;
}

.social-links {
  display: flex;
  gap: 20px;
}

.social-link {
  color: var(--text-secondary);
  transition: all 0.3s ease;
}

.social-link:hover {
  color: var(--primary);
  transform: translateY(-3px);
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.blob {
  position: absolute;
  filter: blur(80px);
  opacity: 0.15;
  border-radius: 50%;
  background: var(--primary);
}

.blob-1 {
  width: 500px;
  height: 500px;
  top: -100px;
  right: -100px;
  background: var(--primary);
}

.blob-2 {
  width: 400px;
  height: 400px;
  bottom: -50px;
  left: -50px;
  background: var(--accent);
}

@media (max-width: 768px) {
  .hero-actions {
    gap: 24px;
  }
}
</style>
