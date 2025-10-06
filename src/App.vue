<template>
  <div class="coretech-website">
    <!-- Navigation -->
    <nav
      class="navbar"
      :style="{
        backgroundColor: `rgba(0,0,0,${navOpacity})`,
        boxShadow: navOpacity > 0.08 ? '0 2px 10px rgba(0,0,0,0.2)' : 'none',
        transform: navHidden ? 'translateY(-120%)' : 'translateY(0)',
      }"
    >
      <div class="container nav-container">
        <div class="logo">
          <div class="logo-icon"></div>
          <span class="logo-text">coretech</span>
        </div>
        <ul class="nav-menu">
          <li><a href="#home">Home</a></li>
          <li>
            <a href="#services">Services <i class="ri-arrow-down-s-line"></i></a>
          </li>
          <li>
            <a href="#industry">Industry <i class="ri-arrow-down-s-line"></i></a>
          </li>
          <li>
            <a href="#page">Page <i class="ri-arrow-down-s-line"></i></a>
          </li>
          <li><a href="#blog">Blog</a></li>
          <li><a href="#contact">Contact us</a></li>
        </ul>
        <button class="contact-btn"><i class="ri-phone-line"></i> Contact us</button>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
      <div class="container hero-container">
        <div class="hero-content">
          <p class="hero-subtitle">IT TRANSFORMATION & MODERNIZATION</p>
          <h1 class="hero-title">Transform Your Business With Our IT Services</h1>
          <div class="hero-buttons">
            <button class="btn btn-primary">Learn more <i class="ri-arrow-right-s-line"></i></button>
            <button class="btn btn-secondary">View All Services <i class="ri-arrow-right-s-line"></i></button>
          </div>
        </div>
        <!-- canvas-based hero background animation (particles) -->
        <canvas ref="heroCanvas" class="hero-canvas" aria-hidden="true"></canvas>
      </div>
    </section>

    <!-- Client Logos (auto sliding left 1 item every 1s) -->
    <section class="clients">
      <div class="container">
        <div class="client-logos-wrap">
          <div class="client-logos-track" ref="track">
            <div class="client-logo" v-for="(logo, idx) in duplicatedLogos" :key="idx + '-' + logo">
              {{ logo }}
            </div>
          </div>
        </div>
      </div>
    </section>
    <section class="what-we-do">
      <div class="container">
        <div class="section-header">
          <span class="section-badge">WHAT WE DO</span>
          <h2 class="section-title">Empowering business growth with our specialized expertise and innovative solutions.</h2>
        </div>
        <div class="services-grid">
          <div class="service-card">
            <div class="service-icon green"><i class="ri-flashlight-line"></i></div>
            <h3>Managed IT Services</h3>
            <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
          </div>
          <div class="service-card">
            <div class="service-icon blue"><i class="ri-brain-line"></i></div>
            <h3>Data & Artificial Intelligence</h3>
            <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
          </div>
          <div class="service-card">
            <div class="service-icon purple"><i class="ri-cloud-line"></i></div>
            <h3>Cloud Services</h3>
            <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
          </div>
          <div class="service-card">
            <div class="service-icon orange"><i class="ri-shield-line"></i></div>
            <h3>Cybersecurity Solutions</h3>
            <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Capabilities Section -->
    <section class="capabilities">
      <div class="container">
        <div class="capabilities-grid">
          <div class="capabilities-content">
            <span class="section-badge light">OUR CAPABILITIES</span>
            <h2 class="capabilities-title"><span class="text-blue">Fuel your business</span> with the technology you need to succeed</h2>
          </div>
          <div class="capabilities-list">
            <div class="capability-item">
              <div class="capability-icon red"><i class="ri-save-line"></i></div>
              <div class="capability-content">
                <h3>Backup & Recovery</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
            <div class="capability-item">
              <div class="capability-icon blue"><i class="ri-ai-line"></i></div>
              <div class="capability-content">
                <h3>AI & Machine Learning</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
            <div class="capability-item">
              <div class="capability-icon green"><i class="ri-shield-check-line"></i></div>
              <div class="capability-content">
                <h3>Cybersecurity</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
            <div class="capability-item">
              <div class="capability-icon light-blue"><i class="ri-cloud-line"></i></div>
              <div class="capability-content">
                <h3>Cloud & DevOps</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more light">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
            <div class="capability-item">
              <div class="capability-icon purple"><i class="ri-smartphone-line"></i></div>
              <div class="capability-content">
                <h3>Product Design</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
            <div class="capability-item">
              <div class="capability-icon info-blue"><i class="ri-briefcase-line"></i></div>
              <div class="capability-content">
                <h3>Consulting Services</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipiscing elit.</p>
                <a href="#" class="learn-more">Learn More <i class="ri-arrow-right-s-line"></i></a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
      <div class="container">
        <h2 class="stats-title">Why choose coretech?</h2>
        <div class="tabs">
          <button class="tab active">Innovation</button>
          <button class="tab">Talent</button>
          <button class="tab">Excellence</button>
        </div>
        <div class="stats-grid">
          <div class="stat-card">
            <h4>Projects Successfully</h4>
            <p class="stat-number">54<span class="blue">K</span><span class="plus">+</span></p>
          </div>
          <div class="stat-card">
            <h4>Satisfied Clients</h4>
            <p class="stat-number">99<span class="blue">%</span></p>
          </div>
          <div class="stat-card">
            <h4>Years of experience</h4>
            <p class="stat-number">20<span class="plus">+</span></p>
          </div>
          <div class="stat-card">
            <h4>Tech experts</h4>
            <p class="stat-number">88<span class="plus">+</span></p>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section class="about">
      <div class="container about-container">
        <div class="about-visual"></div>
        <div class="about-content">
          <span class="section-badge">ABOUT US</span>
          <h2>Build your business on a strong IT Infrastructure</h2>
          <button class="btn btn-primary">Read More</button>
        </div>
      </div>
    </section>

    <!-- Industries Section -->
    <section class="industries">
      <div class="container">
        <span class="section-badge light">OUR INDUSTRY</span>
        <h2 class="section-title light">Discover our deep expertise in your industry</h2>
        <div class="industries-grid">
          <div class="industry-card">
            <div class="industry-image manufacturing"></div>
            <h3>Manufacturing</h3>
          </div>
          <div class="industry-card">
            <div class="industry-image retail"></div>
            <h3>Retail</h3>
          </div>
          <div class="industry-card">
            <div class="industry-image automotive"></div>
            <h3>Automotive</h3>
          </div>
          <div class="industry-card">
            <div class="industry-image architecture"></div>
            <h3>Architecture</h3>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials">
      <div class="container">
        <span class="section-badge">OUR TESTIMONIALS</span>
        <h2 class="section-title">Fast, reliable, excellent customer service you can count on</h2>
        <div class="testimonials-grid">
          <div class="testimonial-card">
            <div class="testimonial-avatar"><i class="ri-user-line"></i></div>
            <h4>Michael</h4>
            <p class="testimonial-role">CEO of TechFlow Solutions</p>
            <p class="testimonial-text">We've never felt so confident...</p>
          </div>
          <div class="testimonial-card">
            <div class="testimonial-avatar"><i class="ri-user-line"></i></div>
            <h4>Alex</h4>
            <p class="testimonial-role">CTO of Global Retail Hub</p>
            <p class="testimonial-text">CoreTech revolutionized...</p>
          </div>
          <div class="testimonial-card">
            <div class="testimonial-avatar"><i class="ri-user-line"></i></div>
            <h4>Emily</h4>
            <p class="testimonial-role">COO of SmartLogix</p>
            <p class="testimonial-text">Their cloud migration...</p>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq">
      <div class="container faq-container">
        <div class="faq-sidebar">
          <span class="section-badge">FAQ QUESTIONS</span>
          <h2>Questions</h2>
          <p>Looking for answers? We're here to help!</p>
          <button class="btn btn-lime">View all FAQ</button>
        </div>
        <div class="faq-list">
          <div class="faq-item" v-for="(faq, index) in faqs" :key="index">
            <div class="faq-question">
              {{ faq.question }}
              <span class="faq-toggle">▼</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Blog Section -->
    <section class="blog">
      <div class="container">
        <h2 class="section-title">Our latest ideas & expertise</h2>
        <div class="blog-grid">
          <div class="blog-card">
            <div class="blog-image ai"></div>
            <span class="blog-category">IT Services</span>
            <h3>AI-powered project management: Benefits & future</h3>
            <p class="blog-meta">by oneprobl4ckMild • January 28, 2025</p>
          </div>
          <div class="blog-card">
            <div class="blog-image aws"></div>
            <span class="blog-category">Cloud Services</span>
            <h3>Key takeaways from AWS re:Invent</h3>
            <p class="blog-meta">by oneprobl4ckMild • January 28, 2025</p>
          </div>
          <div class="blog-card">
            <div class="blog-image healthcare"></div>
            <span class="blog-category">IT Consulting</span>
            <h3>Exploring the potential of AI in healthcare</h3>
            <p class="blog-meta">by oneprobl4ckMild • January 28, 2025</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Location Section -->
    <section class="location">
      <div class="container">
        <h2>You can find us here</h2>
        <p class="location-subtitle">We have a strong global presence, marking our commitment to delivering tech excellence in key markets worldwide.</p>
        <div class="location-grid">
          <div class="location-list">
            <div class="location-item"><i class="ri-map-pin-line"></i> United States <i class="ri-arrow-right-s-line"></i></div>
            <div class="location-item"><i class="ri-map-pin-line"></i> United Kingdom <i class="ri-arrow-right-s-line"></i></div>
            <div class="location-item"><i class="ri-map-pin-line"></i> Germany <i class="ri-arrow-right-s-line"></i></div>
            <div class="location-item"><i class="ri-map-pin-line"></i> Singapore <i class="ri-arrow-right-s-line"></i></div>
          </div>
          <div class="world-map"></div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
      <div class="container cta-container">
        <div class="cta-content">
          <h2>Looking for support?</h2>
          <p>Are you tired of slow responses and a lack of transparency from your current IT provider?</p>
          <div class="cta-buttons">
            <button class="btn btn-primary">Get Started <i class="ri-arrow-right-s-line"></i></button>
            <button class="btn btn-white"><i class="ri-phone-line"></i> (888) 807-5000</button>
          </div>
        </div>
        <div class="cta-image"></div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-brand">
          <div class="logo">
            <div class="logo-icon"></div>
            <span class="logo-text">coretech</span>
          </div>
          <p class="footer-tagline">Setting New Standards in IT Transformation</p>
        </div>
        <div class="footer-grid">
          <div class="footer-column">
            <h4>Home</h4>
            <ul>
              <li><a href="#">Home</a></li>
              <li><a href="#">Services</a></li>
              <li><a href="#">About</a></li>
              <li><a href="#">Contact</a></li>
            </ul>
          </div>
          <div class="footer-column">
            <h4>Industries</h4>
            <ul>
              <li><a href="#">Automotive</a></li>
              <li><a href="#">Architecture</a></li>
              <li><a href="#">Healthcare</a></li>
              <li><a href="#">Manufacturing</a></li>
            </ul>
          </div>
          <div class="footer-column">
            <h4>Services</h4>
            <ul>
              <li><a href="#">Managed IT Services</a></li>
              <li><a href="#">Cloud Services</a></li>
              <li><a href="#">Cybersecurity</a></li>
              <li><a href="#">IT Consulting</a></li>
            </ul>
          </div>
          <div class="footer-column">
            <h4>Resources</h4>
            <ul>
              <li><a href="#">Blog</a></li>
              <li><a href="#">Success Stories</a></li>
              <li><a href="#">Terms of Service</a></li>
              <li><a href="#">Privacy Policy</a></li>
            </ul>
          </div>
          <div class="footer-column">
            <h4>Contact</h4>
            <ul class="social-links">
              <li><a href="#">Facebook</a></li>
              <li><a href="#">Twitter</a></li>
              <li><a href="#">Youtube</a></li>
              <li><a href="#">Instagram</a></li>
            </ul>
          </div>
        </div>
        <div class="footer-bottom">
          <p>Disclaimer | Privacy Service | Corporation</p>
          <p>Copyright © 2025 Coretech| Powered by Onecontributor</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'CoretechWebsite',
  data() {
    return {
      faqs: [
        { question: 'What are Managed IT Services?' },
        { question: 'What services are included in Managed IT Services?' },
        { question: 'How can Managed IT Services benefit my business?' },
        { question: 'Is Managed IT Services suitable for small businesses?' },
        { question: 'How much do Managed IT Services cost?' },
      ],
      logos: ['Blossom', 'Umbrella', 'Vision', 'Network', 'Flash'],
      currentIndex: 0,
      intervalId: null,
      // navbar fade & hide controls
      navOpacity: 1,
      navFadeStart: 17,
      navFadeDistance: 200,
      navHidden: false,
      prevScroll: 0,
      navHideThreshold: 17,
      navShowThreshold: 17,
      // canvas particle animation state
      _particleAnimId: null,
      _particles: null,
      _heroCanvasCleanup: null,
    };
  },
  computed: {
    // duplicate logos so the track can loop seamlessly
    duplicatedLogos() {
      return [...this.logos, ...this.logos];
    },
  },
  mounted() {
    // start auto sliding every 1 second
    this.startAutoSlide();
    window.addEventListener('resize', this.resetPosition);
    // start listening for scroll to fade navbar
    window.addEventListener('scroll', this.onScroll, { passive: true });
    // ensure initial state
    this.onScroll();

    // initialize hero canvas animation
    this.initHeroCanvas();
  },
  beforeUnmount() {
    this.stopAutoSlide();
    window.removeEventListener('resize', this.resetPosition);
    window.removeEventListener('scroll', this.onScroll);

    // stop hero canvas animation
    this.stopHeroCanvas();
  },
  methods: {
    startAutoSlide() {
      // clear existing
      this.stopAutoSlide();
      const step = 1; // items
      this.intervalId = setInterval(() => {
        this.currentIndex += step;
        this.updateTrack();
      }, 3000);
    },
    stopAutoSlide() {
      if (this.intervalId) {
        clearInterval(this.intervalId);
        this.intervalId = null;
      }
    },
    resetPosition() {
      this.currentIndex = 0;
      this.updateTrack(true);
    },
    updateTrack(noTransition = false) {
      this.$nextTick(() => {
        const track = this.$refs.track;
        if (!track) return;
        const item = track.querySelector('.client-logo');
        if (!item) return;
        const itemWidth = item.offsetWidth + parseInt(getComputedStyle(item).marginRight || 0, 10);
        const translateX = -(this.currentIndex * itemWidth);
        if (noTransition) {
          track.style.transition = 'none';
        } else {
          track.style.transition = 'transform 0.6s ease';
        }
        track.style.transform = `translateX(${translateX}px)`;

        // when we've moved past the original set, reset to the start (seamless)
        if (this.currentIndex >= this.logos.length) {
          // after transition ends, snap back to 0
          setTimeout(() => {
            track.style.transition = 'none';
            track.style.transform = `translateX(0px)`;
            this.currentIndex = 0;
          }, 610);
        }
      });
    },
    // Canvas-based hero particle animation (no external libs)
    initHeroCanvas() {
      if (typeof window === 'undefined' || !this.$refs.heroCanvas) return;
      // Vue may return an array for repeated refs; pick the first canvas if so.
      const raw = this.$refs.heroCanvas;
      const canvas = Array.isArray(raw) ? raw[0] : raw;
      if (!canvas || !canvas.getContext) return;
      const ctx = canvas.getContext('2d');
      if (!ctx) return;
      const DPR = window.devicePixelRatio || 1;

      const resize = () => {
        const rect = canvas.getBoundingClientRect();
        canvas.width = Math.max(1, Math.floor(rect.width * DPR));
        canvas.height = Math.max(1, Math.floor(rect.height * DPR));
        if (ctx && ctx.setTransform) ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
      };

      const createParticles = (count) => {
        const particles = [];
        for (let i = 0; i < count; i++) {
          particles.push({
            x: Math.random() * (canvas.width / DPR),
            y: Math.random() * (canvas.height / DPR),
            vx: (Math.random() - 0.5) * 0.5,
            vy: (Math.random() - 0.5) * 0.5,
            r: 1 + Math.random() * 3,
            alpha: 0.25 + Math.random() * 0.6,
            hue: 200 + Math.random() * 80,
          });
        }
        return particles;
      };

      const onResize = () => {
        resize();
        // particle count proportional to width
        const count = Math.max(30, Math.floor((canvas.width / DPR) * 0.06));
        this._particles = createParticles(count);
      };

      window.addEventListener('resize', onResize);
      onResize();

      const draw = () => {
        if (!ctx) return;
        const w = canvas.width / DPR;
        const h = canvas.height / DPR;
        ctx.clearRect(0, 0, w, h);

        // subtle vertical gradient backdrop
        const grad = ctx.createLinearGradient(0, 0, 0, h);
        grad.addColorStop(0, 'rgba(12,18,36,0.12)');
        grad.addColorStop(1, 'rgba(0,0,0,0.28)');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, h);

        const particles = this._particles || [];
        const t = Date.now();

        // draw particles
        for (let i = 0; i < particles.length; i++) {
          const p = particles[i];
          p.x += p.vx + Math.sin((t + i * 100) * 0.0008) * 0.3;
          p.y += p.vy + Math.cos((t + i * 120) * 0.0006) * 0.3;

          if (p.x < -10) p.x = w + 10;
          if (p.x > w + 10) p.x = -10;
          if (p.y < -10) p.y = h + 10;
          if (p.y > h + 10) p.y = -10;

          // glow
          const rg = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, p.r * 6);
          rg.addColorStop(0, `hsla(${p.hue},85%,70%,${p.alpha})`);
          rg.addColorStop(0.3, `hsla(${p.hue},75%,60%,${p.alpha * 0.6})`);
          rg.addColorStop(1, `hsla(${p.hue},60%,40%,0)`);
          ctx.fillStyle = rg;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r * 6, 0, Math.PI * 2);
          ctx.fill();

          // core
          ctx.beginPath();
          ctx.fillStyle = `rgba(255,255,255,${Math.min(1, p.alpha)})`;
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }

        // lines between nearby particles
        for (let a = 0; a < particles.length; a++) {
          for (let b = a + 1; b < particles.length; b++) {
            const pa = particles[a];
            const pb = particles[b];
            const dx = pa.x - pb.x;
            const dy = pa.y - pb.y;
            const dist = Math.sqrt(dx * dx + dy * dy);
            if (dist < 90) {
              ctx.strokeStyle = `rgba(255,255,255,${0.04 * (1 - dist / 90)})`;
              ctx.lineWidth = 1;
              ctx.beginPath();
              ctx.moveTo(pa.x, pa.y);
              ctx.lineTo(pb.x, pb.y);
              ctx.stroke();
            }
          }
        }

        this._particleAnimId = requestAnimationFrame(draw);
      };

      draw();

      this._heroCanvasCleanup = () => {
        window.removeEventListener('resize', onResize);
        if (this._particleAnimId) cancelAnimationFrame(this._particleAnimId);
      };
    },

    stopHeroCanvas() {
      if (this._heroCanvasCleanup) {
        try {
          this._heroCanvasCleanup();
        } catch (e) {}
        this._heroCanvasCleanup = null;
      }
      this._particles = null;
      if (this._particleAnimId) {
        try {
          cancelAnimationFrame(this._particleAnimId);
        } catch (e) {}
        this._particleAnimId = null;
      }
    },
    // Smoothly update navbar opacity based on scroll position.
    onScroll() {
      const y = window.scrollY || window.pageYOffset || 0;
      const start = Number(this.navFadeStart) || 17;
      const distance = Number(this.navFadeDistance) || 200;

      // update opacity (fade) as before
      if (y <= start) {
        this.navOpacity = 1;
      } else {
        const progress = Math.min(1, (y - start) / distance);
        this.navOpacity = Math.max(0, 1 - progress);
      }

      // If we're at or very near the top of the page, always show the navbar
      // This prevents the navbar from remaining hidden due to previous scroll state.
      if (y <= this.navHideThreshold) {
        this.navHidden = false;
      }

      // detect scroll direction for hide/show
      const delta = y - (this.prevScroll || 0);
      // if scrolling down beyond threshold, hide nav
      if (delta > 0 && y > this.navHideThreshold) {
        this.navHidden = true;
      }
      // if scrolling up beyond threshold, show nav
      if (delta < 0 && Math.abs(delta) > this.navShowThreshold) {
        this.navHidden = false;
      }

      // store previous scroll position (clamped to >= 0)
      this.prevScroll = Math.max(0, y);
    },
  },
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.coretech-website {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  color: #333;
  background-color: #000;
  overflow-x: hidden;
  /* reserve space for fixed navbar so page content doesn't sit under it */
  padding-top: 72px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Navigation */
.navbar {
  background: #000;
  padding: 17px 0;
  position: fixed; /* stick to top of viewport */
  top: 0;
  left: 0;
  right: 0;
  width: 100%;
  z-index: 9999;
  transition: background-color 0.25s ease, box-shadow 0.25s ease, transform 0.35s cubic-bezier(0.2, 0.9, 0.2, 1);
  backdrop-filter: blur(6px);
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  width: 40px;
  height: 40px;
  background: #fff;
  border-radius: 50%;
  position: relative;
}

.logo-icon::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 2px;
  background: #000;
}

