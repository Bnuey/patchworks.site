<script lang="ts">
    const logo: string = "/patchworks-logo/logo.png";
</script>

<div class="header">
    <div class="header_left">
        <a href="/"><h2>Home</h2></a>
        <a href="/games"><h2>Games</h2></a>
        <a href="/team"><h2>Meet The Team</h2></a>
        <a href="/contact"><h2>Contact</h2></a>
        <a href="/about"><h2>About</h2></a>
    </div>
    <div class="header_center">
        <a href="/">
            <img src={logo} class="logo" alt="logo" />
        </a>
    </div>
    <div class="header_right"></div>
</div>

<style>
    .header {
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        align-items: center;
        background-color: #F2DABCFF;
        padding: 20px;
    }
    .logo {
        width: 10em;
        height: 10em;
    }
    .header_left {
        display: flex;
        justify-content: flex-start;
        gap: 1em;
    }
    .header_right {
        display: flex;
        justify-content: flex-end;
    }
</style>
