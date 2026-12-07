<script lang="ts">
    import Footer from "../comps/Footer.svelte";
    import SectionContainer from "../comps/SectionContainer.svelte";
    import GPViz from "../comps/GPViz.svelte";
    import Home from "../Sections/Home.svelte";
    import About from "../Sections/About.svelte";
    import Timeline from "../Sections/Timeline.svelte";
    import Software from "../Sections/Software.svelte";
    import Talks from "../Sections/Talks.svelte";
    import Publications from "../Sections/Publications.svelte";
    import Blog from "../Sections/Blog.svelte";
    import Misc from "../Sections/Misc.svelte";
    import Contact from "../Sections/Contact.svelte";

    import {onMount, type Component} from "svelte";
    import type {Snapshot} from "./$types";

    // Section order and labels live here, so a FR/EN switch only has to swap this table.
    const sections: { id: string; label: string; component: Component<{ index: number }> }[] = [
        {id: "home", label: "Home", component: Home},
        {id: "about", label: "About", component: About},
        {id: "timeline", label: "Timeline", component: Timeline},
        {id: "software", label: "Software", component: Software},
        {id: "talks", label: "Talks", component: Talks},
        {id: "publications", label: "Publications", component: Publications},
        {id: "blog", label: "Blog", component: Blog},
        {id: "misc", label: "Misc", component: Misc},
        {id: "contact", label: "Contact", component: Contact},
    ];

    let contentWrapper: HTMLElement;
    let scrollContainer: HTMLElement;
    let gpLayer: HTMLElement;

    let activeIndex = $state(0);
    // Matches Tailwind's md breakpoint. Starts true so the prerendered HTML is the desktop layout
    let isDesktop = $state(true);
    let gpWidth = $state(0);
    let gpHeight = $state(0);

    // Each section owns an observation point on the GP layer. Hand-picked irregular gaps and
    // values keep the points from lining up; the tables wrap if sections are added.
    // Gaps are in units of PARALLAX screens: with PARALLAX × gap < 0.5 the previous and next
    // points stay in view around the current one, which sits mid-strip when snapped.
    const PARALLAX = 0.3;
    const GAPS = [1.05, 0.8, 1.1, 0.9, 1.0, 0.85, 1.1, 0.95];
    // Values lean toward the side where the section's content shows: even sections are in the
    // left column, odd ones in the right column.
    const VALUES = [1.6, 2.4, 1.2, 2.0, 2.7, 1.4, 2.2, 1.8, 2.5];
    // Below md the GP strip is cut by the screen edge right on the current section's point, so every
    // point needs the same offset from the strip's middle (in GPViz units, ±5 spans the strip).
    // The strip is wider than what shows: only the part between the content and the point is visible.
    const MOBILE_VALUE = 2;
    const MOBILE_STRIP_VW = 80;
    const MARKER_RADIUS_PX = 8;  // Half of the point marker (size-4): the cut keeps the whole marker visible
    const mobileStripVisibleVw = (0.5 - MOBILE_VALUE / 10) * MOBILE_STRIP_VW;
    const mobileWidths = `--strip: ${MOBILE_STRIP_VW}vw; --col: calc(${100 - mobileStripVisibleVw}vw - ${MARKER_RADIUS_PX}px)`;
    // Anchor positions along the GP layer, in screen heights
    const anchorPositions = sections.map((_, i) =>
        0.5 + PARALLAX * Array.from({length: i}, (_, j) => GAPS[j % GAPS.length]).reduce((a, b) => a + b, 0));
    const anchors = $derived(sections.map((_, i) => ({
        position: anchorPositions[i],
        value: (i % 2 === 0 ? -1 : 1) * (isDesktop ? VALUES[i % VALUES.length] : MOBILE_VALUE),
    })));
    const gpLength = $derived(gpHeight * (anchorPositions[anchorPositions.length - 1] + 0.5));
    // Samples are conditioned on every section down to the current one: scrolling back up releases them
    const points = $derived(gpHeight > 0
        ? anchors.slice(0, activeIndex + 1).map(a => ({x: a.position * gpHeight, y: a.value}))
        : []);

    function update() {
        // Read sizes on every call so window resizes are handled
        const containerHeight = scrollContainer.clientHeight;
        // How far the wrapper slides to show the right column instead of the left one
        const translateWidth = contentWrapper.offsetWidth - scrollContainer.clientWidth;
        const scrollTop = scrollContainer.scrollTop;
        // Scroll position in sections, clamped so scrolling into the footer moves nothing
        const position = Math.min(scrollTop / containerHeight, sections.length - 1);
        // Moving from section i to section i + 1
        const i = Math.min(Math.floor(position), sections.length - 2);
        const progress = position - i;

        if (i % 2 === 0) {
            // Moving right
            contentWrapper.style.transform = `translateX(-${progress * translateWidth}px)`;
        } else {
            // Moving left
            contentWrapper.style.transform = `translateX(-${translateWidth - progress * translateWidth}px)`;
        }

        // Between two snapped sections, the GP layer moves from one anchor to the next so each
        // section's anchor sits mid-strip when that section is snapped
        const anchor = anchorPositions[i] + (anchorPositions[i + 1] - anchorPositions[i]) * progress;
        gpLayer.style.transform = `translateY(-${(anchor - 0.5) * containerHeight}px)`;

        activeIndex = Math.round(position);
    }

    onMount(() => {
        const desktopQuery = window.matchMedia("(min-width: 48rem)");
        const onBreakpoint = () => isDesktop = desktopQuery.matches;
        onBreakpoint();
        desktopQuery.addEventListener('change', onBreakpoint);
        update();
        scrollContainer.addEventListener('scroll', update);
        window.addEventListener('resize', update);
        // The user taking over the scroll interrupts a section jump
        scrollContainer.addEventListener('wheel', stopScrollAnimation, {passive: true});
        scrollContainer.addEventListener('touchstart', stopScrollAnimation, {passive: true});
        return () => {
            stopScrollAnimation();
            desktopQuery.removeEventListener('change', onBreakpoint);
            scrollContainer.removeEventListener('scroll', update);
            window.removeEventListener('resize', update);
            scrollContainer.removeEventListener('wheel', stopScrollAnimation);
            scrollContainer.removeEventListener('touchstart', stopScrollAnimation);
        };
    });

    // The page scrolls inside scrollContainer, which SvelteKit's scroll restoration does not see:
    // coming back to the page (history back, reload) returns to the section that was showing
    export const snapshot: Snapshot<number> = {
        capture: () => activeIndex,
        restore: index => {
            scrollContainer.scrollTop = index * scrollContainer.clientHeight;
            update();
        },
    };

    // Section jumps are animated by hand: native smooth scrolling is too fast, has no easing
    // control and is janky on Chrome.
    let scrollAnimation = 0;

    function stopScrollAnimation() {
        cancelAnimationFrame(scrollAnimation);
        scrollContainer.style.scrollSnapType = '';
    }

    function goTo(index: number) {
        stopScrollAnimation();
        const from = scrollContainer.scrollTop;
        const to = index * scrollContainer.clientHeight;
        const screens = Math.abs(to - from) / scrollContainer.clientHeight;
        const duration = Math.min(2500, 800 + 300 * screens);
        const start = performance.now();
        // Snapping would fight the per-frame scrollTop updates
        scrollContainer.style.scrollSnapType = 'none';

        function step(now: number) {
            const p = Math.min(1, (now - start) / duration);
            const eased = p < 0.5 ? 4 * p ** 3 : 1 - (-2 * p + 2) ** 3 / 2;  // ease-in-out cubic
            scrollContainer.scrollTop = from + (to - from) * eased;
            if (p < 1) scrollAnimation = requestAnimationFrame(step);
            else scrollContainer.style.scrollSnapType = '';
        }
        scrollAnimation = requestAnimationFrame(step);
    }