.logo-text {
  color: #fff;
  font-size: 24px;
  font-weight: 600;
}

.nav-menu {
  display: flex;
  gap: 30px;
  list-style: none;
}

.nav-menu a {
  color: #fff;
  text-decoration: none;
  font-size: 14px;
}

.contact-btn {
  /* Linear gradient from dark blue to blue at 45deg; mid-point of the gradient placed at 30% */
  background: linear-gradient(45deg, #0f3a8c 0%, #3b82f6 30%, #3b82f6 100%);
  color: #fff;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

/* Make navbar text more legible over light/white backgrounds by adding a subtle shadow. */
.logo-text,
.nav-menu a,
.nav-menu a i,
.contact-btn,
.contact-btn i {
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.55);
  transition: text-shadow 0.18s ease;
}

.contact-btn i {
  font-size: 18px;
  line-height: 1;
  display: inline-block;
  vertical-align: middle;
}

.contact-btn:hover {
  filter: brightness(0.95);
}

/* Hero Section */
.hero {
  /* background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23001122" width="1200" height="600"/></svg>');
  background-size: cover;
  background-position: center; */
  min-height: 600px;
  display: flex;
  align-items: center;
  color: #fff;
  position: relative; /* anchor absolute canvas */
}

.hero-content {
  max-width: 900px;
  text-align: left;
}

/* canvas that paints the animated background for the hero */
.hero-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 1; /* behind hero content */
  pointer-events: none;
}

