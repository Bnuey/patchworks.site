<script lang="ts">
    import Discord from "./discord.svelte";

    const logo: string = "/patchworks-logo/logo.png";
</script>

<div class="header">
    <div class="header_left">
        <a class="button-main" href="/"> <h3>Home</h3></a>
        <a class="button-main" href="/contact"> <h3>Contact</h3></a>
        <a class="button-main" href="/about"> <h3>About</h3></a>
    </div>
    <div class="header_center">
        <a href="/">
            <img src={logo} class="logo" alt="logo" />
        </a>
    </div>
    <div class="header_right">
        <Discord />
    </div>
</div>

<style>
    .header {
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        align-items: center;
        background-color: #f2dabcff;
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

    @media only screen and (max-width: 600px) {
        .logo {
            width: 6em;
            height: 6em;
        }
        .header {
            display: grid;
            grid-template-columns: 1fr auto 1fr;
            align-items: center;
            background-color: #f2dabcff;
            padding: 20px;
        }
        :global(h3) {
            font-size: .5rem;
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
    }
    @media only screen and (min-width: 601px) {
        .logo {
            width: 8em;
            height: 8em;
        }
    }
    @media only screen and (min-width: 768px) {
        .logo {
            width: 8em;
            height: 8em;
        }
    }
    @media only screen and (min-width: 922px) {
        .logo {
            width: 10em;
            height: 10em;
        }
    }
</style>
