<template>
  <section class="about">
    <h2 class="section-title">About Me</h2>
    <div class="about-text">
      <p>
        I'm building toward deployment, product, and strategy roles at companies putting AI to work,
        with a particular interest in evals, where I'd like to help build and run the programs that
        test how models hold up. My background spans engineering design, strategic deployment, and
        go-to-market — an engineering degree from Brown, McKinsey in New York, and a TechnoServe
        fellowship in Nairobi — and this fall I've been building the technical side through a
        research project on adversarial transfer attacks. The projects below are a mix of products I
        built myself to solve problems I see in my daily life, mostly powered by Claude Code and the
        AI tools I keep learning about, along with research and data work from my coursework at
        Yale.
      </p>
      <p>
        Outside of that, I co-lead the SOM Run Club, have strong opinions about New Haven pizza, and
        keep a Letterboxd account I take perhaps too seriously.
      </p>
    </div>
  </section>
</template>

<script setup lang="ts"></script>

<style scoped>
.section-title {
  margin: 0 0 var(--space-6);
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.01em;
  color: var(--color-text);
}

.about-text {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

p {
  margin: 0;
  color: var(--color-text-secondary);
  line-height: 1.75;
  font-size: 1rem;
}

@media (max-width: 640px) {
  .section-title {
    font-size: 1.3rem;
    margin-bottom: var(--space-4);
  }

  p {
    font-size: 0.98rem;
    line-height: 1.65;
  }
}
</style>
