<script setup>
import Section from './Section.vue'
import ExperienceItem from './ExperienceItem.vue';
</script>

<template>
  <Section name="Pet WordPress projects and volunteering">
    <ExperienceItem 
      company="Inlaw - advocates lawers (Social project) "
      position="Developer, devops, QA engineer"
      location="Ierusalim, Israel"
      period="Aug. 2023 - present"
      url="https://inlaw.co.il"
      linkText="Inlaw">

      <p>
        I had the opportunity to create corporate site for friend of mine , all cycles of development, from design to deployment, were performed by me.
      </p>
    </ExperienceItem>

    <ExperienceItem 
      company="Pan Gurman - online web-shop (Personal project)" 
      position="Developer, devops, QA engineer, Product owner"
      location="Chernivtsi, Ukraine"
      period="Dec. 2025 - present"
      url="https://pangurman.com"
      linkText="Pan Gurman">

      <p>
        Site not public login="pan" password="Gurman123!" <br>
        Developed online web-shop for tea,coffee,spices sales.
        Implemented design and functionality using Elementor and Woocommerce plugins.
      </p>
    </ExperienceItem>

    <ExperienceItem 
      company="Ministry of Youth and Sports in Ukraine, Digital Department
      "
      technology="The Platform for state registries "
      position="QA Engineer, Team Member"
      location="Kyiv, Ukraine"
      period="Jan. 2026 - present">

      <p>
        As a volunteer, I am actively involved in supporting the Ministry of Youth and Sports in Ukraine. My responsibilities includes QA activities such as functional, regression and security testing of the ministry's projects.
        the online presence of the ministry and support its mission in promoting youth and sports activities across Ukraine.
      </p>
    </ExperienceItem>
  </Section>
</template>
