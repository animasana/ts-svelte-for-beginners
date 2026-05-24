<script lang="ts">
    import { Route, router } from "tinro";
    import Home from "./routes/Home.svelte";
    import Detail from "./routes/Detail.svelte";

    router.base("/ts-svelte-for-beginners");
</script>

<main>
    <Route path="/">
        <Home />
    </Route>
    <Route path="/movie/:id" let:params>
        <Detail id={params.id} />
    </Route>
    <Route path="/hello">
        <h1>Hello, Svelte!</h1>
    </Route>
</main>
