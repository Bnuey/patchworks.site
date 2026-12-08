<script lang="ts">
    import TeamMember from "./team_member.svelte";

    let { name, headshot = "/patchworks-logo/logo.png", role } = $props();
</script>

<div class="team_container">
    <TeamMember name="Jayden Wisneiwski" role="Team Lead, Game Director" />
    <TeamMember name="Ashley Hacker" role="Programming Lead" />
    <TeamMember name="Chris Black" role="Art Lead" />
    <TeamMember name="Heather Richardson" role="Design Lead" />
    <TeamMember name="Eric Riches" role="Sound Lead" />
    <TeamMember name="Jonah Gibson" role="Programmer, Weapons" />
    <TeamMember name="Ryan Steele" role="Programmer, Room Generation" />
    <TeamMember name="Aiden Cacoilo" role="3D Artist, Animator" />
    <TeamMember name="Aiden Demacio" role="3D Artist, Weapons" />
    <TeamMember name="Chase Seams" role="Music" />
</div>

<style>
    .team_container {
        display: grid;
        grid-template-columns: repeat(5, 1fr); /* 2 rows of 4 */
        flex-direction: row;
        gap: 1rem;
    }

    @media (max-width: 800px) {
        .team_container {
            grid-template-columns: repeat(2, 1fr);
        }
    }
</style>
