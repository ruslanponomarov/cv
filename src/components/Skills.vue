<script setup>
import Section from './Section.vue'
</script>

<template>
  <Section name="Skills">
    <table class="fs-6">
      <tbody>
        <tr>
          <th>Testing</th>
          <td>
            TypeScript (Playwright), Java (Selenide, Selenium), JavaScript/PHP,
            SQL (PostgreSQL, MySQL).
          </td>
        </tr>
        <tr>
          <th>Tooling</th>
          <td>
            Playwright, Selenium, Selenide, Postman, Swagger, JMeter, BlazeMeter,
            Jenkins, GitHub Actions, Jira, TestRail / Testomat.io, Git, AWS, Azure.
          </td>
        </tr>
        <tr>
          <th>Expertise</th>
          <td>
            Test automation (web & API), end‑to‑end and regression testing,
            performance/load testing, CI/CD integration, web & mobile QA (iOS/Android),
            data validation and migrations, payment flows (Stripe), cross‑browser
            and localization testing in distributed Agile teams.
          </td>
        </tr>
      </tbody>
    </table>
  </Section>
</template>

<style scoped>
th, td {
  vertical-align: top;
  padding: 0;
}

th {
  text-align: right;
}

td {
  padding-left: 2em;
}
</style>
