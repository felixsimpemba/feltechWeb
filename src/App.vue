<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const accentColor = '#2f7fff' // consistent accent

const isDark = ref(false)
const themeReady = ref(false)
const isNavOpen = ref(false)
const backToTopVisible = ref(false)

function applyTheme(dark) {
  const theme = dark ? 'dark' : 'light'
  document.documentElement.setAttribute('data-theme', theme)
  localStorage.setItem('feltech-theme', theme)
  isDark.value = dark
}

function toggleTheme() {
  applyTheme(!isDark.value)
}

function toggleNav() {
  isNavOpen.value = !isNavOpen.value
}

function closeNav() {
  isNavOpen.value = false
}

onMounted(() => {
  const saved = localStorage.getItem('feltech-theme')
  if (saved === 'light' || saved === 'dark') {
    applyTheme(saved === 'dark')
  } else {
    const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches
    applyTheme(prefersDark)
  }
  themeReady.value = true
})

// Testimonials carousel (simple auto-rotate)
const testimonials = ref([
  {
    quote: 'Feltech transformed our online presence. Professional and fast!',
    author: 'A. Mwape, Startup Founder'
  },
  {
    quote: 'Reliable support and modern solutions. Highly recommended.',
    author: 'B. Phiri, SME Owner'
  },
  {
    quote: 'Our mobile app launch was a success thanks to Feltech.',
    author: 'C. Banda, Product Manager'
  }
])

const currentTestimonial = ref(0)
let intervalId = null

function nextTestimonial() {
  currentTestimonial.value = (currentTestimonial.value + 1) % testimonials.value.length
}

function prevTestimonial() {
  currentTestimonial.value = (currentTestimonial.value - 1 + testimonials.value.length) % testimonials.value.length
}

onMounted(() => {
  intervalId = setInterval(nextTestimonial, 5000)
})

onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId)
})

function handleContactSubmit(event) {
  event.preventDefault()
  const form = event.target
  const name = form.name.value.trim()
  const email = form.email.value.trim()
  const message = form.message.value.trim()
  if (!name || !email || !message) {
    alert('Please fill in all fields.')
    return
  }
  alert('Thank you! We\'ll get back to you shortly.')
  form.reset()
}

// IntersectionObserver for reveal animations
onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('in-view')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })

  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el))

  // Navbar shadow on scroll
  const navbar = document.querySelector('.navbar')
  const onScroll = () => {
    if (window.scrollY > 6) navbar.classList.add('scrolled')
    else navbar.classList.remove('scrolled')
    backToTopVisible.value = window.scrollY > 300
  }
  window.addEventListener('scroll', onScroll, { passive: true })

  // Close mobile nav on Escape
  const onKey = (e) => {
    if (e.key === 'Escape') closeNav()
  }
  window.addEventListener('keydown', onKey)

  onBeforeUnmount(() => {
    window.removeEventListener('scroll', onScroll)
    window.removeEventListener('keydown', onKey)
  })
})
</script>

