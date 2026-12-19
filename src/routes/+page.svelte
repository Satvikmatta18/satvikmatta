<script lang="ts">
  import Seo from "$lib/components/Seo.svelte";
</script>

<Seo
  title="Satvik Matta"
  description="Satvik Matta works on accelerating world-action models at NVIDIA GEAR, worked on GR00T 2, and studies efficient models and inference systems."
/>

<div class="layout-md home">
  <section aria-label="About me">
    <p class="intro">
      Hi, I’m Satvik. I work on accelerating world-action models at
      <a class="link" href="https://research.nvidia.com/labs/gear/"
        >NVIDIA GEAR</a
      >, where I worked on
      <a
        class="link"
        href="https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf"
        >GR00T 2</a
      >. I also study mathematics and computer science at UC San Diego.
    </p>
    <p>
      I’m interested in the computational cost of understanding the world. How
      much intelligence can we get from the compute we have?
    </p>
    <p>
      That’s been the thread through my work: neural surrogates for physics
      simulations at
      <a class="link" href="https://x.company/">Google Moonshot</a>,
      feed-forward models for efficient 3D reconstruction at
      <a class="link" href="https://deepmind.google/">Google DeepMind</a>, and
      disaggregated inference for language models in
      <a class="link" href="https://www.nvidia.com/en-us/ai/dynamo/"
        >NVIDIA Dynamo</a
      >.
    </p>
  </section>
</div>

<style>
  .home {
    font-size: 1.0625rem;
    line-height: 1.8;
  }

  .intro {
    color: #292b28;
  }

  p + p {
    margin-top: 1.25rem;
  }
</style>
