<script lang="ts">
    let { name, headshot = "/patchworks-logo/logo.png", role } = $props();
</script>

<div class="vbox">
    <img src={headshot} class="team_memeber" />
    <h3>{name}</h3>
    <h3>{role}</h3>
</div>

<style>
    .team_memeber {
        max-width: 10em;
    }
    h3 {
        margin: 0;
        padding: 0;
    }
</style>
