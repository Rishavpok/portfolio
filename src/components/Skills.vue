<script setup>
import { 
  Code2, 
  Smartphone, 
  Database, 
  Wrench, 
  Layout, 
  CheckCircle2 
} from 'lucide-vue-next'
import portfolioData from '../data/portfolio.json'

const skillCategories = [
  {
    name: 'Frontend Development',
    icon: Layout,
    skills: portfolioData.skills.frontend
  },
  {
    name: 'Mobile Development',
    icon: Smartphone,
    skills: portfolioData.skills.mobile
  },
  {
    name: 'Backend & Database',
    icon: Database,
    skills: portfolioData.skills.backend.concat(portfolioData.skills.database)
  },
  {
    name: 'Tools & Practices',
    icon: Wrench,
    skills: portfolioData.skills.tools
  }
]
</script>

<template>
  <section id="skills" class="skills bg-alt">
    <div class="container">
      <h2 class="section-title">Technical Expertise</h2>
      
      <div class="skills-grid">
        <div v-for="category in skillCategories" :key="category.name" class="skill-card glass">
          <div class="category-header">
            <component :is="category.icon" class="category-icon" :size="32" />
            <h3>{{ category.name }}</h3>
          </div>
          <div class="skills-list">
            <div v-for="skill in category.skills" :key="skill" class="skill-tag">
              <CheckCircle2 :size="14" class="check-icon" />
              {{ skill }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bg-alt {
  background-color: var(--bg-secondary);
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}

.skill-card {
  padding: 32px;
  border-radius: 20px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--card-shadow);
}

.category-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 24px;
}

.category-icon {
  color: var(--primary);
  background: rgba(79, 70, 229, 0.1);
  padding: 8px;
  border-radius: 12px;
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-tag {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 14px;
  background-color: var(--bg-primary);
  border: 1px solid var(--border);
  border-radius: 100px;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-secondary);
  transition: all 0.2s ease;
}

.skill-tag:hover {
  border-color: var(--primary);
  color: var(--primary);
  background-color: rgba(79, 70, 229, 0.05);
}

.check-icon {
  color: var(--accent);
}
</style>