<template>
  <div class="page">
    <header class="navbar">
      <div class="container nav-inner">
        <div class="brand">
          <img src="/logo.png" alt="Feltech" class="brand-logo" />
        </div>
        <button class="hamburger" @click="toggleNav" :aria-expanded="isNavOpen ? 'true' : 'false'" aria-controls="mobile-menu" aria-label="Toggle navigation">
          <span class="hamburger-bar"></span>
          <span class="hamburger-bar"></span>
          <span class="hamburger-bar"></span>
        </button>
        <nav class="nav-links">
          <a href="#home"><i class="fa-solid fa-house"></i><span>Home</span></a>
          <a href="#about"><i class="fa-solid fa-circle-info"></i><span>About</span></a>
          <a href="#services"><i class="fa-solid fa-grid-2"></i><span>Services</span></a>
          <a href="#packages"><i class="fa-solid fa-boxes-stacked"></i><span>Packages</span></a>
          <a href="#contact"><i class="fa-solid fa-envelope"></i><span>Contact</span></a>
        </nav>
        <button class="theme-toggle" @click="toggleTheme" :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'">
          <span v-if="isDark" class="icon">🌙</span>
          <span v-else class="icon">☀️</span>
        </button>
      </div>
    </header>

    <!-- Mobile Nav Drawer -->
    <transition name="fade">
      <div v-if="isNavOpen" class="backdrop" @click="closeNav" aria-hidden="true"></div>
    </transition>
    <transition name="slide">
      <nav v-if="isNavOpen" id="mobile-menu" class="mobile-drawer" @click.self="closeNav">
        <a href="#home" @click="closeNav"><i class="fa-solid fa-house"></i><span>Home</span></a>
        <a href="#about" @click="closeNav"><i class="fa-solid fa-circle-info"></i><span>About</span></a>
        <a href="#services" @click="closeNav"><i class="fa-solid fa-grid-2"></i><span>Services</span></a>
        <a href="#packages" @click="closeNav"><i class="fa-solid fa-boxes-stacked"></i><span>Packages</span></a>
        <a href="#contact" @click="closeNav"><i class="fa-solid fa-envelope"></i><span>Contact</span></a>
      </nav>
    </transition>

    <main>
      <!-- Hero Section -->
      <section id="home" class="section hero reveal">
        <div class="container hero-inner">
          <div class="hero-content">
            <!-- <div class="hero-badge">
              <span class="badge-icon">🚀</span>
              <span>Trusted by 20+ Companies</span>
            </div> -->
            <h1 class="hero-title">
              <span class="gradient-text">Build the Future</span><br>
              with Modern Technology
            </h1>
            <p class="tagline">
              We transform ideas into powerful digital solutions. From stunning websites to mobile apps, 
              we help businesses scale with cutting-edge technology and innovative design.
            </p>
            <div class="hero-buttons">
              <a href="#services" class="btn primary">
                <span>Start Your Project</span>
                <i class="fa-solid fa-arrow-right"></i>
              </a>
              <a href="#portfolio" class="btn outline">
                <i class="fa-solid fa-play"></i>
                <span>View Our Work</span>
              </a>
            </div>
            <div class="hero-stats">
              <div class="stat-item">
                <strong>10+</strong>
                <span>Projects Delivered</span>
              </div>
              <div class="stat-item">
                <strong>1+</strong>
                <span>Years Experience</span>
              </div>
              <div class="stat-item">
                <strong>99.9%</strong>
                <span>Client Satisfaction</span>
              </div>
            </div>
          </div>
          <div class="hero-visual">
            <div class="floating-card card-1">
              <div class="card-icon"><i class="fa-solid fa-code"></i></div>
              <span>Web Development</span>
            </div>
            <div class="floating-card card-2">
              <div class="card-icon"><i class="fa-solid fa-mobile-screen"></i></div>
              <span>Mobile Apps</span>
            </div>
            <div class="floating-card card-3">
              <div class="card-icon"><i class="fa-solid fa-palette"></i></div>
              <span>UI/UX Design</span>
            </div>
            <div class="hero-glow"></div>
          </div>
        </div>
      </section>

      <!-- Tech Stack Marquee -->
      <section class="section reveal">
        <div class="container marquee glass" style="border: 1px solid var(--border); border-radius: 12px; padding: 0.75rem 1rem;">
          <div class="marquee-track">
            <div class="marquee-item"><i class="fa-brands fa-vuejs"></i>Vue</div>
            <div class="marquee-item"><i class="fa-brands fa-react"></i>React</div>
            <div class="marquee-item"><i class="fa-brands fa-node"></i>Node.js</div>
            <div class="marquee-item"><i class="fa-brands fa-python"></i>Python</div>
            <div class="marquee-item"><i class="fa-brands fa-aws"></i>AWS</div>
            <div class="marquee-item"><i class="fa-solid fa-database"></i>Postgres</div>
            <div class="marquee-item"><i class="fa-brands fa-android"></i>Android</div>
            <div class="marquee-item"><i class="fa-brands fa-apple"></i>iOS</div>
            <div class="marquee-item"><i class="fa-brands fa-vuejs"></i>Vue</div>
            <div class="marquee-item"><i class="fa-brands fa-react"></i>React</div>
            <div class="marquee-item"><i class="fa-brands fa-node"></i>Node.js</div>
            <div class="marquee-item"><i class="fa-brands fa-python"></i>Python</div>
            <div class="marquee-item"><i class="fa-brands fa-aws"></i>AWS</div>
            <div class="marquee-item"><i class="fa-solid fa-database"></i>Postgres</div>
            <div class="marquee-item"><i class="fa-brands fa-android"></i>Android</div>
            <div class="marquee-item"><i class="fa-brands fa-apple"></i>iOS</div>
          </div>
        </div>
      </section>

      <!-- Portfolio Section -->
      <section id="portfolio" class="section portfolio reveal">
        <div class="container">
          <h2 class="section-title">Featured Work</h2>
          <p class="section-subtitle">Explore some of our recent projects and see how we bring ideas to life</p>
          <div class="portfolio-grid">
            <div class="portfolio-item">
              <div class="portfolio-image">
                <div class="portfolio-placeholder">
                  <i class="fa-solid fa-globe"></i>
                  <span>E-Commerce Platform</span>
                </div>
              </div>
              <div class="portfolio-content">
                <h3>Modern E-Commerce Solution</h3>
                <p>Full-stack web application with payment integration, inventory management, and admin dashboard.</p>
                <div class="portfolio-tech">
                  <span class="tech-tag">Vue.js</span>
                  <span class="tech-tag">Node.js</span>
                  <span class="tech-tag">PostgreSQL</span>
                </div>
              </div>
            </div>
            <div class="portfolio-item">
              <div class="portfolio-image">
                <div class="portfolio-placeholder">
                  <i class="fa-solid fa-mobile-screen"></i>
                  <span>Mobile Banking App</span>
                </div>
              </div>
              <div class="portfolio-content">
                <h3>Mobile Banking Application</h3>
                <p>Secure cross-platform mobile app with biometric authentication and real-time transactions.</p>
                <div class="portfolio-tech">
                  <span class="tech-tag">React Native</span>
                  <span class="tech-tag">Firebase</span>
                  <span class="tech-tag">AWS</span>
                </div>
              </div>
            </div>
            <div class="portfolio-item">
              <div class="portfolio-image">
                <div class="portfolio-placeholder">
                  <i class="fa-solid fa-chart-line"></i>
                  <span>Analytics Dashboard</span>
                </div>
              </div>
              <div class="portfolio-content">
                <h3>Business Analytics Platform</h3>
                <p>Interactive dashboard with real-time data visualization and custom reporting tools.</p>
                <div class="portfolio-tech">
                  <span class="tech-tag">React</span>
                  <span class="tech-tag">D3.js</span>
                  <span class="tech-tag">Python</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="section about reveal">
        <div class="container">
          <div class="about-grid">
            <div class="about-card">
              <h2>About Feltech</h2>
              <p>Feltech is led by founder <strong>Felix Simpemba</strong>. We help individuals and businesses grow through technology with modern, reliable, and innovative digital solutions.</p>
            </div>
            <div class="about-card">
              <h3>Vision</h3>
              <p>Helping individuals and businesses grow through technology.</p>
            </div>
            <div class="about-card">
              <h3>Mission</h3>
              <p>Delivering modern, reliable, and innovative digital solutions.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Band -->
      <section class="section reveal">
        <div class="container">
          <div class="stats">
            <div class="stat"><strong>10+</strong><div class="label">Projects Delivered</div></div>
            <div class="stat"><strong>20+</strong><div class="label">Happy Clients</div></div>
            <div class="stat"><strong>1+</strong><div class="label">Years Experience</div></div>
            <div class="stat"><strong>99.9%</strong><div class="label">Uptime Targets</div></div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="section services reveal">
        <div class="container">
          <h2 class="section-title">Our Services</h2>
          <p class="section-subtitle">Comprehensive digital solutions to accelerate your business growth</p>
          <div class="cards-grid">
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-globe"></i>
              </div>
              <h3>Web Development</h3>
              <p>Custom websites and web applications built with modern frameworks. From simple landing pages to complex enterprise solutions.</p>
              <ul class="service-features">
                <li>Responsive Design</li>
                <li>Performance Optimization</li>
                <li>SEO Ready</li>
              </ul>
            </div>
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-mobile-screen"></i>
              </div>
              <h3>Mobile App Development</h3>
              <p>Native and cross-platform mobile applications for iOS and Android. Delivering exceptional user experiences.</p>
              <ul class="service-features">
                <li>Cross-platform Development</li>
                <li>App Store Optimization</li>
                <li>Push Notifications</li>
              </ul>
            </div>
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-palette"></i>
              </div>
              <h3>UI/UX Design</h3>
              <p>User-centered design solutions that combine aesthetics with functionality. Creating intuitive and engaging interfaces.</p>
              <ul class="service-features">
                <li>User Research</li>
                <li>Wireframing & Prototyping</li>
                <li>Design Systems</li>
              </ul>
            </div>
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-pen-nib"></i>
              </div>
              <h3>Brand & Graphic Design</h3>
              <p>Complete branding solutions including logos, business cards, and marketing materials that reflect your brand identity.</p>
              <ul class="service-features">
                <li>Logo Design</li>
                <li>Brand Guidelines</li>
                <li>Marketing Materials</li>
              </ul>
            </div>
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-cloud"></i>
              </div>
              <h3>Cloud Solutions</h3>
              <p>Scalable cloud infrastructure and deployment services. Ensuring your applications are fast, secure, and reliable.</p>
              <ul class="service-features">
                <li>AWS & Azure</li>
                <li>CI/CD Pipelines</li>
                <li>Monitoring & Analytics</li>
              </ul>
            </div>
            <div class="card service-card">
              <div class="card-icon">
                <i class="fa-solid fa-headset"></i>
              </div>
              <h3>Technical Support</h3>
              <p>Ongoing maintenance, updates, and technical support to keep your digital solutions running smoothly.</p>
              <ul class="service-features">
                <li>24/7 Support</li>
                <li>Performance Monitoring</li>
                <li>Security Updates</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Packages Section -->
      <section id="packages" class="section packages reveal">
        <div class="container">
          <h2 class="section-title">Choose Your Package</h2>
          <p class="section-subtitle">Flexible pricing options designed to fit your business needs</p>
          <div class="packages-grid">
            <div class="package-card">
              <div class="package-header">
                <h3>Starter</h3>
                <div class="package-price">
                  <span class="price">ZMW 2,500</span>
                  <span class="period">starting</span>
                </div>
              </div>
              <p class="package-description">Perfect for individuals and startups looking to establish their online presence.</p>
              <ul class="package-features">
                <li><i class="fa-solid fa-check"></i>1-5 pages/screens</li>
                <li><i class="fa-solid fa-check"></i>Responsive design</li>
                <li><i class="fa-solid fa-check"></i>Basic SEO optimization</li>
                <li><i class="fa-solid fa-check"></i>Contact form integration</li>
                <li><i class="fa-solid fa-check"></i>30 days support</li>
              </ul>
              <a href="#contact" class="btn outline package-btn">Get Started</a>
            </div>
            
            <div class="package-card featured">
              <div class="featured-badge">Most Popular</div>
              <div class="package-header">
                <h3>Professional</h3>
                <div class="package-price">
                  <span class="price">ZMW 7,500</span>
                  <span class="period">starting</span>
                </div>
              </div>
              <p class="package-description">Ideal for growing businesses that need advanced features and functionality.</p>
              <ul class="package-features">
                <li><i class="fa-solid fa-check"></i>5-15 pages/screens</li>
                <li><i class="fa-solid fa-check"></i>Custom CMS/Admin panel</li>
                <li><i class="fa-solid fa-check"></i>Third-party integrations</li>
                <li><i class="fa-solid fa-check"></i>Advanced analytics</li>
                <li><i class="fa-solid fa-check"></i>Payment processing</li>
                <li><i class="fa-solid fa-check"></i>90 days support</li>
              </ul>
              <a href="#contact" class="btn primary package-btn">Contact Sales</a>
            </div>
            
            <div class="package-card">
              <div class="package-header">
                <h3>Enterprise</h3>
                <div class="package-price">
                  <span class="price">Custom</span>
                  <span class="period">quote</span>
                </div>
              </div>
              <p class="package-description">Comprehensive solutions for large organizations with complex requirements.</p>
              <ul class="package-features">
                <li><i class="fa-solid fa-check"></i>Unlimited pages/screens</li>
                <li><i class="fa-solid fa-check"></i>Custom architecture</li>
                <li><i class="fa-solid fa-check"></i>Advanced security</li>
                <li><i class="fa-solid fa-check"></i>Scalable infrastructure</li>
                <li><i class="fa-solid fa-check"></i>Dedicated project manager</li>
                <li><i class="fa-solid fa-check"></i>12 months support</li>
              </ul>
              <a href="#contact" class="btn outline package-btn">Talk to Us</a>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="section why reveal">
        <div class="container">
          <h2 class="section-title">Why Choose Us</h2>
          <div class="features-grid">
            <div class="feature"><i class="fa-solid fa-tags"></i><span>Affordable Pricing</span></div>
            <div class="feature"><i class="fa-solid fa-layer-group"></i><span>Modern Tech Stack</span></div>
            <div class="feature"><i class="fa-solid fa-headset"></i><span>Reliable Support</span></div>
            <div class="feature"><i class="fa-solid fa-sliders"></i><span>Tailored Solutions</span></div>
          </div>
        </div>
      </section>

      <!-- Testimonials Section -->
      <section class="section testimonials reveal">
        <div class="container">
          <h2 class="section-title">What Clients Say</h2>
          <div class="carousel">
            <button class="carousel-nav" @click="prevTestimonial" aria-label="Previous">‹</button>
            <transition name="fade" mode="out-in">
              <div class="carousel-slide" :key="currentTestimonial">
                <blockquote>
                  “{{ testimonials[currentTestimonial].quote }}”
                  <footer>— {{ testimonials[currentTestimonial].author }}</footer>
                </blockquote>
              </div>
            </transition>
            <button class="carousel-nav" @click="nextTestimonial" aria-label="Next">›</button>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="section contact reveal">
        <div class="container">
          <h2 class="section-title">Let's Build Something Amazing</h2>
          <p class="section-subtitle">Ready to start your project? Get in touch and let's discuss how we can help bring your vision to life.</p>
          <div class="contact-grid">
            <div class="contact-form-container">
              <form class="contact-form" @submit="handleContactSubmit">
                <div class="form-row">
                  <div class="field">
                    <label for="name">Full Name *</label>
                    <input id="name" name="name" type="text" placeholder="full name" required>
                  </div>
                  <div class="field">
                    <label for="email">Email Address *</label>
                    <input id="email" name="email" type="email" placeholder="email" required>
                  </div>
                </div>
                <div class="form-row">
                  <div class="field">
                    <label for="company">Company</label>
                    <input id="company" name="company" type="text" placeholder="Your Company">
                  </div>
                  <div class="field">
                    <label for="budget">Project Budget</label>
                    <select id="budget" name="budget">
                      <option value="">Select budget range</option>
                      <option value="under-5k">Under ZMW 5,000</option>
                      <option value="5k-15k">ZMW  5,000 - ZMW 15,000</option>
                      <option value="15k-50k">ZMW 15,000 - ZMW 50,000</option>
                      <option value="50k-plus">ZMW 50,000+</option>
                    </select>
                  </div>
                </div>
                <div class="field">
                  <label for="service">Service Needed</label>
                  <select id="service" name="service">
                    <option value="">Select a service</option>
                    <option value="web-development">Web Development</option>
                    <option value="mobile-app">Mobile App Development</option>
                    <option value="ui-ux-design">UI/UX Design</option>
                    <option value="brand-design">Brand & Graphic Design</option>
                    <option value="cloud-solutions">Cloud Solutions</option>
                    <option value="consultation">Consultation</option>
                    <option value="other">Other</option>
                  </select>
                </div>
                <div class="field full">
                  <label for="message">Project Details *</label>
                  <textarea id="message" name="message" rows="6" placeholder="Tell us about your project goals, timeline, and any specific requirements..." required></textarea>
                </div>
                <button type="submit" class="btn primary submit-btn">
                  <span>Send Message</span>
                  <i class="fa-solid fa-paper-plane"></i>
                </button>
              </form>
            </div>
            <div class="contact-info">
              <div class="contact-methods">
                <div class="contact-method">
                  <div class="method-icon">
                    <i class="fa-solid fa-envelope"></i>
                  </div>
                  <div class="method-content">
                    <h4>Email Us</h4>
                    <span>We'll respond within 24 hours</span>
                  </div>
                </div>
                <div class="contact-method">
                  <div class="method-icon">
                    <i class="fa-solid fa-phone"></i>
                  </div>
                  <div class="method-content">
                    <h4>Call Us</h4>
                    <p>+260 734 19 876</p>
                    <span>Mon-Fri, 9AM-6PM CAT</span>
                  </div>
                </div>
                <div class="contact-method">
                  <div class="method-icon">
                    <i class="fa-solid fa-location-dot"></i>
                  </div>
                  <div class="method-content">
                    <h4>Visit Us</h4>
                    <p>123 Feltech Avenue<br>Lusaka, Zambia</p>
                    <span>By appointment only</span>
                  </div>
                </div>
              </div>
              <div class="social-links">
                <h4>Follow Us</h4>
                <div class="social-grid">
                  <a href="#" class="social-link" aria-label="LinkedIn">
                    <i class="fa-brands fa-linkedin"></i>
                    <span>LinkedIn</span>
                  </a>
                  <a href="#" class="social-link" aria-label="Twitter">
                    <i class="fa-brands fa-x-twitter"></i>
                    <span>Twitter</span>
                  </a>
                  <a href="#" class="social-link" aria-label="Instagram">
                    <i class="fa-brands fa-instagram"></i>
                    <span>Instagram</span>
                  </a>
                  <a href="#" class="social-link" aria-label="GitHub">
                    <i class="fa-brands fa-github"></i>
                    <span>GitHub</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Code-style CTA Banner -->
      <section class="section reveal">
        <div class="container">
          <div class="code-block">
            <div class="code-comment">// Build something great with Feltech</div>
            <div>const partner = "Feltech";</div>
            <div>const goals = ["web", "mobile", "design", "growth"];</div>
            <div>launch(partner).with(goals).then(() => scale());</div>
          </div>
          <div style="display:flex; gap:0.75rem; margin-top:0.75rem;">
            <a href="#services" class="btn primary">Start a Project</a>
            <a href="#contact" class="btn outline">Request a Quote</a>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container footer-inner">
        <div class="footer-brand">  <img src="/logo.png" alt="Feltech" class="brand-logo" /></div>
        <div class="footer-links">
          <a href="#home">Home</a>
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#contact">Contact</a>
        </div>
        <div class="footer-social">
          <a href="#" aria-label="Facebook" class="social"><i class="fa-brands fa-facebook"></i></a>
          <a href="#" aria-label="Instagram" class="social"><i class="fa-brands fa-instagram"></i></a>
          <a href="#" aria-label="LinkedIn" class="social"><i class="fa-brands fa-linkedin"></i></a>
          <a href="#" aria-label="Twitter" class="social"><i class="fa-brands fa-x-twitter"></i></a>
        </div>
      </div>
    </footer>

    <button v-show="backToTopVisible" class="back-to-top" @click="window.scrollTo({ top: 0, behavior: 'smooth' })" aria-label="Back to top">
      ↑
    </button>
  </div>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  backdrop-filter: saturate(180%) blur(8px);
}
.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}
.brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 700;
}
.brand-logo {
  width: auto;
  height: 150px;


}
.brand-mark {
  width: 32px;
  height: 32px;
  display: grid;
  place-items: center;
  border-radius: 8px;
  background: var(--accent);
  color: #ffffff;
}
/* .brand-text removed */
.nav-links {
  display: none;
  gap: 1rem;
}
.nav-links a {
  color: var(--text-muted);
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 0.6rem;
  border-radius: 8px;
  border: 1px solid transparent;
}
.nav-links a:hover { color: var(--text); border-color: var(--border); background: var(--surface-2); }
.hamburger {
  display: inline-flex;
  flex-direction: column;
  gap: 4px;
  border: 1px solid var(--border);
  background: var(--surface-2);
  color: var(--text);
  border-radius: 8px;
  padding: 0.45rem 0.6rem;
}
.hamburger-bar { width: 18px; height: 2px; background: currentColor; border-radius: 2px; }
.theme-toggle {
  border: 1px solid var(--border);
  background: var(--surface-2);
  color: var(--text);
  border-radius: 8px;
  padding: 0.45rem 0.6rem;
}
.theme-toggle .icon { font-size: 1rem; }

