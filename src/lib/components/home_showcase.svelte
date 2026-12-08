<script lang="ts">
</script>

<div class="showcase">
    <video src="/toyboxers/trailer.mp4" autoplay muted loop playsinline></video>

    <div class="reveal fade-only dimmer" />

    <div class="vbox">
        <div class="reveal title">
            <h1>Toyboxers!</h1>
        </div>

        <div class="reveal actions">
            <button class="button-main">Learn more</button>
        </div>
    </div>
</div>

<style>
    .showcase {
        position: relative;
        background-color: black;
        width: 100%;
        overflow: hidden;
        min-height: 60dvh; /* 40% of the visible screen height */
    }

    video {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        object-fit: cover; /* fills the div, crops instead of stretching */
    }

    .reveal {
        position: absolute;
        opacity: 0;
        translate: 0 1rem;
        transition:
            opacity 0.3s ease,
            translate 0.3s ease;
        pointer-events: none; /* hidden items shouldn't catch clicks */
    }

    .reveal.fade-only {
        translate: none; /* cancels the slide */
    }

    .showcase:hover .reveal,
    .showcase:focus-within .reveal {
        opacity: 1;
        translate: 0 0;
        pointer-events: auto;
    }

    .vbox {
        align-items: flex-start;
    }
    .dimmer {
        background-color: #0000003f;
        height: 100%;
        width: 100%;
    }
</style>
