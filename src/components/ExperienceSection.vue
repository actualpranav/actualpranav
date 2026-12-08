<script setup lang="ts">
interface Experience {
  id: number
  role: string
  company: string
  companyUrl: string
  location: string
  period: string
  highlights: string[]
  tech: string[]
}

const experiences: Experience[] = [
  {
    id: 1,
    role: 'Software Development Engineer I',
    company: 'Swiggy',
    companyUrl: 'https://www.swiggy.com/',
    location: 'Bengaluru',
    period: 'June 2024 - Present',
    highlights: [
      'Led the notification-service workstream for Android Live Notifications and order-tracking/ETA push: owned FCM/APNs integrations and non-functional requirements, scaling notification infrastructure and downstream systems to ~300K requests/min peak throughput (Kafka partitions from 6 to 24, higher DynamoDB capacity and autoscaling limits); upgraded FCM to Firebase Admin SDK v4 with delivery-latency metrics.',
      'Co-built an LLM alert-summary generator for weekly reliability reviews that groups Opsgenie alerts with their Slack discussion into per-alert root-cause summaries, cutting weekly preparation from 4-5 hours to minutes; adopted by three other teams.',
      'Built catalog integration between a quick-commerce storefront and a paid-social ads partner (via Smartly to Meta): near-real-time sync for 2M updates/day across 13M items, reducing product-detail-page miss rate from 10% to 0% (+20,000 incremental orders/day); later extended it to a Food item-level catalog.',
      'Retired a marketing-events Lambda and consolidated delivery-partner events into a central event-processing service (batching SQS consumer, dead-letter queue, feature-flagged producer cutover), adding event- and client-level metrics across 40+ event types from 5 upstream systems at 575K events/min and cutting cloud spend by ~$430/month.',
      'Led the deprecation of two legacy notification services: containerized and migrated the customer push service to a Spring Boot application, and removed a vendor identity-resolution hop (50% fewer hops, two Kafka topics retired), cutting infrastructure costs by ~$2,100/month.',
      'Drove multi-tenancy for marketing events and push notifications (per-app routing and tenant-segregated metadata) to onboard new consumer and partner apps; authored an onboarding SOP that cut new-app setup from ~1.5 days to minutes, with the new apps generating 450K daily marketing events and 650K daily push notifications.',
      'Designed and shipped the event-driven streak-reminder pipeline behind evening at-risk and inactive-user nudges for the Buzz Money rewards campaign, which reached 10M users and delivered +9,628 incremental orders/day (+29%) and +167K incremental visits (+80%) vs. the July pre-period.'
    ],
    tech: ['Go', 'Java', 'Spring Boot', 'Kafka', 'AWS', 'DynamoDB', 'SQS', 'Lambda', 'FCM / APNs', 'Docker', 'Kubernetes', 'LLMs']
  },
  {
    id: 2,
    role: 'Backend Developer Intern',
    company: 'Fibe',
    companyUrl: 'https://www.fibe.in/about-us/',
    location: 'Pune',
    period: 'February 2024 - April 2024',
    highlights: [
      'Built a Fraud Syndicate Dashboard for fraud detection and automated customer-onboarding remarketing workflows to reduce costs.',
      'Extracted GPS location from Video KYC records to strengthen identity verification.'
    ],
    tech: ['Java', 'Spring Boot', 'SQL', 'AWS']
  },
  {
    id: 3,
    role: 'Intern',
    company: 'State Street',
    companyUrl: 'https://www.statestreet.com/us/en/about/our-story',
    location: 'Hyderabad',
    period: 'January 2023 - June 2023',
    highlights: [
      'Assisted a major Axiom V9 to V10 migration, ensuring 100% data accuracy; built a streamlined testing workflow for the QA team.'
    ],
    tech: ['Java', 'SQL', 'Axiom']
  }
]
</script>

<template>
  <section class="experience-section">
    <div class="container">
      <div class="section-header">
        <span class="mono-label section-label">// Architecture &amp; Impact</span>
        <h2 class="section-title">Where I've Worked</h2>
      </div>

      <div class="timeline-container">
        <div class="timeline-line"></div>
        
        <div class="timeline-item" v-for="exp in experiences" :key="exp.id">
          <!-- The timeline dot -->
          <div class="timeline-dot"></div>
          
          <!-- The content card -->
          <div class="timeline-content">
            <div class="timeline-header">
              <h3 class="role-title">{{ exp.role }}</h3>
              <span class="company-name">@<a :href="exp.companyUrl" target="_blank" rel="noopener noreferrer" class="company-link">{{ exp.company }}</a></span>
            </div>
            
            <div class="period-label mono-label">{{ exp.period }} &middot; {{ exp.location }}</div>
            
            <ul class="role-highlights">
              <li v-for="(item, idx) in exp.highlights" :key="idx">{{ item }}</li>
            </ul>
            
            <ul class="tech-stack-list">
              <li v-for="tag in exp.tech" :key="tag" class="tech-tag">{{ tag }}</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="credentials-grid">
        <article class="credential-card">
          <span class="mono-label credential-label">// Award</span>
          <h3 class="credential-title">Quarterly Most Valuable Player (MVP)</h3>
          <div class="credential-meta mono-label">Swiggy &middot; JAS 2026 (July&ndash;September)</div>
          <p class="credential-desc">
            For embodying the 'Take Charge' spirit, consistently prioritizing Swiggy's success, driving bold initiatives, and delivering excellence.
          </p>
        </article>

        <article class="credential-card">
          <span class="mono-label credential-label">// Education</span>
          <h3 class="credential-title">B.Tech in Computer Science</h3>
          <div class="credential-meta mono-label">VIIT, Pune &middot; July 2019 &ndash; June 2023</div>
          <p class="credential-desc">
            Vishwakarma Institute of Information Technology, Pune
          </p>
          <span class="credential-badge mono-label">CGPA 9.42</span>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.experience-section {
  background-color: var(--color-espresso); /* Continue the dark theme */
  padding: var(--spacing-xxl) 0;
  width: 100%;
}

