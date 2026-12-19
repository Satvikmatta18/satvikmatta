<script lang="ts">
  import { formatTime } from "$lib/utils";

  type Writing = {
    title: string;
    date: Date;
    summary: string;
    link: string;
  };

  export let data: Writing[];
</script>

<div class="articles">
  {#each data as item}
    <a class="article-link" href={item.link}>
      <span>{item.title}</span>
      <time datetime={formatTime("%Y-%m-%d", item.date)}>
        {formatTime("%Y", item.date)}
      </time>
    </a>
  {/each}
</div>

<style>
  .articles {
    display: grid;
    gap: 1rem;
  }

  .article-link {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 0.375rem 0;
    color: #292b28;
    font-size: 1.0625rem;
    line-height: 1.6;
  }

  .article-link:hover span {
    text-decoration: underline;
    text-underline-offset: 5px;
  }

  time {
    flex-shrink: 0;
    font-size: 0.8125rem;
    color: #81817b;
  }
</style>
