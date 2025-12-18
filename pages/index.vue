<template>
  <div class="container">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-background">
        <div class="hero-orb hero-orb-1"></div>
        <div class="hero-orb hero-orb-2"></div>
        <div class="hero-orb hero-orb-3"></div>
      </div>

      <div class="hero-badge">
        <span class="badge-icon">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/>
          </svg>
        </span>
        <span>Powered by AI</span>
      </div>

      <h1 class="hero-title">
        Transform Your Data Into
        <span class="text-gradient">Powerful Insights</span>
      </h1>

      <p class="hero-subtitle">
        Upload CSV, JSON, or Excel files and watch AI transform your raw data into
        stunning visualizations, interactive tables, and actionable analytics.
      </p>

      <div class="hero-actions">
        <NuxtLink to="/analyze" class="btn btn-primary btn-large">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
          </svg>
          Start Analyzing
        </NuxtLink>
        <a href="#features" class="btn btn-secondary btn-large">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <polygon points="10 8 16 12 10 16 10 8"/>
          </svg>
          See How It Works
        </a>
      </div>

      <!-- Stats -->
      <div class="hero-stats">
        <div class="stat">
          <span class="stat-value">100K+</span>
          <span class="stat-label">Rows Processed</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat">
          <span class="stat-value">4</span>
          <span class="stat-label">Chart Types</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat">
          <span class="stat-value">Real-time</span>
          <span class="stat-label">Analysis</span>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="features">
      <div class="section-header">
        <span class="section-badge">Features</span>
        <h2 class="section-title">Everything You Need to Analyze Data</h2>
        <p class="section-subtitle">
          Powerful tools that make data analysis accessible to everyone
        </p>
      </div>

      <div class="features-grid stagger-children">
        <div class="feature-card card">
          <div class="feature-icon-wrapper">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="url(#feat1)" stroke-width="1.5">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
              <polyline points="14 2 14 8 20 8"/>
              <line x1="16" y1="13" x2="8" y2="13"/>
              <line x1="16" y1="17" x2="8" y2="17"/>
              <polyline points="10 9 9 9 8 9"/>
              <defs>
                <linearGradient id="feat1" x1="4" y1="2" x2="20" y2="22">
                  <stop stop-color="#06b6d4"/><stop offset="1" stop-color="#6366f1"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
          <h3>Multiple File Formats</h3>
          <p>Seamlessly import CSV, JSON, and Excel files with drag & drop simplicity.</p>
          <div class="feature-tags">
            <span class="tag">.csv</span>
            <span class="tag">.json</span>
            <span class="tag">.xlsx</span>
          </div>
        </div>

        <div class="feature-card card">
          <div class="feature-icon-wrapper">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="url(#feat2)" stroke-width="1.5">
              <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
              <circle cx="8.5" cy="8.5" r="1.5"/>
              <polyline points="21 15 16 10 5 21"/>
              <defs>
                <linearGradient id="feat2" x1="3" y1="3" x2="21" y2="21">
                  <stop stop-color="#8b5cf6"/><stop offset="1" stop-color="#ec4899"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
          <h3>AI-Powered Analysis</h3>
          <p>Automatic data type detection, pattern recognition, and intelligent insights.</p>
          <div class="feature-tags">
            <span class="tag">Smart Detection</span>
            <span class="tag">Auto Insights</span>
          </div>
        </div>

        <div class="feature-card card">
          <div class="feature-icon-wrapper">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="url(#feat3)" stroke-width="1.5">
              <line x1="18" y1="20" x2="18" y2="10"/>
              <line x1="12" y1="20" x2="12" y2="4"/>
              <line x1="6" y1="20" x2="6" y2="14"/>
              <defs>
                <linearGradient id="feat3" x1="6" y1="4" x2="18" y2="20">
                  <stop stop-color="#10b981"/><stop offset="1" stop-color="#06b6d4"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
          <h3>Rich Visualizations</h3>
          <p>Create stunning bar, pie, line, and doughnut charts with a single click.</p>
          <div class="feature-tags">
            <span class="tag">Interactive</span>
            <span class="tag">Animated</span>
          </div>
        </div>

        <div class="feature-card card">
          <div class="feature-icon-wrapper">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="url(#feat4)" stroke-width="1.5">
              <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/>
              <defs>
                <linearGradient id="feat4" x1="3" y1="2" x2="21" y2="22">
                  <stop stop-color="#f59e0b"/><stop offset="1" stop-color="#ef4444"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
          <h3>Lightning Fast</h3>
          <p>Client-side processing delivers instant results with no server delays.</p>
          <div class="feature-tags">
            <span class="tag">Instant</span>
            <span class="tag">Private</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Use Cases Section -->
    <section class="use-cases">
      <div class="section-header">
        <span class="section-badge">Use Cases</span>
        <h2 class="section-title">Built for Every Data Challenge</h2>
        <p class="section-subtitle">
          From sales reports to customer analytics, we've got you covered
        </p>
      </div>

      <div class="use-cases-grid stagger-children">
        <div class="use-case-card card">
          <div class="use-case-icon">
            <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/>
            </svg>
          </div>
          <div class="use-case-content">
            <h3>Sales Analytics</h3>
            <p>Track revenue, identify top performers, and visualize sales trends across regions and time periods.</p>
          </div>
          <div class="use-case-arrow">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
            </svg>
          </div>
        </div>

        <div class="use-case-card card">
          <div class="use-case-icon">
            <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/>
              <path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>
            </svg>
          </div>
          <div class="use-case-content">
            <h3>Customer Insights</h3>
            <p>Analyze demographics, segment audiences, and understand customer behavior patterns.</p>
          </div>
          <div class="use-case-arrow">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
            </svg>
          </div>
        </div>

        <div class="use-case-card card">
          <div class="use-case-icon">
            <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M21.21 15.89A10 10 0 1 1 8 2.83"/><path d="M22 12A10 10 0 0 0 12 2v10z"/>
            </svg>
          </div>
          <div class="use-case-content">
            <h3>Financial Reports</h3>
            <p>Transform complex spreadsheets into clear visualizations and summary statistics.</p>
          </div>
          <div class="use-case-arrow">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
            </svg>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
      <div class="cta-card">
        <div class="cta-glow"></div>
        <h2>Ready to Unlock Your Data's Potential?</h2>
        <p>Start analyzing your data in seconds. No signup required.</p>
        <NuxtLink to="/analyze" class="btn btn-primary btn-large">
          Get Started Free
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
          </svg>
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Hero Section */
.hero {
  text-align: center;
  padding: 4rem 0 6rem;
  position: relative;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
  pointer-events: none;
}

