<script lang="ts">
    import { onMount } from "svelte";
    import axios from "axios";
    import MovieDetail from "../components/MovieDetail.svelte";
    import type {
        MovieDetailResponse,
        MovieDetailProps,
    } from "../types/MovieDetailTypes";
    import styles from "./Detail.module.css";

    let { id } = $props(); // URL에서 영화 ID를 받아옴

    let movieDetail: MovieDetailProps = $state({} as MovieDetailProps);
    let loading = $state(true); // 데이터 로딩 상태
    let error: string | null = $state(null); // 에러 메시지 저장 변수

    onMount(async () => {
        try {
            // API 호출
            const response = await axios.get<MovieDetailResponse>(
                `https://movies-api.accel.li/api/v2/movie_details.json?movie_id=${id}`,
            );
            movieDetail = response.data.data.movie; // API 응답에서 영화 상세 데이터 추출
        } catch (err: unknown) {
            error = (err as Error).message; // 에러 발생 시 메시지 저장
            console.error("MovieDetail:", err);
        } finally {
            loading = false; // 로딩 완료
        }
    });
</script>

<main>
    <div class={styles.container}>
        {#if loading}
            <h1 class={styles.loader}>데이터를 불러오는 중입니다...</h1>
        {:else if error}
            <h1 class={styles.loader} style="color: red;">
                에러가 발생했습니다: {error}
            </h1>
        {:else}
            <MovieDetail
                title={movieDetail.title}
                year={movieDetail.year}
                description_intro={movieDetail.description_intro}
                medium_cover_image={movieDetail.medium_cover_image}
                genres={movieDetail.genres}
                yt_trailer_code={movieDetail.yt_trailer_code}
            />
        {/if}
    </div>
</main>
