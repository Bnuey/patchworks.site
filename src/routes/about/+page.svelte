<script lang="ts">
    import Discord from "#lib/components/discord.svelte";
    import Header from "#lib/components/header.svelte";
    import TeamContainer from "#lib/components/team_container.svelte";
</script>

<main>
    <Header />
    <div class="team_desc">
        <h2>
            Patchworks is a dedicated team from diverse backgrounds with broad
            talents! We are a human-first company that cares for the craft and
            wants the best for gaming.
            <br /><br />With games always on the go, there's never a boring
            moment on the Patchworks team!
        </h2>
    </div>
    <div class="team">
        <h1>Meet the team</h1>
        <TeamContainer />
    </div>
    <div class="vbox">
        <a class="button-main" href="https://drive.google.com/file/d/1OKuIVP8GHBNfI-OtAfYYZd4l5cknDF-Q/view?usp=sharing"
            >Press Kit</a
        >
    </div>
</main>

<style>
    .team_desc {
        width: 50%;
        align-content: center;
        align-self: center;
        margin: auto;
    }
    .team {
        background-color: #f2dabc;
        padding: 20px;
    }
    .vbox {
        padding: 20px;
    }
</style>
