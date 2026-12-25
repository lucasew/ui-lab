<script lang="ts">
	import './ciborg.css';
	import type { Snippet } from 'svelte';
	import Sidebar from './Sidebar.svelte';
	import { Button } from '$lib/shadcn/ui/button';

	interface SidebarItem {
		label: string;
		icon?: string;
		shortcut?: string;
		active?: boolean;
	}

	interface Props {
		activeNav?: string;
		sidebarItems?: SidebarItem[];
		activeNav?: string;
		user?: { name: string; avatar?: string };
		children?: Snippet;
		fab?: boolean;
		mainWidth?: string;
		class?: string;
	}

	let {
		activeNav,
		sidebarItems = [],
		activeNav,
		user,
		children,
		fab = false,
		mainWidth = 'full',
		class: className = ''
	}: Props = $props();

	const resolvedSidebarItems = $derived(
		activeNav
			? sidebarItems.map((item) => ({ ...item, active: item.label === activeNav }))
			: sidebarItems
	);
</script>

<div
	class="relative flex h-[980px] w-[1280px] overflow-hidden rounded-[18px] border border-[var(--border)] bg-[var(--background)] text-[var(--foreground)] {className}"
>
	<Sidebar {user} items={resolvedSidebarItems} />
	<main
		class="flex flex-1 flex-col gap-6 bg-[var(--background)] p-6"
		style="width: {mainWidth === '1024' ? '1024px' : '100%'};"
	>
		{@render children?.()}
	</main>
	{#if fab}
		<Button
			class="absolute h-14 w-14 rounded-[28px] shadow-lg"
			style="right: 0; top: 0; margin: 16px;"
		>
			<svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
			</svg>
		</Button>
	{/if}
</div>
