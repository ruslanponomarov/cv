<script setup>
import Section from './Section.vue'
import ExperienceItem from './ExperienceItem.vue';
</script>

<template>
  <Section name="Education">
    <ExperienceItem 
      company="Kharkiv National Agrarian University named after V.V. Dokuchaev"
      position="Specialist in Land Development and Organisation Science"
      location="Kharkiv, Ukraine"
      period="Sep. 2003 - Jul. 2008" />

    <ExperienceItem 
      company="Beetroot Academy"
      position="Backend Software development course (php, mysql, laravel)"
      location="Kramatorsk, Ukraine"
      period="Sep. 2017 - Jul. 2018" />

    <ExperienceItem 
      company="Mate Academy"
      position="Backend Software development course (java, mysql, spring)"
      location="online"
      period="Jun. 2022 - Feb. 2023" />
  </Section>
</template>