</script>

<div bind:this={scrollContainer}
     class="flex flex-col overflow-x-hidden snap-y snap-mandatory h-dvh overflow-y-scroll">
    <!-- Desktop: columns 2/3 and strip 1/3 of the screen. Below md: sizes from mobileWidths -->
    <div bind:this={contentWrapper} style={mobileWidths}
         class="flex flex-row w-max md:w-5/3 transition-transform">
        <div class="flex flex-col w-(--col) shrink-0 md:w-2/3 md:shrink">
            <!-- Left section. Only even sections are filled, the others are spacers -->
            {#each sections as s, i}
                <SectionContainer id={i % 2 === 0 ? s.id : undefined} active={i === activeIndex}>
                    {#if i % 2 === 0}<s.component index={i}/>{/if}
                </SectionContainer>
            {/each}
        </div>
        <div bind:clientWidth={gpWidth} bind:clientHeight={gpHeight}
             class="sticky top-0 self-start h-dvh text-accent-content w-(--strip) shrink-0 md:w-1/3 md:shrink
                    z-10 [--fade:1.5rem] md:[--fade:3rem] [clip-path:inset(0_calc(-1*var(--fade)))]">
            <!-- The samples spill --fade (within the sections' padding: px-6, md:px-16) over the sections
                 on both sides, where the overlays at the end of the strip fade them out -->
            <!-- Central section. Always visible, alternately on the right and on the left -->
            <div bind:this={gpLayer} class="relative [&_svg]:overflow-visible" style:height="{gpLength}px">
                <!-- Parallax layer, scrolled by update() -->
                <GPViz nSamples={16} resolution={Math.max(2, Math.ceil(gpLength / 8))} variance={1}
                       width={gpWidth} height={gpLength} {points} vertical showPoints={false}/>
                {#each anchors as a, i}
                    {@const active = i === activeIndex}
                    {@const conditioned = i <= activeIndex}
                    <button class="group absolute cursor-pointer focus-visible:outline-none"
                            style:top="{a.position * gpHeight}px" style:left="{gpWidth / 2 + a.value * gpWidth / 10}px"
                            aria-current={active ? "true" : undefined}
                            onclick={() => goTo(i)}>
                        <!-- O: free, ⊙: the samples are conditioned on it -->
                        <span class="absolute grid size-4 -translate-x-1/2 -translate-y-1/2 place-items-center rounded-full
                                     border-2 border-accent-content bg-base-100 ring-accent group-focus-visible:ring-2">
                            <span class="size-1.5 rounded-full bg-accent-content transition-transform duration-500
                                         {conditioned ? 'scale-100' : 'scale-0'}"></span>
                        </span>
                        <!-- No room for labels below md: the section titles name the sections -->
                        <span class="absolute -translate-y-1/2 whitespace-nowrap max-md:hidden font-mono uppercase tracking-widest
                                     transition-all {a.value < 0 ? 'right-4' : 'left-4'}
                                     {active ? 'text-base font-bold opacity-100' : 'text-xs opacity-50 group-hover:opacity-100'}">
                            {sections[i].label}
                        </span>
                    </button>
                {/each}
            </div>
            <div class="pointer-events-none absolute inset-y-0 left-[calc(-1*var(--fade))] w-(--fade) bg-linear-to-r from-base-100 to-transparent"></div>
            <div class="pointer-events-none absolute inset-y-0 right-[calc(-1*var(--fade))] w-(--fade) bg-linear-to-l from-base-100 to-transparent"></div>
        </div>
        <div class="flex flex-col w-(--col) shrink-0 md:w-2/3 md:shrink">
            <!-- Right section. Only odd sections are filled, the others are spacers -->
            {#each sections as s, i}
                <SectionContainer id={i % 2 === 1 ? s.id : undefined} active={i === activeIndex}>
                    {#if i % 2 === 1}<s.component index={i}/>{/if}
                </SectionContainer>
            {/each}
        </div>
    </div>
    <Footer {sections} onNavigate={goTo}/>
</div>

<style>
    .transition-transform {
        transition: transform 50ms ease-out;
    }
</style>
