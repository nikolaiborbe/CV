<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.png';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="h-full w-full flex justify-center font-serif">
	<div class="w-full max-w-full px-4 md:max-w-[780px]">
		{@render children?.()}
	</div>
</div>
