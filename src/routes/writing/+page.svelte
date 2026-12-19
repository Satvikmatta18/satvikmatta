<script lang="ts">
  import Seo from "$lib/components/Seo.svelte";
  import WritingList from "./WritingList.svelte";
  import writing from "./writing.yaml";

  type WritingItem = {
    title: string;
    date: Date;
    summary: string;
    link: string;
  };

  const essays = writing.essays as WritingItem[];
</script>

<Seo title="Satvik Matta – Writing" description="Writing by Satvik Matta." />

<section class="layout-md" aria-label="Articles">
  <WritingList data={essays} />
</section>
