<script lang="ts">
    import { resolve } from "$app/paths";
</script>
<nav>
    <a href={resolve("/")}>About</a>
    <a href={resolve("/blogs")}>Blogs</a>
    <a href={resolve("/projects")}>Projects</a>
    <a href={resolve("/photos")}>Photos</a>
</nav>

<style>
    a {
        text-decoration: none;
        color: black;
        margin-inline-end: 1rem;
    }
</style>