@media (min-width: 768px) {
  .nav-links { display: flex; }
  .hamburger { display: none; }
  .brand-logo { height: 56px; }
}

.section {
  padding: 72px 0;
}
.section-title {
  text-align: center;
  margin: 0 0 2rem 0;
  font-size: 2rem;
}
@media (min-width: 1024px) {
  .section { padding: 96px 0; }
  .section-title { font-size: 2.25rem; }
}

/* Hero */
.hero {
  background: linear-gradient(180deg, var(--surface), transparent), radial-gradient(60% 80% at 50% -10%, var(--accent-10) 0%, transparent 70%);
  position: relative;
  overflow: hidden;
}
.hero-inner {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
  min-height: calc(100vh - 64px);
  place-items: center;
  align-content: center;
  text-align: center;
}
.hero-content {
  max-width: 600px;
}
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 50px;
  padding: 0.5rem 1rem;
  margin-bottom: 1.5rem;
  font-size: 0.875rem;
  color: var(--text-muted);
}
.badge-icon {
  font-size: 1rem;
}
.hero-title {
  font-size: 3rem;
  margin: 0 0 1.5rem 0;
  line-height: 1.1;
}
.gradient-text {
  background: linear-gradient(135deg, var(--accent), #6366f1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.hero-content .tagline {
  color: var(--text-muted);
  margin: 0 0 2rem 0;
  font-size: 1.125rem;
  line-height: 1.6;
}
.hero-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}
.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  max-width: 400px;
  margin: 0 auto;
}
.stat-item {
  text-align: center;
}
.stat-item strong {
  display: block;
  font-size: 1.5rem;
  color: var(--accent);
  margin-bottom: 0.25rem;
}
.stat-item span {
  font-size: 0.875rem;
  color: var(--text-muted);
}
.hero-visual {
  position: relative;
  width: 100%;
  max-width: 500px;
  height: 400px;
  margin: 0 auto;
}
.floating-card {
  position: absolute;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 1rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  box-shadow: 0 8px 32px var(--shadow);
  animation: float 6s ease-in-out infinite;
}
.floating-card .card-icon {
  width: 40px;
  height: 40px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  background: var(--accent-10);
  color: var(--accent);
}
.card-1 {
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}
.card-2 {
  top: 50%;
  right: 10%;
  animation-delay: 2s;
}
.card-3 {
  bottom: 20%;
  left: 30%;
  animation-delay: 4s;
}
.hero-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, var(--accent-10), transparent 70%);
  border-radius: 50%;
  filter: blur(40px);
  animation: pulse 4s ease-in-out infinite;
}
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}
@keyframes pulse {
  0%, 100% { opacity: 0.6; transform: translate(-50%, -50%) scale(1); }
  50% { opacity: 0.8; transform: translate(-50%, -50%) scale(1.1); }
}
@media (min-width: 768px) {
  .hero-inner {
    grid-template-columns: 1fr 1fr;
    text-align: left;
  }
  .hero-content {
    order: 1;
  }
  .hero-visual {
    order: 2;
  }
  .hero-buttons {
    justify-content: flex-start;
  }
  .hero-stats {
    margin: 0;
  }
}
@media (min-width: 1024px) {
  .hero-title {
    font-size: 3.5rem;
  }
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  border-radius: 12px;
  padding: 0.8rem 1.5rem;
  border: 1px solid transparent;
  font-weight: 600;
  text-decoration: none;
  transition: all 200ms ease;
}
.btn.primary { 
  background: var(--accent); 
  color: var(--accent-contrast); 
}
.btn.outline { 
  background: transparent; 
  border-color: var(--border-strong); 
  color: var(--text); 
}
.btn:hover { 
  transform: translateY(-2px); 
  box-shadow: 0 8px 25px var(--shadow);
}
.btn.primary:hover {
  box-shadow: 0 8px 25px var(--accent-10);
}
.submit-btn {
  width: 100%;
  justify-content: center;
  padding: 1rem 1.5rem;
}

