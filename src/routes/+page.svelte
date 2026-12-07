<script>
    import { onMount } from 'svelte';

    // Erstellt 120 Sterne mit unterschiedlichen Positionen und Größen.
    const stars = Array.from({ length: 120 }, (_, i) => ({
        x: (i * 137 + i * i * 17) % 800,
        y: (i * 83 + i * i * 11) % 600,
        radius: i % 10 === 0 ? 1.5 : 0.7,
        opacity: 0.2 + (i % 5) * 0.15
    }));

    // Kurze Informationen zu den acht Planeten.
    const planets = [
        { name: 'Mercury', type: 'Terrestrial planet', description: 'The smallest planet and the closest to the Sun.', x: 465, y: 300, radius: 5 },
        { name: 'Venus', type: 'Terrestrial planet', description: 'A thick atmosphere traps heat, making Venus the hottest planet.', x: 346, y: 228, radius: 9 },
        { name: 'Earth', type: 'Terrestrial planet', description: 'Our home planet, with oceans of liquid water and known life.', x: 469, y: 392, radius: 10 },
        { name: 'Mars', type: 'Terrestrial planet', description: 'The red planet, colored by iron oxides on its surface.', x: 284, y: 387, radius: 7 },
        { name: 'Jupiter', type: 'Gas giant', description: 'The largest planet, with distinctive cloud bands and enormous storms.', x: 544, y: 192, radius: 22 },
        { name: 'Saturn', type: 'Gas giant', description: 'Famous for its extensive rings made mainly of ice and rock.', x: 228, y: 171, radius: 18 },
        { name: 'Uranus', type: 'Ice giant', description: 'A pale blue-green planet that rotates on its side.', x: 547, y: 496, radius: 12 },
        { name: 'Neptune', type: 'Ice giant', description: 'The most distant planet, with powerful winds and a cold atmosphere.', x: 180, y: 465, radius: 12 }
    ];
    let selectedIndex = $state(2);
    let zoomed = $state(false);
    /** @type {number | null} */
    let hoveredIndex = $state(null);
    let selectedPlanet = $derived(planets[selectedIndex]);
    let previewRadius = $derived(selectedPlanet.radius * (selectedPlanet.name === 'Saturn' ? (zoomed ? 2 : 3) : (zoomed ? 1.25 : 2)));
    let previewBox = $derived(`${selectedPlanet.x - previewRadius} ${selectedPlanet.y - previewRadius} ${previewRadius * 2} ${previewRadius * 2}`);

    // Speichert den aktuellen Zustand der Animation.
    let isPaused = $state(false);
    let speed = $state(1);
    let showOrbits = $state(true);
    // Berücksichtigt die Systemeinstellung für reduzierte Bewegung.
    onMount(() => {
        if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) isPaused = true;
    });
    /** @type {SVGSVGElement} */
    let solarSvg;

    // Ermöglicht die Auswahl auch mit der Tastatur.
    function selectWithKeyboard(/** @type {KeyboardEvent} */ event, /** @type {number} */ index) {
        if (event.key === 'Enter' || event.key === ' ') {
            event.preventDefault();
            selectedIndex = index;
        }
    }

    // Ändert die Geschwindigkeit, ohne die aktuelle Position zu verändern.
    function setSpeed(/** @type {number} */ value) {
        speed = value;
        solarSvg?.querySelectorAll('.orbit-motion, .orbit-content').forEach((element) => {
            element.getAnimations().forEach((animation) => animation.updatePlaybackRate(value));
        });
    }

    // Setzt die Umlaufbahnen auf ihre Startposition zurück.
    function resetSimulation() {
        setSpeed(1);
        solarSvg?.querySelectorAll('.orbit-motion, .orbit-content').forEach((element) => {
            element.getAnimations().forEach((animation) => { animation.currentTime = 0; });
        });
        isPaused = false;
        showOrbits = true;
        zoomed = false;
        selectedIndex = 2;
    }
</script>

<svelte:head>
    <title>ORBIT – Solar System Explorer</title>
</svelte:head>

