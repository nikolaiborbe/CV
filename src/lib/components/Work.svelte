<script lang='ts'>
	import Banner from '$lib/components/Banner.svelte';
</script>

<div class="flex flex-col md:flex-row w-full md:pl-10">
	<div class="pr-10 text-teal-700 text-2xl col-span-2 text-start pb-2 md:pb-0 w-36">Work</div>
	<div class="flex-1 ">
				<Banner
					location={"Propulse NTNU"}
					title={"Embedded Software Engineer (Avionics)"}
					timespan={"2024 - "}
					description={""}
				/>
				<Banner
					location={"Sørkedalen Skole"}
					title={"Assistant teacher"}
					timespan={"2024"}
					description={""}
				/>
				<Banner
					location={"Norwegian Armed Forces (GSV and Porsangmoen)"}
					title={"Conscription Service"}
					timespan={"2023"}
					description={""}
				/>
				<Banner
					location={"Kikutstua"}
					title={"Assistant Store Manager"}
					timespan={"2022"}
					description={""}
				/>
	</div>
</div>