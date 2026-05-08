<template>
  <div class="container section text-center">
    <h1 class="display-1">
      <span class="fw-lighter">Ruslan</span> <span class="fw-bold">Ponomarov</span>
    </h1>
    <div class="fs-5 text-color-red">QA Engineer</div>
    <div class="fs-6">
      <span class="contact"><i class="bi bi-telephone-fill align-middle"></i> <a class="link-unstyled" href="tel:+380968183094" target="_blank">+380 96 818 3094</a></span>
      <span class="mx-3 separator">|</span>
      <span class="contact"><i class="bi bi-envelope-fill align-middle"></i> <a class="link-unstyled" href="mailto:goverla19km@gmail.com" target="_blank">goverla19km@gmail.com</a></span>
      <span class="mx-3 separator">|</span>
      <span class="contact"><i class="bi bi-github align-baseline"></i> <a class="link-unstyled" href="https://github.com/rockGoat" target="_blank">rockGoat</a></span>
      <span class="mx-3 separator">|</span>
      <span class="contact"><i class="bi bi-linkedin align-baseline"></i> <a class="link-unstyled" href="https://www.linkedin.com/in/ruslan-ponomarov-274b2416a/" target="_blank">Ruslan Ponomarov</a></span>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@import "../../node_modules/bootstrap/scss/functions";
@import "../../node_modules/bootstrap/scss/variables";
@import "../../node_modules/bootstrap/scss/mixins";

.section {
  margin-bottom: 2em;
}

.separator {
  display: none;
}

.contact {
  display: block;
}

@include media-breakpoint-up(md) {
  .separator, .contact {
    display: inline;
  }
}

a.link-unstyled {
  color: inherit;
  text-decoration: inherit;

  &:hover, &:focus {
    text-decoration: underline;
  }
}
</style>
