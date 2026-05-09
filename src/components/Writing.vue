<script setup>
import Section from './Section.vue'
import ExperienceItem from './ExperienceItem.vue';
</script>

<template>
<Section name="Projects">
  <ExperienceItem 
    company="Wearebrain"
    position="General QA Engineer"
    location="Remote, Ukraine"
    period="2018 – Present"
  >
    <p>
      Over the years at Wearebrain I have led QA across multiple long‑term web and mobile projects in fintech, logistics, hospitality, media and education domains.
    </p>

    <p>
      <ul>
        <li>
          <b>1. Tadaah (2024 – 2026)</b> – B2B/B2C freelancer platform with multi‑tenant architecture.  
          Designed and executed end‑to‑end test suites for registration, profiles and payment flows, tested 50+ REST endpoints with Postman, and performed performance/load testing with JMeter for 1000+ concurrent users while monitoring production issues via New Relic.
        </li>
        <li>
          <b>2. EHL Talent Matching Platform (2023 – 2024)</b> – native mobile app for hospitality job matching.  
          Validated matching algorithm across 200+ scenarios, tested OneLogin SSO, push notifications (job alerts, status updates) and conducted full regression testing on iOS and Android.
        </li>
        <li>
          <b>3. Risk Desk Insurance Platform (2022 – 2023)</b> – professional liability insurance system.  
          Automated ~60% of regression tests with Java‑based UI automation, reduced regression cycle by 3 days, validated dynamic pricing engine and document generation for policies and contracts.
        </li>
        <li>
          <b> Example Playwright Smoke Tests: https://rockgoat.github.io/tip-used-tests/</b>
          <b>4. TIP Group Logistics Platform (2022 – 2026)</b> – multi‑language transportation management.  
          Performed API testing for headless Drupal CMS with Next.js frontend, validated localization for 5+ languages and executed functional, non‑functional and security testing of booking and fleet modules.
        </li>
        <li>
          <b>5. International Council for Commercial Arbitration (2020 – 2022)</b> – membership payment platform.  
          Validated migration of 5000+ member records, designed test strategy for membership lifecycle, and tested Stripe‑based subscriptions, invoicing and refunds.
        </li>
        <li>
          <b>6. NOC*NSF Dutch Olympic Committee Portal (2019 – 2020)</b> – large‑scale athlete registry.  
          Tested complex multi‑step registration, automated ID validation pipeline (Azure Functions, Service Bus) and contract/document workflows between frontend and Azure backend services.
        </li>
        <li>
          <b>7. Beautiful News Media Platform (2019)</b> – positive news website.  
          Conducted UI/UX, cross‑browser and cross‑platform testing, and validated editorial content workflows and publishing pipelines.
        </li>
        <li>
          <b>8. Theoptimal.me Platform (2018 – 2020)</b> – self‑improvement platform for aging population.  
          Tested web and native mobile apps, validated Drupal API integration with mobile, Stripe payments for courses/subscriptions and helped refine business logic based on user flow testing.
        </li>
      </ul>
    </p>
  </ExperienceItem>
</Section>
</template>