.hero .hero-content {
  position: relative;
  z-index: 2; /* keep content above canvas */
}

/* Make the hero section's container align to the start (left) of the viewport
   while keeping other sections centered. This makes the hero content flush left
   but keeps the same internal max-width and padding. */
.hero > .container {
  margin: 0; /* remove auto centering for this container only */
  padding-left: 20px; /* keep some internal spacing */
  padding-right: 20px;
  max-width: 1200px; /* same max width as .container */
}

.hero-subtitle {
  color: #64b5f6;
  font-size: 12px;
  letter-spacing: 2px;
  margin-bottom: 20px;
}

.hero-title {
  font-size: 72px;
  font-weight: 700;
  line-height: 1.02;
  margin: 10px 0 30px;
  color: #fff;
  letter-spacing: -1px;
  text-wrap: balance;
}

.hero-buttons {
  display: flex;
  gap: 15px;
}

.btn {
  padding: 14px 28px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  transition: all 0.3s;
}

.btn-primary {
  background: linear-gradient(90deg, #1e3a8a 0%, #3b82f6 60%);
  color: #fff;
  border-radius: 12px;
  padding: 14px 26px;
  box-shadow: 0 6px 20px rgba(59, 91, 219, 0.25);
}

.btn-primary:hover {
  transform: translateY(-3px);
}

.btn-secondary {
  background: rgba(0, 0, 0, 0.5);
  color: #fff;
  border: 2px solid rgba(255, 255, 255, 0.4);
  border-radius: 12px;
  padding: 12px 24px;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.06);
}

