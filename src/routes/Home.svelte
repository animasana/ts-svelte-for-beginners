<script lang="ts">
    import { onMount } from 'svelte';
    import axios from 'axios';
    import type { MovieApiResponse, MovieProps } from '../types/MovieListTypes';
    import Movie from '../components/Movie.svelte';
    import styles from './Home.module.css';

    // 데이터를 담을 변수와 상태 변수들
    let movies: MovieProps[] = $state([] as MovieProps[]);  // 영화 목록 데이터
    let loading = $state(true);  // 데이터 로딩 상태
    let error: string | null = $state(null);  // 에러 메시지 저장 변수

    const API_URL = "https://movies-api.accel.li/api/v2/list_movies.json?minimum_rating=9.0&sort_by=year";

    // 컴포넌트가 마운트(화면에 표시)될 때 실행
    onMount(async () => {
        try {
            // 테스트용 무료 API 호출
            const response = await axios.get<MovieApiResponse>(API_URL);

            movies = response.data.data.movies;  // API 응답에서 영화 데이터 추출
        } catch (err: unknown) {
            error = (err as Error).message;   // 에러 발생 시 메시지 저장
            console.error(err);
        } finally {
            loading = false ;       // 로딩 완료
        }
    });
</script>

<!-- UI 렌더링 부분 -->
<div class={styles.container}>    
    {#if loading}
        <h1 class={styles.loader}>데이터를 불러오는 중입니다...</h1>
    {:else if error}
        <h1 class={styles.loader} style="color: red;">에러가 발생했습니다: {error}</h1>
    {:else}
        <div class={styles.movies}>    
            {#each movies as movie}        
                <Movie
                    id={movie.id} 
                    title={movie.title}
                    year={movie.year}
                    summary={movie.summary}
                    medium_cover_image={movie.medium_cover_image}
                    genres={movie.genres}
                />        
            {/each}
        </div>    
    {/if}
</div>