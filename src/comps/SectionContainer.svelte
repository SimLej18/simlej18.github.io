<script lang="ts">
    import type { Snippet } from "svelte";

    let { id, active = true, children }: { id?: string; active?: boolean; children?: Snippet } = $props();
</script>

<div {id} class="h-dvh bg-base-100 grid items-center snap-start px-6 py-8 max-md:overflow-y-auto md:px-16 md:py-16">
    <!-- min-w-0: wide content (talk thumbnails) shrinks to the column instead of widening it -->
    <div class="min-w-0 transition-all duration-700 ease-out {active ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'}">
        {@render children?.()}
    </div>
</div>
