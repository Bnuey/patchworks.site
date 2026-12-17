<script lang="ts">
    import TeamMember from "./team_member.svelte";
</script>

<div class="team_container">
    <TeamMember name="Jayden Wisneiwski" role="Game Director" headshot="/team/JaydenWisniewski_Headshot.webp" href="https://www.linkedin.com/in/jayden-wisniewski-363b431a3/"/>
    <TeamMember name="Ashley Hacker" role="Programming Lead" headshot="/team/AshleyHacker_Headshot.webp" href="https://www.linkedin.com/in/ashley-hacker-b0327333b/"/>
    <TeamMember name="Chris Black" role="Art Lead" headshot="/team/ChrisBlack_Headshot.webp" href="https://www.linkedin.com/in/chris-black733/"/>
    <TeamMember name="Heather Richardson" role="Design Lead" headshot="/team/HeatherRichardson_Headshot.webp" href="https://www.linkedin.com/in/heather-richardson-6b853935b/"/>
    <TeamMember name="Eric Riches" role="Sound Lead" headshot="/team/EricRiches_Headshot.webp" href="https://www.linkedin.com/in/eric-riches-271b6b254/"/>
    <TeamMember name="Jonah Gibson" role="Programmer" headshot="/team/JonahGibson_Headshot.webp" href="https://www.linkedin.com/in/jonah-gibson-404596306/"/>
    <TeamMember name="Ryan Steele" role="Programmer" headshot="/team/RyanSteele_Headshot.webp" href="https://www.linkedin.com/in/ryan-steele-05b907403/"/>
    <TeamMember name="Aiden Cacoilo" role="3D Animator" headshot="/team/AidanCacoilo_Headshot.webp" href="https://www.linkedin.com/in/aidan-cacoilo-6928852b7/"/>
    <TeamMember name="Aiden Demacio" role="3D Artist" headshot="/team/AidenDemacio_Headshot.webp" href="https://www.linkedin.com/in/aiden-demacio-8691a629b/"/>
    <TeamMember name="Chase Seams" role="Music" headshot="/team/ChaseSeams_NOTHEADSHOT.webp" href="https://www.instagram.com/ctngbutterflies/"/>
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
