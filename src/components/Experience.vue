<script setup>
import Section from './Section.vue'
import ExperienceItem from './ExperienceItem.vue';
</script>

<template>
  <Section name="Experience">
<ExperienceItem 
  company="Wearebrain"
  position="General QA Engineer"
  location="Remote, Ukraine"
  period="2018 – Present"
>
  <p>
    <b>Core technologies:</b>
    Playwright, TypeScript, Selenium, Java, Postman, JMeter, Jenkins, GitHub Actions,
    PostgreSQL, MySQL, AWS, Azure, Jira, Testomat.
  </p>

  <p>
    <ul>
      <li>
        Led QA for 8+ enterprise projects in fintech, logistics, hospitality and e‑commerce, combining manual and automated testing to ensure release quality for complex web and mobile systems.
      </li>
      <li>
        Built and maintained regression automation in Java and Playwright, automating around 60% of critical regression suites and reducing testing cycle time by 3 days per release on key insurance products.
      </li>
      <li>
        Designed and executed API and performance tests (Postman, JMeter) for high‑load platforms, validating stability under 1000+ concurrent users and proactively detecting integration and performance bottlenecks before production.
      </li>
      <li>
        Tested end‑to‑end flows across web and native mobile apps (iOS/Android), including authentication (SSO/OneLogin), payments (Stripe) and content delivery, reporting clear, structured defects and driving improvements in UX and business logic.
      </li>
    </ul>
  </p>
</ExperienceItem>
  </Section>
</template>
