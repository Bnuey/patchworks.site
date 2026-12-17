<script lang="ts">
</script>

<div class="showcase">
    <video src="/toyboxers/trailer.webm" autoplay muted loop playsinline></video>

    <div class="reveal fade-only dimmer"></div>

    <div class="vbox">
        <div class="reveal-item info">
            <a
                class="title_link"
                href="https://store.steampowered.com/app/4014830/ToyBoxers/"
                target="_blank"
                rel="noopener noreferrer"
            >
                <img
                    src="/toyboxers/logo.png"
                    class="game_title"
                    alt="Game title"
                />
            </a>
            <div class="game_info">
                <h1>Free on Steam</h1>
                <h4>
                    You and 3 Friends join together and see who comes out on
                    top. Push, Shoot, Explode, and Sink your friends in short
                    3-5 minute matches. Set in a toy room, use items from around
                    the room to be the last toy standing!
                </h4>
                <a
                    class="button-secondary view"
                    href="https://store.steampowered.com/app/4014830/ToyBoxers/"
                    target="_blank"
                    rel="noopener noreferrer">Learn more</a
                >
                <a
                    class="button-secondary press"
                    href="https://drive.google.com/file/d/1l7Unl756CLEEqa5SdNDg_d9tOjXmMFqF/view?usp=sharing"
                    target="_blank"
                    rel="noopener noreferrer">Press Kit</a
                >
            </div>
        </div>
    </div>
</div>

<style>
    .showcase {
        position: relative;
        background-color: black;
        width: 100%;
        overflow: hidden;
        min-height: 60dvh;
    }

    .info {
        height: 100%;
        width: 40%;
        color: #ffe6c6;
        display: flex;
        flex-direction: column;
    }
    .title_link,
    .game_info {
        flex: 1 1 0;
        min-height: 0;
        color: inherit;
    }

    h1,
    h4 {
        color: inherit;
    }

    .game_title {
        height: 100%;
        width: 100%;
        object-fit: contain;
        object-position: left center;
        display: block;
    }
    .game_info {
        overflow: auto;
    }

    .game_info h2 {
        font-weight: bold;
    }

    video {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    
    .dimmer {
        position: absolute;
        inset: 0;
        background-color: #00000091;
    }

    
    .vbox {
        position: absolute;
        inset: 0;
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        align-items: flex-start;
        gap: 1rem;
        padding: 2rem;
        pointer-events: none;
        text-align: left;
        height: 100%;
    }

    .reveal,
    .reveal-item {
        opacity: 0;
        translate: 0 1rem;
        transition:
            opacity 0.3s ease,
            translate 0.3s ease;
    }

    .reveal.fade-only {
        translate: none;
    }

    .showcase:hover .reveal,
    .showcase:hover .reveal-item,
    .showcase:focus-within .reveal,
    .showcase:focus-within .reveal-item {
        opacity: 1;
        translate: 0 0;
    }

    .showcase:hover .reveal-item,
    .showcase:focus-within .reveal-item {
        pointer-events: auto;
    }

    @media only screen and (max-width: 600px) {
        .info {
            width: 100%;
        }
    }
    @media only screen and (min-width: 601px) {
        .info {
            width: 100%;
        }
    }
    @media only screen and (min-width: 768px) {
        main {
        }
    }
    @media only screen and (min-width: 922px) {
        .info {
            width: 40%;
        }
    }
</style>