.hero-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(60px);
  opacity: 0.5;
  animation: orbFloat 10s ease-in-out infinite;
}

.hero-orb-1 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.4) 0%, transparent 70%);
  top: -100px;
  left: -100px;
  animation-delay: 0s;
}

.hero-orb-2 {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(236, 72, 153, 0.3) 0%, transparent 70%);
  top: 50%;
  right: -50px;
  animation-delay: 2s;
}

.hero-orb-3 {
  width: 250px;
  height: 250px;
  background: radial-gradient(circle, rgba(6, 182, 212, 0.3) 0%, transparent 70%);
  bottom: -50px;
  left: 30%;
  animation-delay: 4s;
}

@keyframes orbFloat {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(30px, -30px) scale(1.1); }
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.15);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 50px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #a5b4fc;
  margin-bottom: 1.5rem;
  animation: fadeInUp 0.6s ease-out;
}

.badge-icon {
  display: flex;
  color: #6366f1;
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4rem);
  line-height: 1.1;
  margin-bottom: 1.5rem;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
  animation: fadeInUp 0.6s ease-out 0.1s backwards;
}

.text-gradient {
  display: block;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 40%, #ec4899 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: rgba(255, 255, 255, 0.6);
  max-width: 600px;
  margin: 0 auto 2.5rem;
  line-height: 1.7;
  animation: fadeInUp 0.6s ease-out 0.2s backwards;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 3rem;
  animation: fadeInUp 0.6s ease-out 0.3s backwards;
}

