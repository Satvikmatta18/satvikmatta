<script lang="ts">
  import Seo from "$lib/components/Seo.svelte";
  import { photos } from "./photos";

  const rows = [
    photos.slice(0, 1),
    photos.slice(1, 4),
    photos.slice(4, 6),
    photos.slice(6, 8),
    photos.slice(8, 10),
  ].map((photos) => ({
    photos,
    ratio: photos.reduce((sum, photo) => sum + photo.width / photo.height, 0),
  }));
</script>

<Seo title="Satvik Matta – Photos" description="Photographs by Satvik Matta." />

<section class="layout-md" aria-label="Photographs">
  <div class="gallery">
    {#each rows as row, rowIndex}
      <div class="photo-row">
        {#each row.photos as photo (photo.src)}
          <a
            class="photo"
            style={`flex-grow: ${photo.width / photo.height}`}
            href={photo.src}
            target="_blank"
            rel="noopener"
          >
            <img
              src={photo.src}
              srcset={`${photo.smallSrc} ${photo.smallWidth}w, ${photo.src} ${photo.width}w`}
              sizes={`(max-width: 480px) calc(100vw - 48px), (min-width: 704px) ${Math.ceil(
                (640 * photo.width) / photo.height / row.ratio
              )}px, ${Math.ceil(
                (100 * photo.width) / photo.height / row.ratio
              )}vw`}
              alt={photo.alt}
              width={photo.width}
              height={photo.height}
              loading={rowIndex === 0 ? "eager" : "lazy"}
              decoding="async"
            />
          </a>
        {/each}
      </div>
    {/each}
  </div>
</section>

<style>
  .gallery {
    --photo-gap: 16px;
    display: grid;
    gap: var(--photo-gap);
  }

  .photo-row {
    display: flex;
    align-items: flex-start;
    gap: var(--photo-gap);
  }

  .photo {
    display: block;
    flex-basis: 0;
    min-width: 0;
  }

  .photo:focus-visible {
    outline-offset: -4px;
    border-radius: 0;
  }

  img {
    display: block;
    width: 100%;
    height: auto;
  }

  @media (max-width: 480px) {
    .photo-row {
      display: grid;
    }
  }
</style>
