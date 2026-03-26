<script setup>
import { Mail, Github, Linkedin, Send, Phone } from 'lucide-vue-next'
import portfolioData from '../data/portfolio.json'
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const handleSubmit = () => {
  alert('Thanks for reaching out! (Simulated submission)')
  form.value = { name: '', email: '', message: '' }
}
</script>

<template>
  <section id="contact" class="contact bg-alt">
    <div class="container">
      <h2 class="section-title">Get In Touch</h2>
      
      <div class="contact-grid">
        <div class="contact-info">
          <h3 class="subtitle">Let's talk about everything!</h3>
          <p class="description">
            I'm currently looking for remote opportunities and would love to hear about your project or team.
          </p>
          
          <div class="info-items">
            <a :href="'mailto:' + portfolioData.personal.email" class="info-link">
              <div class="info-icon glass">
                <Mail :size="20" />
              </div>
              <div>
                <span class="label">Email</span>
                <span class="value">{{ portfolioData.personal.email }}</span>
              </div>
            </a>
            
            <a :href="'tel:' + portfolioData.personal.phone" class="info-link">
              <div class="info-icon glass">
                <Phone :size="20" />
              </div>
              <div>
                <span class="label">Phone</span>
                <span class="value">{{ portfolioData.personal.phone }}</span>
              </div>
            </a>
          </div>
          
          <div class="social-links">
            <a :href="portfolioData.personal.github" target="_blank" class="social-icon glass">
              <Github :size="24" />
            </a>
            <a :href="portfolioData.personal.linkedin" target="_blank" class="social-icon glass">
              <Linkedin :size="24" />
            </a>
          </div>
        </div>

        <div class="contact-form-container glass">
          <form @submit.prevent="handleSubmit" class="contact-form">
            <div class="form-group">
              <label for="name">Your Name</label>
              <input 
                type="text" 
                id="name" 
                v-model="form.name" 
                placeholder="Full Name" 
                required 
                class="form-input"
              >
            </div>
            
            <div class="form-group">
              <label for="email">Email Address</label>
              <input 
                type="email" 
                id="email" 
                v-model="form.email" 
                placeholder="email@example.com" 
                required 
                class="form-input"
              >
            </div>
            
            <div class="form-group">
              <label for="message">Your Message</label>
              <textarea 
                id="message" 
                v-model="form.message" 
                rows="5" 
                placeholder="How can I help you?" 
                required 
                class="form-input"
              ></textarea>
            </div>
            
            <button type="submit" class="btn btn-primary btn-block">
              Send Message
              <Send :size="18" />
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bg-alt {
  background-color: var(--bg-secondary);
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.subtitle {
  font-size: 2rem;
  margin-bottom: 1.5rem;
}

.description {
  color: var(--text-secondary);
  font-size: 1.1rem;
  margin-bottom: 2.5rem;
}

.info-items {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 40px;
}

.info-link {
  display: flex;
  align-items: center;
  gap: 16px;
  transition: all 0.3s ease;
}

.info-link:hover {
  transform: translateX(10px);
}

.info-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
}

.label {
  display: block;
  font-size: 0.875rem;
  color: var(--text-secondary);
  font-weight: 500;
}

.value {
  font-weight: 600;
  color: var(--text-primary);
}

.social-links {
  display: flex;
  gap: 16px;
}

.social-icon {
  width: 54px;
  height: 54px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-secondary);
  transition: all 0.3s ease;
}

.social-icon:hover {
  color: var(--primary);
  transform: translateY(-5px);
  border-color: var(--primary);
}

.contact-form-container {
  padding: 40px;
  border-radius: 24px;
}

.form-group {
  margin-bottom: 24px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  font-size: 0.95rem;
}

.form-input {
  width: 100%;
  padding: 14px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background-color: var(--bg-primary);
  color: var(--text-primary);
  font-family: inherit;
  transition: all 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.1);
}

.btn-block {
  width: 100%;
  justify-content: center;
  padding: 16px;
}

@media (max-width: 992px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}
</style>
