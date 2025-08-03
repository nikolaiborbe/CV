<script lang='ts'>
	import Banner from '$lib/components/Banner.svelte';
</script>

<div class="flex flex-col md:flex-row w-full md:pl-10">
	<h1 class="pr-10 text-teal-700 text-2xl col-span-2 text-start pb-2 md:pb-0 w-36">Education</h1>
	<div class="flex-1 ">
				<Banner
					location={"Norwegian University of Science and Technology - NTNU"}
					title={"Applied Physics and Mathematics - Masters Degree Programm"}
					timespan={"2024 - 2029"}
					description={""}
				/>
				<Banner
					location={"A+ World Academy"}
					title={"Highschool"}
					timespan={"2021 - 2022"}
					description={""}
				/>
				<Banner
					location={"Hellerud"}
					title={"Highschool"}
					timespan={"2018 - 2021"}
					description={""}
				/>
	</div>
</div>