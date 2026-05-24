<script lang="ts">
    import styles from "./Movie.module.css";
    
    export let id: number | undefined;
    export let title: string;
    export let year: number;
    export let summary: string;
    export let medium_cover_image: string;
    export let genres: string[];  
</script>

<div class={styles.movie}>
    <img src={medium_cover_image} alt={title} class={styles.movie__img} />
    <div>
        <h2 class={styles.movie__title}>
        <a href={`/movie/${id}`}>
            {title}
        </a>
        </h2>
        <h3 class={styles.movie__year}>{year}</h3>
        <p>{summary.length > 256 ? `${summary.slice(0, 256)}...` : summary}</p>
        <ul class={styles.movie__genres}>
            {#each genres as genre}
                <li>{genre}</li>
            {/each}
        </ul>
    </div>
</div>