/* Section subtitles */
.section-subtitle {
  text-align: center;
  color: var(--text-muted);
  margin: 0 auto 3rem auto;
  max-width: 600px;
  font-size: 1.125rem;
  line-height: 1.6;
}

/* Portfolio */
.portfolio-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
}
.portfolio-item {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
  transition: all 300ms ease;
}
.portfolio-item:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 48px var(--shadow);
}
.portfolio-image {
  height: 200px;
  background: var(--surface-2);
  display: grid;
  place-items: center;
  border-bottom: 1px solid var(--border);
}
.portfolio-placeholder {
  text-align: center;
  color: var(--text-muted);
}
.portfolio-placeholder i {
  font-size: 3rem;
  color: var(--accent);
  margin-bottom: 0.5rem;
  display: block;
}
.portfolio-content {
  padding: 1.5rem;
}
.portfolio-content h3 {
  margin: 0 0 0.75rem 0;
  font-size: 1.25rem;
}
.portfolio-content p {
  color: var(--text-muted);
  margin: 0 0 1rem 0;
  line-height: 1.6;
}
.portfolio-tech {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}
.tech-tag {
  background: var(--accent-10);
  color: var(--accent);
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 500;
}
@media (min-width: 768px) {
  .portfolio-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (min-width: 1024px) {
  .portfolio-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* About */
.about-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}
.about-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1rem;
}
@media (min-width: 768px) {
  .about-grid { grid-template-columns: 2fr 1fr 1fr; }
}
@media (min-width: 1280px) { .about-card { padding: 1.25rem; } }