.btn-large {
  padding: 1rem 2rem;
  font-size: 1.05rem;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
}

.hero-stats {
  display: inline-flex;
  align-items: center;
  gap: 2rem;
  padding: 1.25rem 2rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  backdrop-filter: blur(10px);
  animation: fadeInUp 0.6s ease-out 0.4s backwards;
}

.stat {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #fff, rgba(255, 255, 255, 0.8));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-label {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.5);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-divider {
  width: 1px;
  height: 40px;
  background: linear-gradient(180deg, transparent, rgba(255, 255, 255, 0.2), transparent);
}

/* Section Common */
.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-badge {
  display: inline-block;
  padding: 0.375rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 600;
  color: #818cf8;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 1rem;
}

.section-title {
  margin-bottom: 0.75rem;
}

.section-subtitle {
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.125rem;
  max-width: 500px;
  margin: 0 auto;
}

/* Features Section */
.features {
  padding: 4rem 0;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.feature-card {
  padding: 2rem;
  text-align: left;
}

.feature-icon-wrapper {
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 14px;
  margin-bottom: 1.25rem;
}

.feature-icon {
  width: 28px;
  height: 28px;
}

.feature-card h3 {
  font-size: 1.25rem;
  margin-bottom: 0.75rem;
}

.feature-card p {
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.6;
  margin-bottom: 1rem;
}

.feature-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  padding: 0.25rem 0.75rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.7);
}

/* Use Cases Section */
.use-cases {
  padding: 4rem 0;
}

.use-cases-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 1.5rem;
}

.use-case-card {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  padding: 1.5rem;
  cursor: pointer;
}

.use-case-icon {
  flex-shrink: 0;
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2) 0%, rgba(139, 92, 246, 0.2) 100%);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 14px;
  color: #a5b4fc;
}

.use-case-content {
  flex: 1;
}

.use-case-content h3 {
  font-size: 1.125rem;
  margin-bottom: 0.375rem;
}

.use-case-content p {
  color: rgba(255, 255, 255, 0.5);
  font-size: 0.9rem;
  line-height: 1.5;
}

.use-case-arrow {
  flex-shrink: 0;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  color: rgba(255, 255, 255, 0.4);
  transition: all 0.3s ease;
}

.use-case-card:hover .use-case-arrow {
  background: rgba(99, 102, 241, 0.2);
  color: #a5b4fc;
  transform: translateX(4px);
}

/* CTA Section */
.cta {
  padding: 4rem 0 2rem;
}

.cta-card {
  position: relative;
  text-align: center;
  padding: 4rem 2rem;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.1) 0%, rgba(139, 92, 246, 0.1) 50%, rgba(236, 72, 153, 0.1) 100%);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 24px;
  overflow: hidden;
}

.cta-glow {
  position: absolute;
  top: -50%;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  height: 200px;
  background: radial-gradient(ellipse, rgba(99, 102, 241, 0.3) 0%, transparent 70%);
  pointer-events: none;
}

.cta-card h2 {
  font-size: clamp(1.5rem, 3vw, 2rem);
  margin-bottom: 0.75rem;
  position: relative;
}

.cta-card p {
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.1rem;
  margin-bottom: 2rem;
  position: relative;
}

.cta-card .btn {
  position: relative;
}

/* Responsive */
@media (max-width: 768px) {
  .hero {
    padding: 2rem 0 4rem;
  }

  .hero-stats {
    flex-direction: column;
    gap: 1rem;
  }

  .stat-divider {
    width: 60px;
    height: 1px;
  }

  .use-cases-grid {
    grid-template-columns: 1fr;
  }

  .use-case-card {
    flex-wrap: wrap;
  }

  .use-case-arrow {
    display: none;
  }
}
</style>
