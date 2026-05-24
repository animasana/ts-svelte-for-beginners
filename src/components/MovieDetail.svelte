<script lang="ts">  
  import styles from "./MovieDetail.module.css";
  export let title: string;
  export let year: number | undefined;
  export let description_intro: string;
  export let medium_cover_image: string;
  export let genres: string[];
  export let yt_trailer_code: string | undefined;  
</script>

<main>
    <div class={styles.movie}>
        <img src={medium_cover_image} alt={title} class={styles.movie__img} />
        <div>
            <h2 class={styles.movie__title}>{title}</h2>
            <h3 class={styles.movie__year}>{year}</h3>
            <p>{description_intro}</p>
            <ul class={styles.movie__genres}>
                {#each genres as genre}
                <li>{genre}</li>
                {/each}
            </ul>
            {#if yt_trailer_code}
                <iframe
                    width="320"
                    height="180"
                    src={`https://www.youtube.com/embed/${yt_trailer_code}`}
                    {title}
                    allowFullScreen
                ></iframe>
            {:else}
                <div class={styles.movie__iframe}>Not Available</div>
            {/if}
        </div>
        <a href="/">← Back</a>
    </div>
</main>