<!-- Kopfbereich der Webseite -->
<div class="min-h-screen bg-[#080b17] text-slate-100">
<header class="mx-auto flex max-w-7xl items-center justify-between border-b border-white/10 px-5 py-5 sm:px-8">
    <a href="#explore" class="flex items-center gap-3 font-semibold tracking-[0.28em]">
        <svg viewBox="0 0 40 40" class="size-9" aria-hidden="true"><circle cx="20" cy="20" r="7" fill="#a99aff"/><ellipse cx="20" cy="20" rx="18" ry="9" transform="rotate(-35 20 20)" fill="none" stroke="#a99aff" stroke-width="1.5"/></svg>
        ORBIT
    </a>
</header>

<!-- Hauptbereich der Webseite -->
<main id="explore" class="mx-auto max-w-7xl px-4 py-8 sm:px-8 sm:py-12">
    <section class="mb-8">
        <p class="mb-3 text-xs font-semibold uppercase tracking-[0.25em] text-violet-300">The Solar System</p>
        <h1 class="text-4xl font-semibold tracking-tight sm:text-5xl">Beyond our world<span class="text-violet-300">.</span></h1>
        <p class="mt-3 max-w-xl text-sm leading-relaxed text-slate-400 sm:text-base">Explore eight planets, follow their orbits and discover what makes each world unique.</p>
    </section>
    <div class="grid items-start gap-5 lg:grid-cols-[minmax(0,1fr)_320px]">
    <section class="min-w-0 overflow-hidden rounded-2xl border border-white/10 bg-[#0d1225] shadow-2xl">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 px-5 py-4"><div><p class="text-xs tracking-widest text-violet-300">LIVE SIMULATION</p><h2 class="mt-1 font-medium">Solar system</h2></div><span class="rounded-full bg-white/5 px-3 py-1 text-xs text-slate-300">{isPaused ? 'Paused' : 'Running'} · 2D view</span></div>

<!-- SVG-Bereich für das Sonnensystem -->
<svg
    viewBox="0 0 800 600"
    class="block h-auto w-full"
    class:paused={isPaused}
    bind:this={solarSvg}
    role="group"
    aria-label="Interactive Solar System"
>

<!-- Farbverläufe für die Sonne und die inneren Planeten -->
<defs>
    <!-- Leuchteffekt der Sonne und ein dezenter Weltraumhintergrund -->
    <radialGradient id="spaceGradient">
        <stop offset="0%" stop-color="#202448" />
        <stop offset="100%" stop-color="#080c1c" />
    </radialGradient>
    <radialGradient id="sunHalo">
        <stop offset="0%" stop-color="#ffb52e" stop-opacity="0.35" />
        <stop offset="100%" stop-color="#ffb52e" stop-opacity="0" />
    </radialGradient>
    <radialGradient id="sunGradient" cx="35%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#FFF5B5" />
        <stop offset="100%" stop-color="#F59E0B" />
    </radialGradient>

    <radialGradient id="mercuryGradient" cx="35%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#D4D4D4" />
        <stop offset="100%" stop-color="#525252" />
    </radialGradient>

    <radialGradient id="venusGradient" cx="35%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#FFE4B5" />
        <stop offset="100%" stop-color="#A16207" />
    </radialGradient>

    <radialGradient id="earthGradient" cx="35%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#7DD3FC" />
        <stop offset="100%" stop-color="#1E3A8A" />
    </radialGradient>

    <radialGradient id="marsGradient" cx="35%" cy="30%" r="70%">
        <stop offset="0%" stop-color="#FB923C" />
        <stop offset="100%" stop-color="#7F1D1D" />
    </radialGradient>

    <!-- Farbverläufe für die äußeren Planeten -->
<radialGradient id="jupiterGradient" cx="35%" cy="30%" r="70%">
    <stop offset="0%" stop-color="#F5D6B3" />
    <stop offset="50%" stop-color="#C9A27E" />
    <stop offset="100%" stop-color="#76523C" />
</radialGradient>

<radialGradient id="saturnGradient" cx="35%" cy="30%" r="70%">
    <stop offset="0%" stop-color="#FFF1C2" />
    <stop offset="100%" stop-color="#A58B50" />
</radialGradient>

<radialGradient id="uranusGradient" cx="35%" cy="30%" r="70%">
    <stop offset="0%" stop-color="#CFFAFE" />
    <stop offset="100%" stop-color="#378A9D" />
</radialGradient>

<radialGradient id="neptuneGradient" cx="35%" cy="30%" r="70%">
    <stop offset="0%" stop-color="#93C5FD" />
    <stop offset="100%" stop-color="#1E3A8A" />