/* Services */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 1.5rem;
}
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 1.5rem;
  transition: all 300ms ease;
}
.service-card {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.service-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 48px var(--shadow);
  border-color: var(--accent);
}
.card-icon {
  width: 50px;
  height: 50px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  background: var(--accent-10);
  color: var(--accent);
  margin-bottom: 1rem;
  font-size: 1.25rem;
}
.service-card h3 {
  margin: 0 0 0.75rem 0;
  font-size: 1.25rem;
}
.service-card p {
  color: var(--text-muted);
  margin: 0 0 1rem 0;
  line-height: 1.6;
  flex-grow: 1;
}
.service-features {
  list-style: none;
  padding: 0;
  margin: 0;
}
.service-features li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.25rem 0;
  font-size: 0.875rem;
  color: var(--text-muted);
}
.service-features li::before {
  content: '✓';
  color: var(--accent);
  font-weight: bold;
}
@media (min-width: 640px) { .cards-grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .cards-grid { grid-template-columns: repeat(3, 1fr); } }
@media (min-width: 1280px) { .card { padding: 2rem; } }

/* Packages */
.packages-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  max-width: 1000px;
  margin: 0 auto;
}
.package-card {
  background: var(--surface);
  border: 2px solid var(--border);
  border-radius: 20px;
  padding: 2rem;
  position: relative;
  transition: all 300ms ease;
  display: flex;
  flex-direction: column;
}
.package-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 60px var(--shadow);
}
.package-card.featured {
  border-color: var(--accent);
  box-shadow: 0 20px 60px var(--accent-10);
  transform: scale(1.05);
}
.featured-badge {
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--accent);
  color: var(--accent-contrast);
  padding: 0.5rem 1.5rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
}
.package-header {
  text-align: center;
  margin-bottom: 1.5rem;
}
.package-header h3 {
  margin: 0 0 1rem 0;
  font-size: 1.5rem;
}
.package-price {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
}
.price {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--accent);
}
.period {
  font-size: 0.875rem;
  color: var(--text-muted);
}
.package-description {
  text-align: center;
  color: var(--text-muted);
  margin: 0 0 2rem 0;
  line-height: 1.6;
}
.package-features {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
  flex-grow: 1;
}
.package-features li {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--border);
}
.package-features li:last-child {
  border-bottom: none;
}
.package-features li i {
  color: var(--accent);
  font-size: 0.875rem;
}
.package-btn {
  margin-top: auto;
  width: 100%;
  justify-content: center;
}
@media (min-width: 768px) {
  .packages-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .package-card.featured {
    transform: scale(1.02);
  }
}

