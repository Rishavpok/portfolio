<script setup>
import ProjectCard from './ProjectCard.vue'
import portfolioData from '../data/portfolio.json'
</script>

<template>
  <section id="projects" class="projects">
    <div class="container">
      <h2 class="section-title">Selected Projects</h2>
      <p class="section-subtitle">A collection of web applications and mobile experiences I've built or led.</p>
      
      <div class="projects-grid">
        <ProjectCard 
          v-for="(project, index) in portfolioData.projects" 
          :key="index" 
          :project="project" 
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.section-subtitle {
  text-align: center;
  color: var(--text-secondary);
  font-size: 1.125rem;
  margin-bottom: 4rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 32px;
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
