<script lang="ts">
	import DarkModeSwitcher from '$lib/components/darkModeSwitcher.svelte';
	import Navbar from '$lib/components/navbar.svelte';

	import '../app.css';
	let { children } = $props();
</script>

<DarkModeSwitcher />

<Navbar />

{@render children()}