</radialGradient>
</defs>

    <!-- Hintergrund des Sonnensystems -->
    <rect x="0" y="0" width="800" height="600" fill="url(#spaceGradient)" />

    <!-- Sterne im Hintergrund -->
<g>
    {#each stars as star}
        <circle
            cx={star.x}
            cy={star.y}
            r={star.radius}
            fill="white"
            opacity={star.opacity}
        />
    {/each}
</g>

    <!-- Umlaufbahnen der acht Planeten -->
    <g fill="none" stroke="#334155" stroke-width="1" visibility={showOrbits ? 'visible' : 'hidden'}>
        <circle cx="400" cy="300" r="65" />
        <circle cx="400" cy="300" r="90" />
        <circle cx="400" cy="300" r="115" />
        <circle cx="400" cy="300" r="145" />
        <circle cx="400" cy="300" r="180" />
        <circle cx="400" cy="300" r="215" />
        <circle cx="400" cy="300" r="245" />
        <circle cx="400" cy="300" r="275" />
    </g>

<!-- Sonne in der Mitte des Sonnensystems -->
<circle cx="400" cy="300" r="65" fill="url(#sunHalo)" pointer-events="none" />
<circle cx="400" cy="300" r="40" fill="url(#sunGradient)" />

<!-- Animierte Umlaufbahn des Merkurs -->
<g class="orbit-motion" style="--duration: 8s; --planet-x: 465px; --planet-y: 300px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Mercury" aria-pressed={selectedIndex === 0}
        onclick={() => (selectedIndex = 0)} onkeydown={(event) => selectWithKeyboard(event, 0)}
        onpointerenter={() => (hoveredIndex = 0)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[0].name} – {planets[0].description}</title>
        <circle id="planet-mercury" class="planet" cx="465" cy="300" r="5" fill="url(#mercuryGradient)" />
         <text x="465" y="318" fill="#CBD5E1" font-size="10" text-anchor="middle">
            Mercury
        </text>
    </g>
</g>

<!-- Animierte Umlaufbahn der Venus -->
<g class="orbit-motion" style="--duration: 12s; --planet-x: 346px; --planet-y: 228px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Venus" aria-pressed={selectedIndex === 1}
        onclick={() => (selectedIndex = 1)} onkeydown={(event) => selectWithKeyboard(event, 1)}
        onpointerenter={() => (hoveredIndex = 1)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[1].name} – {planets[1].description}</title>
        <circle id="planet-venus" class="planet" cx="346" cy="228" r="9" fill="url(#venusGradient)" />

        <text x="346" y="249" fill="#CBD5E1" font-size="10" text-anchor="middle">
            Venus
        </text>
    </g>
</g>

<!-- Animierte Umlaufbahn der Erde -->
<g class="orbit-motion" style="--duration: 18s; --planet-x: 469px; --planet-y: 392px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Earth" aria-pressed={selectedIndex === 2}
        onclick={() => (selectedIndex = 2)} onkeydown={(event) => selectWithKeyboard(event, 2)}
        onpointerenter={() => (hoveredIndex = 2)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[2].name} – {planets[2].description}</title>
        <g id="planet-earth" class="planet">
            <circle cx="469" cy="392" r="10" fill="url(#earthGradient)" />

            <!-- Vereinfachte Darstellung der Kontinente -->
            <path
                d="M463 386 L468 384 L472 387 L470 390 L466 391 L465 395 L461 391 Z"
                fill="#65A765"
            />

            <path
                d="M473 392 L477 394 L474 398 L471 400 L470 396 Z"
                fill="#4D8B50"
            />
        </g>

        <text x="469" y="415" fill="#CBD5E1" font-size="10" text-anchor="middle">
            Earth
        </text>
    </g>
</g>

<!-- Animierte Umlaufbahn des Mars -->
<g class="orbit-motion" style="--duration: 24s; --planet-x: 284px; --planet-y: 387px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Mars" aria-pressed={selectedIndex === 3}
        onclick={() => (selectedIndex = 3)} onkeydown={(event) => selectWithKeyboard(event, 3)}
        onpointerenter={() => (hoveredIndex = 3)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[3].name} – {planets[3].description}</title>
        <circle id="planet-mars" class="planet" cx="284" cy="387" r="7" fill="url(#marsGradient)" />

        <text x="284" y="407" fill="#CBD5E1" font-size="10" text-anchor="middle">
            Mars
        </text>
    </g>
</g>

<!-- Animierte Umlaufbahn des Jupiters -->
<g class="orbit-motion" style="--duration: 36s; --planet-x: 544px; --planet-y: 192px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Jupiter" aria-pressed={selectedIndex === 4}
        onclick={() => (selectedIndex = 4)} onkeydown={(event) => selectWithKeyboard(event, 4)}
        onpointerenter={() => (hoveredIndex = 4)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[4].name} – {planets[4].description}</title>
        <circle id="planet-jupiter" class="planet" cx="544" cy="192" r="22" fill="url(#jupiterGradient)" />
        <text x="544" y="228" fill="#CBD5E1" font-size="10" text-anchor="middle">Jupiter</text>
    </g>
</g>

 <!-- Animierte Umlaufbahn des Saturns -->
<g class="orbit-motion" style="--duration: 48s; --planet-x: 228px; --planet-y: 171px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Saturn" aria-pressed={selectedIndex === 5}
        onclick={() => (selectedIndex = 5)} onkeydown={(event) => selectWithKeyboard(event, 5)}
        onpointerenter={() => (hoveredIndex = 5)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[5].name} – {planets[5].description}</title>
        <g id="planet-saturn" class="planet">
            <circle cx="228" cy="171" r="18" fill="url(#saturnGradient)" />

            <!-- Äußerer Saturnring -->
            <ellipse
                cx="228"
                cy="171"
                rx="32"
                ry="9"
                fill="none"
                stroke="#D8C39A"
                stroke-width="3"
                transform="rotate(-25 228 171)"
            />

            <!-- Innerer Saturnring -->
            <ellipse
                cx="228"
                cy="171"
                rx="26"
                ry="6"
                fill="none"
                stroke="#B5A17A"
                stroke-width="1.5"
                transform="rotate(-25 228 171)"
            />
        </g>

        <text x="228" y="207" fill="#CBD5E1" font-size="10" text-anchor="middle">Saturn</text>
    </g>
</g>

 <!-- Animierte Umlaufbahn des Uranus -->
<g class="orbit-motion" style="--duration: 60s; --planet-x: 547px; --planet-y: 496px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Uranus" aria-pressed={selectedIndex === 6}
        onclick={() => (selectedIndex = 6)} onkeydown={(event) => selectWithKeyboard(event, 6)}
        onpointerenter={() => (hoveredIndex = 6)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[6].name} – {planets[6].description}</title>
        <circle id="planet-uranus" class="planet" cx="547" cy="496" r="12" fill="url(#uranusGradient)" />
        <text x="547" y="522" fill="#CBD5E1" font-size="10" text-anchor="middle">Uranus</text>
    </g>
</g>

<!-- Animierte Umlaufbahn des Neptuns -->
<g class="orbit-motion" style="--duration: 75s; --planet-x: 180px; --planet-y: 465px;">
    <g class="orbit-content" role="button" tabindex="0" aria-label="Explore Neptune" aria-pressed={selectedIndex === 7}
        onclick={() => (selectedIndex = 7)} onkeydown={(event) => selectWithKeyboard(event, 7)}
        onpointerenter={() => (hoveredIndex = 7)} onpointerleave={() => (hoveredIndex = null)}>
        <title>{planets[7].name} – {planets[7].description}</title>
        <circle id="planet-neptune" class="planet" cx="180" cy="465" r="12" fill="url(#neptuneGradient)" />
        <text x="180" y="485" fill="#CBD5E1" font-size="10" text-anchor="middle">Neptune</text>
    </g>
</g>

</svg>

    <!-- Steuerung der Planetenanimationen -->
    <div class="flex flex-wrap items-center gap-3 border-t border-white/10 p-4">
        <button
            type="button"
            class="rounded-lg bg-violet-500 px-5 py-2 font-medium text-white hover:bg-violet-400 focus-visible:outline-2 focus-visible:outline-violet-300"
            onclick={() => (isPaused = !isPaused)}
        >
            {isPaused ? 'Play' : 'Pause'}
        </button>
        <label class="flex items-center gap-2 text-sm text-slate-300">
            Speed
            <select class="rounded-lg border border-white/15 bg-[#161d32] text-sm text-white" value={speed} onchange={(event) => setSpeed(Number(event.currentTarget.value))}>
                {#each [0.25, 0.5, 1, 2, 4] as rate}
                    <option value={rate}>{rate}×</option>
                {/each}
            </select>
        </label>
        <button type="button" class="rounded-lg border border-white/15 px-4 py-2 text-sm hover:bg-white/10" onclick={resetSimulation}>Reset</button>
        <label class="flex items-center gap-2 text-sm text-slate-300">
            <input type="checkbox" bind:checked={showOrbits} /> Show orbits
        </label>
    </div>
    </section>
    <section id="planets" class="space-y-4">
    <!-- Auswahl eines Planeten über die Navigationsleiste -->
    <div class="grid grid-cols-4 gap-2 lg:grid-cols-2" aria-label="Planet selection">
        {#each planets as planet, index}
            <button type="button" aria-pressed={selectedIndex === index} onclick={() => (selectedIndex = index)} class="rounded-lg border border-white/10 bg-white/5 px-2 py-2 text-xs text-slate-300 hover:border-violet-400 aria-pressed:border-violet-400 aria-pressed:bg-violet-500/20 aria-pressed:text-white">{planet.name}</button>
        {/each}
    </div>
    <!-- Zeigt die Informationen beim Überfahren oder Auswählen eines Planeten. -->
    <aside class="rounded-2xl border border-white/10 bg-[#10162a] p-5" aria-label="Planet information">
        <p class="text-xs uppercase tracking-widest text-violet-300">Planet {String(selectedIndex + 1).padStart(2, '0')} / 08</p>
        <!-- Vergrößerte SVG-Ansicht des ausgewählten Planeten. -->
        <svg viewBox={previewBox} class="mx-auto my-4 block h-44 w-full" role="img" aria-label={`${selectedPlanet.name} detail view`}>
            <use href={`#planet-${selectedPlanet.name.toLowerCase()}`} />
        </svg>
        <button type="button" aria-pressed={zoomed} class="rounded-lg border border-white/15 px-3 py-1 text-xs text-violet-200 hover:bg-white/10" onclick={() => (zoomed = !zoomed)}>{zoomed ? 'Zoom out' : 'Zoom in'}</button>
        <h2 class="mt-3 text-3xl font-semibold tracking-tight">{selectedPlanet.name}</h2>
        <p class="mt-1 text-sm text-violet-300">{selectedPlanet.type}</p>
        <p class="mt-3 text-sm leading-relaxed text-slate-300">{selectedPlanet.description}</p>
        <p class="mt-4 min-h-12 border-t border-white/10 pt-3 text-xs leading-relaxed text-slate-400">
            {hoveredIndex === null ? 'Hover over a planet to discover more.' : `${planets[hoveredIndex].name}: ${planets[hoveredIndex].description}`}
        </p>
    </aside>


    </section>
    </div>
</main>
</div>
<style>
    /* Sorgt für einen sanften Übergang des Effekts. */
    .planet {
        cursor: pointer;
        transition: filter 0.3s ease;
    }

    /* Hebt den Planeten beim Überfahren mit der Maus hervor. */
    .orbit-content[aria-pressed="true"] .planet {
        filter: drop-shadow(0 0 4px #a99aff);
    }

    .orbit-content:focus-visible .planet,
    .planet:hover {
        filter: brightness(1.4) drop-shadow(0 0 6px #93c5fd);
    }

    /* Dreht den Planeten um den Mittelpunkt der Sonne. */
.orbit-motion {
    transform-box: view-box;
    transform-origin: 400px 300px;
    animation: orbit-spin var(--duration) linear infinite;
}

/* Hält die Beschriftung während der Rotation aufrecht. */
.orbit-content {
    transform-box: view-box;
    transform-origin: var(--planet-x) var(--planet-y);
    animation: orbit-spin var(--duration) linear infinite reverse;
}

/* Definiert eine vollständige Drehung. */
@keyframes orbit-spin {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}
    /* Pausiert alle Umlaufanimationen. */
    .paused .orbit-motion,
    .paused .orbit-content {
        animation-play-state: paused;
    }

    @media (prefers-reduced-motion: reduce) {
        .planet { transition: none; }
    }
</style>