/* Clients */
.clients {
  background: #000;
  padding: 40px 0;
}

.client-logos {
  display: none; /* legacy - replaced by carousel */
}

.client-logos-wrap {
  overflow: hidden;
  width: 100%;
}

.client-logos-track {
  display: flex;
  gap: 30px;
  align-items: center;
  will-change: transform;
}

.client-logo {
  flex: 0 0 auto;
  min-width: 160px;
  padding: 18px 24px;
  background: rgba(255, 255, 255, 0.03);
  color: #fff;
  border-radius: 8px;
  text-align: center;
  font-size: 18px;
  opacity: 0.85;
}

.client-logo {
  color: #666;
  font-size: 20px;
  opacity: 0.5;
}

/* What We Do */
.what-we-do {
  padding: 100px 0;
  background: #000;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-badge {
  display: inline-block;
  background: #1e3a8a;
  color: #fff;
  padding: 8px 20px;
  border-radius: 20px;
  font-size: 12px;
  letter-spacing: 1px;
  margin-bottom: 20px;
}

.section-badge.light {
  background: rgba(255, 255, 255, 0.1);
}

.section-title {
  font-size: 40px;
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.4;
  color: #fff;
}

.section-title.light {
  color: #fff;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}

.service-card {
  background: rgba(255, 255, 255, 0.05);
  padding: 40px;
  border-radius: 8px;
  text-align: center;
  transition: transform 0.3s;
  color: #fff;
}

.service-card:hover {
  transform: translateY(-10px);
}

.service-icon {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  margin: 0 auto 20px;
  border: 2px solid;
}

.service-icon i,
.capability-icon i {
  font-size: 32px;
  color: inherit;
}

.learn-more i,
.btn i {
  font-size: 16px;
  vertical-align: middle;
  margin-left: 6px;
}

.testimonial-avatar i {
  font-size: 28px;
  color: #475569;
  display: inline-block;
}

.service-icon.green {
  border-color: #10b981;
  color: #10b981;
}
.service-icon.blue {
  border-color: #3b82f6;
  color: #3b82f6;
}
.service-icon.purple {
  border-color: #8b5cf6;
  color: #8b5cf6;
}
.service-icon.orange {
  border-color: #f59e0b;
  color: #f59e0b;
}

.service-card h3 {
  font-size: 20px;
  margin-bottom: 15px;
}

/* Capabilities */
.capabilities {
  padding: 100px 0;
  background: #f8f9fa;
}

.capabilities-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.capabilities-title {
  font-size: 42px;
  line-height: 1.3;
  margin-top: 20px;
}

.text-blue {
  color: #3b82f6;
}

.capabilities-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.capability-item {
  display: flex;
  gap: 20px;
  padding: 30px;
  background: #fff;
  border-radius: 8px;
  transition: all 0.3s;
}

.capability-item:hover {
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
  background: #000;
  color: #fff;
  transform: translateY(-6px);
}

.capability-item:hover .learn-more {
  color: #fff;
}

.capability-item.highlight {
  background: #ffffff;
  color: #000000;
}

.capability-icon {
  width: 60px;
  height: 60px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  flex-shrink: 0;
}

.capability-icon.red {
  background: #fee;
  color: #ef4444;
}
.capability-icon.blue {
  background: #dbeafe;
  color: #3b82f6;
}
.capability-icon.green {
  background: #d1fae5;
  color: #10b981;
}
.capability-icon.light-blue {
  background: #3b82f6;
  color: #fff;
}
.capability-icon.purple {
  background: #ede9fe;
  color: #8b5cf6;
}
.capability-icon.info-blue {
  background: #dbeafe;
  color: #3b82f6;
}

.capability-content h3 {
  font-size: 20px;
  margin-bottom: 10px;
}

.learn-more {
  color: #3b82f6;
  text-decoration: none;
  font-size: 14px;
  font-weight: 600;
  display: inline-block;
  margin-top: 10px;
}

.learn-more.light {
  color: #fff;
}

/* Stats */
.stats {
  padding: 100px 0;
  background: #fff;
}

.stats-title {
  text-align: center;
  font-size: 40px;
  margin-bottom: 30px;
}

.tabs {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 60px;
}

.tab {
  background: transparent;
  border: none;
  color: #666;
  padding: 10px 20px;
  cursor: pointer;
  font-size: 16px;
  position: relative;
}

.tab.active {
  color: #3b82f6;
}

.tab.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: #3b82f6;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
}

