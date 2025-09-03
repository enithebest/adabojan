<script>
	import { enhance } from '$app/forms';
	import { slide } from 'svelte/transition';

	let { data } = $props();
</script>

<h1 class="text-center text-4xl font-bold text-gray-900 my-6">Admin Dashboard</h1>

<a
	href="/admin/events/new"
	class="block mx-auto w-fit px-6 py-3 bg-blue-600 text-white font-semibold text-lg rounded-lg shadow-md transition hover:bg-blue-700 hover:shadow-lg"
>
	Add Category of Food
</a>

<div class="mt-10 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 px-4">
	{#each data.events as event (event.id)}
		<div
			class="bg-white border border-gray-200 rounded-lg shadow-md overflow-hidden transition hover:shadow-lg"
			transition:slide
		>
			<!-- Event Image -->
			<img
				src={event.image}
				alt="Event Image"
				class="w-full h-48 object-cover"
			/>

			<!-- Event Details -->
			<div class="p-4">
				<h2 class="text-xl font-semibold text-gray-800 mb-1">
					{event.title}
					
				</h2>
				<h2 class="text-xl font-semibold text-gray-800 mb-1">
					{event.description}
					
				</h2>
				<p class="text-sm text-gray-500 mb-3 italic">
					{event.locationName}
				</p>

				<!-- Delete Form -->
				<form action="?/deleteEvent" method="POST" use:enhance>
					<input type="hidden" name="id" value={event.id} />
					<button
						type="submit"
						class="px-4 py-2 bg-red-600 text-white font-medium rounded-md transition hover:bg-red-700"
					>
						Delete
					</button>
				</form>
			</div>
		</div>
	{/each}
</div>