/* Why */
.features-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}
.feature { display: flex; align-items: center; gap: 0.5rem; padding: 0.9rem; background: var(--surface); border: 1px solid var(--border); border-radius: 12px; }
@media (min-width: 768px) { .features-grid { grid-template-columns: repeat(4, 1fr); } }

/* Testimonials */
.carousel { display: grid; grid-template-columns: 40px 1fr 40px; align-items: center; gap: 0.5rem; }
.carousel-nav { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 0.25rem 0.5rem; }
.carousel-slide blockquote { margin: 0; font-size: 1.125rem; }
.carousel-slide footer { color: var(--text-muted); margin-top: 0.5rem; }

/* Mobile drawer and backdrop */
.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  backdrop-filter: blur(2px);
  z-index: 40;
}
.mobile-drawer {
  position: fixed;
  top: 64px;
  left: 0;
  right: 0;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  display: grid;
  padding: 0.75rem 1rem 1rem 1rem;
  gap: 0.5rem;
  z-index: 41;
}
.mobile-drawer a { color: var(--text); padding: 0.6rem; border-radius: 8px; border: 1px solid var(--border); background: var(--surface-2); display: flex; align-items: center; gap: 0.6rem; }

/* Slide transition */
.slide-enter-active, .slide-leave-active { transition: transform 220ms ease, opacity 220ms ease; }
.slide-enter-from, .slide-leave-to { transform: translateY(-8px); opacity: 0; }

