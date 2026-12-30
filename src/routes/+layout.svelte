<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import Navigation from '../components/Navigation.svelte';
	import Footer from '../components/Footer.svelte';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div id="center">
	<div id="contents">
		<Navigation />
		{@render children()}
		<Footer />
	</div>
</div>

<style>
	@media (min-width: 720px) {
		#center {
			display: flex;
			justify-content: center;
			align-items: center;
		}

		#contents {
			max-width: 720px;
			width: 100%;
		}
	}
</style>
