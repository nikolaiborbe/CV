<script lang="ts">
	let { location, title, timespan, description } = $props();
</script>

<div class="flex flex-row md:flex-row md:flex-row-reverse justify-between w-full pb-5">
	<div class="text-xs text-black/70 self-center w-10 md:w-20">{timespan}</div>
	<div class="flex-1 pl-4 md:p-0">
		<p>{location}</p>
		<p class="text-sm text-black/70">{title}</p>
	</div>
</div>
