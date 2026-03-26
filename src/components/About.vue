<script setup>
import { GraduationCap, Briefcase, MapPin } from 'lucide-vue-next'
import portfolioData from '../data/portfolio.json'
</script>

<template>
  <section id="about" class="about">
    <div class="container">
      <h2 class="section-title">About Me</h2>
      
      <div class="about-grid">
        <div class="about-content">
          <p class="summary">
            {{ portfolioData.personal.summary }}
          </p>
          
          <div class="info-list">
            <div class="info-item">
              <MapPin :size="20" class="icon" />
              <span>Based in {{ portfolioData.personal.location }}</span>
            </div>
            <div class="info-item">
              <Briefcase :size="20" class="icon" />
              <span>{{ portfolioData.personal.title }} at {{ portfolioData.experience[0].company }}</span>
            </div>
            <div class="info-item">
              <GraduationCap :size="20" class="icon" />
              <span>{{ portfolioData.education.degree }}</span>
            </div>
          </div>
        </div>

        <div class="experience-timeline">
          <h3 class="subtitle">Experience</h3>
          <div class="timeline">
            <div v-for="(exp, index) in portfolioData.experience" :key="index" class="timeline-item">
              <div class="timeline-dot"></div>
              <div class="timeline-content glass">
                <span class="period">{{ exp.period }}</span>
                <h4 class="role">{{ exp.role }}</h4>
                <p class="company">{{ exp.company }} | {{ exp.location }}</p>
                <ul class="highlights">
                  <li v-for="(highlight, hIndex) in exp.highlights" :key="hIndex">
                    {{ highlight }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 60px;
  align-items: start;
}

.summary {
  font-size: 1.125rem;
  color: var(--text-secondary);
  margin-bottom: 2rem;
  line-height: 1.8;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--text-primary);
  font-weight: 500;
}

.icon {
  color: var(--primary);
}

.subtitle {
  font-size: 1.5rem;
  margin-bottom: 2rem;
}

.timeline {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.timeline-item {
  position: relative;
  padding-left: 32px;
  border-left: 2px solid var(--border);
}

.timeline-dot {
  position: absolute;
  left: -7px;
  top: 0;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: var(--primary);
  border: 2px solid var(--bg-primary);
}

.timeline-content {
  padding: 24px;
  border-radius: 12px;
}

.period {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--primary);
  display: block;
  margin-bottom: 8px;
}

.role {
  font-size: 1.25rem;
  margin-bottom: 4px;
}

.company {
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 16px;
}

.highlights {
  list-style: disc;
  padding-left: 1.25rem;
  color: var(--text-secondary);
  font-size: 0.95rem;
}

.highlights li {
  margin-bottom: 8px;
}

@media (max-width: 992px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}
</style>
