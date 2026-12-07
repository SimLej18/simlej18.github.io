<script lang="ts">
    import { included } from "$lib/talks-data";
</script>

<svelte:head><title>Talks — Simon Lejoly</title></svelte:head>

<main class="mx-auto max-w-4xl px-6 py-12 md:px-16 md:py-16">
    <a href="/" class="link link-hover font-mono text-sm">← Home</a>
    <h1 class="mt-8 mb-8 font-mono text-3xl font-bold">Talks & posters</h1>
    <ul class="space-y-4">
        {#each included as t (t.url)}
            <li>
                <a href={t.href}
                   class="flex flex-col items-start gap-4 rounded-box sm:flex-row sm:items-center sm:gap-6 bg-base-200 p-4 transition-all hover:-translate-y-1 hover:shadow-xl">
                    <img class="aspect-video w-full shrink-0 sm:w-40 rounded object-cover object-top" src={t.thumbnail} alt="" loading="lazy"/>
                    <div class="grow">
                        <div class="text-lg font-bold text-accent-content">{t.title}</div>
                        <div class="italic">{t.venue}</div>
                    </div>
                    <div class="flex shrink-0 items-center gap-2 sm:flex-col sm:items-end">
                        <span class="badge badge-outline">{t.kind}</span>
                        <span class="font-mono text-sm">{t.date}</span>
                    </div>
                </a>
            </li>
        {/each}
    </ul>
</main>