.section-header {
  margin-bottom: var(--spacing-xl);
  text-align: left;
}

.section-label {
  color: var(--color-eau-trouble);
  display: block;
  margin-bottom: var(--spacing-xs);
}

.section-title {
  color: var(--color-nuage-de-lait);
  font-size: var(--text-h1);
  letter-spacing: -0.01em;
}

/* Timeline specific layout */
.timeline-container {
  position: relative;
  max-width: 880px;
  margin: 0 auto;
  padding-left: 20px; /* Space for the line on mobile */
}

@media (min-width: 768px) {
  .timeline-container {
    padding-left: 40px;
  }
}

/* The vertical dashed/solid line */
.timeline-line {
  position: absolute;
  top: 8px; /* Slightly offset so it starts below the first dot */
  bottom: 0;
  left: 20px; /* matches .timeline-container padding-left */
  width: 2px;
  background-color: rgba(215, 201, 184, 0.1); /* Subtle khaki */
  z-index: 1;
}

@media (min-width: 768px) {
  .timeline-line {
    left: 40px;
  }
}

.timeline-item {
  position: relative;
  padding-left: 32px; /* Space between dot and card */
  margin-bottom: var(--spacing-xl);
  opacity: 0.95;
  transition: opacity 0.3s ease;
}

@media (min-width: 768px) {
  .timeline-item {
    padding-left: 48px;
  }
}

.timeline-item:hover {
  opacity: 1;
}

.timeline-item:last-child {
  margin-bottom: 0;
}

/* The dot that sits on the line */
.timeline-dot {
  position: absolute;
  left: -5px; /* Centers the 12px dot on the 2px line based on padding */
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: var(--color-terre-cuite);
  border: 2px solid var(--color-espresso);
  z-index: 2;
  transition: transform 0.3s ease, background-color 0.3s ease;
}

.timeline-item:hover .timeline-dot {
  transform: scale(1.3);
  background-color: var(--color-camel);
}

/* The card framing the experience */
.timeline-content {
  background-color: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: clamp(20px, 4vw, 32px);
  transition: transform 0.3s ease, background-color 0.3s ease;
}

.timeline-item:hover .timeline-content {
  transform: translateX(4px);
  background-color: rgba(255, 255, 255, 0.04);
}

.timeline-header {
  display: flex;
  flex-direction: column;
  margin-bottom: 8px;
}

@media (min-width: 640px) {
  .timeline-header {
    flex-direction: row;
    align-items: baseline;
    gap: 6px;
    flex-wrap: wrap;
  }
}

.role-title {
  color: var(--color-nuage-de-lait);
  font-size: var(--text-h3);
  font-weight: 600;
  letter-spacing: -0.01em;
}

.company-name {
  color: var(--color-camel);
  font-size: var(--text-base-size);
  font-weight: 500;
}

.company-link {
  color: inherit;
  text-decoration: none;
  transition: color 0.2s ease;
}

.company-link:hover {
  color: var(--color-terre-cuite);
  text-decoration: underline;
}

.period-label {
  color: var(--color-eau-trouble);
  font-size: var(--text-small);
  margin-bottom: var(--spacing-md);
  opacity: 0.85;
}

.role-highlights {
  list-style: none;
  padding: 0;
  margin: 0 0 var(--spacing-md) 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.role-highlights li {
  position: relative;
  padding-left: 18px;
  color: var(--color-camel);
  line-height: 1.65;
  font-size: var(--text-base-size);
}

.role-highlights li::before {
  content: '›';
  position: absolute;
  left: 0;
  top: 0;
  color: var(--color-terre-cuite);
  font-weight: 700;
}

.tech-stack-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.tech-tag {
  background-color: rgba(255, 255, 255, 0.05);
  color: var(--color-eau-trouble);
  font-family: var(--font-mono);
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 4px;
  transition: color 0.2s ease, background-color 0.2s ease;
}

.timeline-item:hover .tech-tag {
  background-color: rgba(215, 201, 184, 0.1);
  color: var(--color-nuage-de-lait);
}

/* Awards & Education */
.credentials-grid {
  max-width: 880px;
  margin: var(--spacing-xl) auto 0;
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-lg);
}

@media (min-width: 768px) {
  .credentials-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.credential-card {
  background-color: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
  padding: clamp(20px, 3vw, 28px);
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.credential-card:hover {
  background-color: rgba(255, 255, 255, 0.04);
  border-color: rgba(215, 201, 184, 0.18);
}

.credential-label {
  color: var(--color-eau-trouble);
  margin-bottom: var(--spacing-xs);
}

.credential-title {
  color: var(--color-nuage-de-lait);
  font-size: var(--text-h2);
  font-weight: 600;
  line-height: 1.3;
  margin-bottom: 6px;
}

.credential-meta {
  color: var(--color-camel);
  opacity: 0.85;
  margin-bottom: var(--spacing-sm);
}

.credential-desc {
  color: var(--color-camel);
  line-height: 1.6;
  font-size: var(--text-base-size);
}

.credential-badge {
  margin-top: var(--spacing-md);
  background-color: rgba(161, 58, 30, 0.18);
  border: 1px solid rgba(161, 58, 30, 0.45);
  color: var(--color-nuage-de-lait);
  padding: 4px 10px;
  border-radius: 6px;
}
</style>
