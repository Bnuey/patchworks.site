<script lang="ts">
    import Header from "#lib/components/header.svelte";
    import HomeShowcase from "#lib/components/home_showcase.svelte";
    import TeamContainer from "#lib/components/team_container.svelte";
</script>

<main>
    <Header />
    <h2>Indie game studio based in Ontario, Canada</h2>
    <h2>Currently working on <i>Project Banker</i></h2>
    <HomeShowcase />
    <br><br><br>
    <h1>Meet The Team</h1>
    <TeamContainer />
</main>

<style>
    :global(main) {
        max-width: 100%;
        margin: 0 auto;
        text-align: center;
        align-items: center;
    }
    :global(body) {
        background-color: #ffe6c6;
    }

    :global(.hbox) {
        display: flex;
        flex-direction: row;
    }

    :global(.vbox) {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    :global(.button-main) {
        background-color: transparent;
        border-color: white;
    }
</style>
