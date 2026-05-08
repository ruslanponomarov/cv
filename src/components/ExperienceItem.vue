<script setup>
defineProps({
  company: {
    type: String,
    required: true
  },
  technology: {
    type: String,
    required: true
  },
  position: {
    type: String,
    required: true
  },
  location: {
    type: String,
    required: true
  },
  url: {
    type: String,
    required: false
  },
  linkText: {
    type: String,
    required: false
  },
  login: {
    type: String,
    required: false
  },
  password: {
    type: String,
    required: false
  },
  period: {
    type: String,
    required: true
  }
})
</script>

<template>
  <div class="mb-5">
    <div class="d-flex justify-content-between fs-5">
      <div class="fw-bold">
        <span v-if="linkText">
          <a :href="url" target="_blank" class="text-decoration-none text-color-red">{{ linkText }}</a>{{ company.slice(linkText.length) }}
        </span>
        <span v-else-if="url">
          <a :href="url" target="_blank" class="text-decoration-none text-color-red">{{ company }}</a>
        </span>
        <span v-else>{{ company }}</span>
      </div>
      <div class="fw-lighter fst-italic text-color-red text-end">
        {{ location }}
      </div>
    </div>
    <div class="d-flex justify-content-between fs-6 text-muted mb-2">
      <div>
        {{ position }}
      </div>
      <div class="fw-lighter fst-italic text-end">
        {{ period }}
      </div>
      
    </div>
    <slot></slot>
  </div>
</template>
