<script lang="ts">
    let { name, headshot = "/patchworks-logo/logo.png", role, href } = $props();
</script>

<div class="vbox">
    <a {href} target="_blank" rel="noopener noreferrer">
        <img src={headshot} class="team_memeber" />
    </a>
    <h3>{name}</h3>
    <h3>{role}</h3>
</div>

<style>
    .team_memeber {
        max-width: 10em;
        aspect-ratio: 1 / 1;
        object-fit: cover; 
        object-position: center;
    }
    h3 {
        margin: 0;
        padding: 0;
    }
</style>