.stat-card {
  text-align: center;
  padding: 40px;
  background: #f8f9fa;
  border-radius: 8px;
}

.stat-card h4 {
  font-size: 16px;
  color: #666;
  margin-bottom: 20px;
}

.stat-number {
  font-size: 72px;
  font-weight: 700;
}

.stat-number .blue {
  color: #3b82f6;
}

.stat-number .plus {
  color: #000;
  font-size: 48px;
}

/* About */
.about {
  padding: 100px 0;
  background: #1e3a8a;
  color: #fff;
}

.about-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.about-visual {
  height: 400px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 8px;
  position: relative;
}

.about-content h2 {
  font-size: 42px;
  margin: 20px 0 30px;
}

/* Industries */
.industries {
  padding: 100px 0;
  background: #1e3a8a;
  color: #fff;
  text-align: center;
}

.industries-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  margin-top: 60px;
}

.industry-card {
  cursor: pointer;
  transition: transform 0.3s;
}

.industry-card:hover {
  transform: scale(1.05);
}

.industry-image {
  height: 200px;
  background: #334155;
  border-radius: 8px;
  margin-bottom: 15px;
}

.industry-image.manufacturing {
  background: linear-gradient(135deg, #f97316 0%, #ea580c 100%);
}
.industry-image.retail {
  background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
}
.industry-image.automotive {
  background: linear-gradient(135deg, #64748b 0%, #475569 100%);
}
.industry-image.architecture {
  background: linear-gradient(135deg, #a78bfa 0%, #8b5cf6 100%);
}

.industry-card h3 {
  font-size: 20px;
}

/* Testimonials */
.testimonials {
  padding: 100px 0;
  background: #fff;
  text-align: center;
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-top: 60px;
}

.testimonial-card {
  padding: 40px;
  background: #f8f9fa;
  border-radius: 8px;
  text-align: left;
}

.testimonial-avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: #cbd5e1;
  margin-bottom: 20px;
}

.testimonial-card h4 {
  font-size: 20px;
  margin-bottom: 5px;
}

.testimonial-role {
  color: #666;
  font-size: 14px;
  margin-bottom: 15px;
}

/* FAQ */
.faq {
  padding: 100px 0;
  background: #f8f9fa;
}

.faq-container {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
}

.btn-lime {
  background: #84cc16;
  color: #fff;
}

.faq-sidebar h2 {
  font-size: 48px;
  margin: 20px 0 15px;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.faq-item {
  background: #fff;
  padding: 25px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.faq-item:hover {
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 16px;
  font-weight: 600;
}

.faq-toggle {
  color: #666;
}

/* Blog */
.blog {
  padding: 100px 0;
  background: #fff;
}

.blog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-top: 60px;
}

.blog-card {
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}

.blog-card:hover {
  transform: translateY(-5px);
}

.blog-image {
  height: 220px;
  background: #cbd5e1;
}

.blog-image.ai {
  background: linear-gradient(135deg, #0ea5e9 0%, #0284c7 100%);
}
.blog-image.aws {
  background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
}
.blog-image.healthcare {
  background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
}

.blog-card {
  padding: 0;
}

.blog-card > * {
  padding: 0 20px;
}

.blog-category {
  display: inline-block;
  color: #3b82f6;
  font-size: 12px;
  font-weight: 600;
  margin: 20px 0 10px;
  padding: 0 20px;
}

.blog-card h3 {
  font-size: 20px;
  margin-bottom: 10px;
  padding: 0 20px;
}

.blog-meta {
  color: #666;
  font-size: 13px;
  margin-bottom: 20px;
  padding: 0 20px 20px;
}

/* Location */
.location {
  padding: 100px 0;
  background: #f8f9fa;
}

.location h2 {
  text-align: center;
  font-size: 40px;
  margin-bottom: 15px;
}

.location-subtitle {
  text-align: center;
  max-width: 600px;
  margin: 0 auto 60px;
  color: #666;
}

.location-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
}

.location-item {
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  margin-bottom: 15px;
  cursor: pointer;
  transition: all 0.3s;
}

.location-item:hover {
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transform: translateX(5px);
}

.world-map {
  height: 400px;
  background: #e2e8f0;
  border-radius: 8px;
}

/* CTA */
.cta {
  padding: 100px 0;
  background: linear-gradient(135deg, #7dd3fc 0%, #60a5fa 100%);
}

.cta-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.cta-content h2 {
  font-size: 42px;
  margin-bottom: 15px;
}

.cta-buttons {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}

.btn-white {
  background: #fff;
  color: #000;
}

.cta-image {
  height: 300px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 8px;
}

/* Footer */
.footer {
  background: #000;
  color: #fff;
  padding: 80px 0 30px;
}

.footer-brand {
  margin-bottom: 60px;
}

.footer-tagline {
  color: #999;
  margin-top: 15px;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
  margin-bottom: 60px;
}

.footer-column h4 {
  font-size: 18px;
  margin-bottom: 20px;
}

.footer-column ul {
  list-style: none;
}

.footer-column ul li {
  margin-bottom: 12px;
}

.footer-column ul li a {
  color: #999;
  text-decoration: none;
  font-size: 14px;
  transition: color 0.3s;
}

.footer-column ul li a:hover {
  color: #fff;
}

.footer-bottom {
  border-top: 1px solid #333;
  padding-top: 30px;
  display: flex;
  justify-content: space-between;
  color: #666;
  font-size: 13px;
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }

  .hero-title {
    font-size: 36px;
  }

  .capabilities-grid,
  .about-container,
  .cta-container,
  .location-grid,
  .faq-container {
    grid-template-columns: 1fr;
  }

  .footer-bottom {
    flex-direction: column;
    gap: 10px;
  }
}
</style>

<!-- Global reset to remove outer gaps (must be non-scoped) -->
<style>
html,
body,
#app {
  height: 100%;
  margin: 0;
  padding: 0;
}
/* Ensure the root container fills the viewport so section backgrounds go edge-to-edge */
.coretech-website {
  min-height: 100vh;
}
</style>
