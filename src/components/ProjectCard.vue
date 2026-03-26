<script setup>
import { ExternalLink, Github, Folder } from 'lucide-vue-next'

defineProps({
  project: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="project-card glass">
    <div class="card-header">
      <div class="icon-box">
        <Folder :size="24" class="folder-icon" />
      </div>
      <div class="card-links">
        <a v-if="project.github && project.github !== '#'" :href="project.github" target="_blank" title="GitHub Source" class="link-icon">
          <Github :size="20" />
        </a>
        <a v-if="project.link && project.link !== '#'" :href="project.link" target="_blank" title="Live Demo" class="link-icon">
          <ExternalLink :size="20" />
        </a>
      </div>
    </div>
    
    <div class="card-body">
      <h3 class="project-title">{{ project.title }}</h3>
      <p class="project-description">{{ project.description }}</p>
    </div>
    
    <div class="card-footer">
      <div class="tech-stack">
        <span v-for="tech in project.tech" :key="tech" class="tech-tag">
          {{ tech }}
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.project-card {
  padding: 32px;
  border-radius: 24px;
  display: flex;
  flex-direction: column;
  height: 100%;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid var(--border);
}

.project-card:hover {
  transform: translateY(-8px);
  border-color: var(--primary);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.icon-box {
  color: var(--primary);
}

.card-links {
  display: flex;
  gap: 16px;
  color: var(--text-secondary);
}

.link-icon {
  transition: all 0.2s ease;
}

.link-icon:hover {
  color: var(--primary);
  transform: scale(1.1);
}

.project-title {
  font-size: 1.5rem;
  margin-bottom: 12px;
  transition: color 0.3s ease;
}

.project-card:hover .project-title {
  color: var(--primary);
}

.project-description {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 24px;
}

.card-footer {
  margin-top: auto;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tech-tag {
  font-family: var(--font-main);
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  opacity: 0.8;
}
</style>
