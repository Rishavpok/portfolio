<script setup>
import portfolioData from '../data/portfolio.json'
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="container footer-content">
      <div class="footer-left">
        <a href="#" class="footer-logo">
          <span class="text-gradient">{{ portfolioData.personal.name.split(' ')[0] }}</span>.
        </a>
        <p class="copyright">
          © {{ currentYear }} {{ portfolioData.personal.name }}. Built with Vue.js
        </p>
      </div>
      
      <div class="footer-right">
        <p class="footer-tagline">Crafting digital experiences with passion and precision.</p>
        <div class="footer-links">
          <a href="#about" class="footer-link">About</a>
          <a href="#projects" class="footer-link">Projects</a>
          <a href="#contact" class="footer-link">Contact</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 60px 0;
  border-top: 1px solid var(--border);
  background-color: var(--bg-primary);
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 40px;
}

.footer-logo {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 800;
  margin-bottom: 12px;
  display: block;
}

.copyright {
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.footer-right {
  text-align: right;
}

.footer-tagline {
  font-weight: 500;
  margin-bottom: 20px;
  color: var(--text-primary);
}

.footer-links {
  display: flex;
  justify-content: flex-end;
  gap: 24px;
}

.footer-link {
  color: var(--text-secondary);
  font-size: 0.95rem;
  font-weight: 500;
  transition: color 0.2s ease;
}

.footer-link:hover {
  color: var(--primary);
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    text-align: center;
    align-items: center;
  }
  
  .footer-right {
    text-align: center;
  }
  
  .footer-links {
    justify-content: center;
  }
}
</style>