/* Contact */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
}
.contact-form-container {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 2rem;
}
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.form-row {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}
.field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.field label {
  font-weight: 600;
  color: var(--text);
  font-size: 0.875rem;
}
.field input,
.field textarea,
.field select {
  padding: 0.875rem 1rem;
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--text);
  font-size: 1rem;
  transition: all 200ms ease;
}
.field input:focus,
.field textarea:focus,
.field select:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-10);
}
.field.full {
  grid-column: 1 / -1;
}
.contact-info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}
.contact-methods {
  display: grid;
  gap: 1.5rem;
}
.contact-method {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1.5rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  transition: all 200ms ease;
}
.contact-method:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px var(--shadow);
}
.method-icon {
  width: 50px;
  height: 50px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  background: var(--accent-10);
  color: var(--accent);
  font-size: 1.25rem;
  flex-shrink: 0;
}
.method-content h4 {
  margin: 0 0 0.5rem 0;
  font-size: 1.125rem;
}
.method-content p {
  margin: 0 0 0.25rem 0;
  font-weight: 600;
  color: var(--text);
}
.method-content span {
  font-size: 0.875rem;
  color: var(--text-muted);
}
.social-links h4 {
  margin: 0 0 1rem 0;
  font-size: 1.125rem;
}
.social-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}
.social-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.875rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--text);
  text-decoration: none;
  transition: all 200ms ease;
}
.social-link:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px var(--shadow);
  border-color: var(--accent);
}
.social-link i {
  color: var(--accent);
  font-size: 1.125rem;
}
@media (min-width: 768px) {
  .form-row {
    grid-template-columns: 1fr 1fr;
  }
}
@media (min-width: 992px) {
  .contact-grid {
    grid-template-columns: 2fr 1fr;
  }
}
@media (min-width: 1280px) {
  .contact-form-container {
    padding: 2.5rem;
  }
}

/* Footer */
.footer { border-top: 1px solid var(--border); background: var(--surface); }
.footer-inner { display: grid; grid-template-columns: 1fr; gap: 1rem; padding: 1.25rem 0; align-items: center; }
.footer-brand { font-weight: 700; }
.footer-links { display: flex; gap: 1rem; }
.footer-social { display: flex; gap: 0.75rem; }
.social { width: 36px; height: 36px; border-radius: 10px; display: grid; place-items: center; background: var(--surface-2); border: 1px solid var(--border); }
@media (min-width: 768px) { .footer-inner { grid-template-columns: 1fr auto auto; } }

/* Back to top */
.back-to-top {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  width: 40px;
  height: 40px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  display: grid;
  place-items: center;
  z-index: 45;
}
</style>
