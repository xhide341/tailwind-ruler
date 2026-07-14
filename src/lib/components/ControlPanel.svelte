<script lang="ts">
	import type { PlaygroundConfig } from './Workspace.svelte';

	interface Props {
		config: PlaygroundConfig;
		activeHoverType: 'none' | 'padding' | 'margin' | 'gap';
	}

	let {
		config = $bindable(),
		activeHoverType = $bindable()
	}: Props = $props();

	void activeHoverType;

	const unitOptions: ('px' | 'rem' | 'tw')[] = ['px', 'rem', 'tw'];

	const paddingOptions = [
		{ value: 'p-0', label: 'p-0', size: '0px' },
		{ value: 'p-2', label: 'p-2', size: '8px' },
		{ value: 'p-4', label: 'p-4', size: '16px' },
		{ value: 'p-6', label: 'p-6', size: '24px' },
		{ value: 'p-8', label: 'p-8', size: '32px' },
		{ value: 'p-12', label: 'p-12', size: '48px' }
	];

	const marginOptions = [
		{ value: 'm-0', label: 'm-0', size: '0px' },
		{ value: 'm-2', label: 'm-2', size: '8px' },
		{ value: 'm-4', label: 'm-4', size: '16px' },
		{ value: 'm-6', label: 'm-6', size: '24px' },
		{ value: 'm-8', label: 'm-8', size: '32px' },
		{ value: 'm-12', label: 'm-12', size: '48px' }
	];

	const gapOptions = [
		{ value: 'gap-2', label: 'gap-2', size: '8px' },
		{ value: 'gap-4', label: 'gap-4', size: '16px' },
		{ value: 'gap-6', label: 'gap-6', size: '24px' },
		{ value: 'gap-8', label: 'gap-8', size: '32px' },
		{ value: 'gap-12', label: 'gap-12', size: '48px' }
	];

	const roundedOptions = [
		{ value: 'rounded-none', label: 'None' },
		{ value: 'rounded-md', label: 'md' },
		{ value: 'rounded-lg', label: 'lg' },
		{ value: 'rounded-2xl', label: '2xl' },
		{ value: 'rounded-3xl', label: '3xl' }
	];

	const borderOptions = [
		{ value: 'border-none', label: 'None' },
		{ value: 'border', label: 'Thin' },
		{ value: 'border-2', label: 'Double' },
		{ value: 'border-dashed', label: 'Dashed' }
	];

	const shadowOptions = [
		{ value: 'shadow-none', label: 'None' },
		{ value: 'shadow-md', label: 'Medium' },
		{ value: 'shadow-lg', label: 'Large' },
		{ value: 'shadow-2xl', label: '2XL' }
	];

	const ringOptions = [
		{ value: 'ring-0', label: 'None' },
		{ value: 'ring-1', label: 'Ring 1' },
		{ value: 'ring-2', label: 'Ring 2' },
		{ value: 'ring-4', label: 'Ring 4' }
	];

	const ringColorOptions = [
		{ value: 'ring-cyan-500', label: 'Cyan' },
		{ value: 'ring-violet-500', label: 'Violet' },
		{ value: 'ring-emerald-500', label: 'Emerald' },
		{ value: 'ring-amber-500', label: 'Amber' },
		{ value: 'ring-slate-700', label: 'Slate' }
	];

	const ringOffsetOptions = [
		{ value: 'ring-offset-0', label: 'None' },
		{ value: 'ring-offset-2', label: '2px' },
		{ value: 'ring-offset-4', label: '4px' }
	];

	const beforeAfterOptions = [
		{ value: 'none', label: 'None' },
		{ value: 'ruler-lines', label: 'Ruler Lines' },
		{ value: 'pattern-borders', label: 'Pattern Borders' }
	];
</script>

<div class="flex flex-col gap-6 bg-slate-900/40 backdrop-blur-md border-b lg:border-b-0 lg:border-r border-slate-800/80 p-5 font-sans h-full overflow-y-auto lg:max-h-[750px] custom-scrollbar">
	<!-- Section 1: Canvas & Card Style -->
	<div class="flex flex-col gap-3">
		<span class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Canvas & Card Style</span>
		<div class="flex flex-col gap-4">
			<!-- Measurement Unit -->
			<div>
				<span id="unit-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Unit</span>
				<div role="group" aria-labelledby="unit-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each unitOptions as u (u)}
						<button
							type="button"
							onclick={() => config.unit = u}
							aria-pressed={config.unit === u}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none font-medium
								{config.unit === u
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{u}
						</button>
					{/each}
				</div>
			</div>

			<!-- Padding Spacing -->
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				onmouseenter={() => activeHoverType = 'padding'}
				onmouseleave={() => activeHoverType = 'none'}
			>
				<span id="padding-label" class="text-[10px] font-bold text-emerald-400 uppercase tracking-wider mb-1.5 flex items-center gap-1">
					<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> Padding
				</span>
				<div role="group" aria-labelledby="padding-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each paddingOptions as opt (opt.value)}
						<button
							type="button"
							onclick={() => config.padding = opt.value}
							aria-pressed={config.padding === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.padding === opt.value
									? 'bg-slate-800 text-emerald-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label.replace('p-', '')} <span class="text-[8px] opacity-60">({opt.size})</span>
						</button>
					{/each}
				</div>
			</div>

			<!-- Margin Spacing -->
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				onmouseenter={() => activeHoverType = 'margin'}
				onmouseleave={() => activeHoverType = 'none'}
			>
				<span id="margin-label" class="text-[10px] font-bold text-amber-400 uppercase tracking-wider mb-1.5 flex items-center gap-1">
					<span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span> Margin
				</span>
				<div role="group" aria-labelledby="margin-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each marginOptions as opt (opt.value)}
						<button
							type="button"
							onclick={() => config.margin = opt.value}
							aria-pressed={config.margin === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.margin === opt.value
									? 'bg-slate-800 text-amber-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label.replace('m-', '')} <span class="text-[8px] opacity-60">({opt.size})</span>
						</button>
					{/each}
				</div>
			</div>

			<!-- Gap Spacing -->
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				onmouseenter={() => activeHoverType = 'gap'}
				onmouseleave={() => activeHoverType = 'none'}
			>
				<span id="gap-label" class="text-[10px] font-bold text-violet-400 uppercase tracking-wider mb-1.5 flex items-center gap-1">
					<span class="w-1.5 h-1.5 rounded-full bg-violet-400"></span> Gap
				</span>
				<div role="group" aria-labelledby="gap-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each gapOptions as opt (opt.value)}
						<button
							type="button"
							onclick={() => config.gap = opt.value}
							aria-pressed={config.gap === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.gap === opt.value
									? 'bg-slate-800 text-violet-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label.replace('gap-', '')} <span class="text-[8px] opacity-60">({opt.size})</span>
						</button>
					{/each}
				</div>
			</div>

			<!-- Grid container for dropdowns -->
			<div class="grid grid-cols-2 gap-3.5 border-t border-slate-800/40 pt-3">
				<!-- Border Radius -->
				<div>
					<label for="rounded-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Rounded</label>
					<select
						id="rounded-select"
						bind:value={config.rounded}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each roundedOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>

				<!-- Border Style -->
				<div>
					<label for="border-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Border</label>
					<select
						id="border-select"
						bind:value={config.border}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each borderOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>

				<!-- Shadow Style -->
				<div>
					<label for="shadow-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Shadow</label>
					<select
						id="shadow-select"
						bind:value={config.shadow}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each shadowOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>

				<!-- Outline Ring Width -->
				<div>
					<label for="ring-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Ring</label>
					<select
						id="ring-select"
						bind:value={config.ring}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each ringOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>

				<!-- Outline Ring Color -->
				<div>
					<label for="ring-color-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Ring Color</label>
					<select
						id="ring-color-select"
						bind:value={config.ringColor}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each ringColorOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>

				<!-- Outline Ring Offset -->
				<div>
					<label for="ring-offset-select" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Ring Offset</label>
					<select
						id="ring-offset-select"
						bind:value={config.ringOffset}
						class="w-full bg-slate-950 border border-slate-800 text-slate-350 text-xs rounded-lg py-2 px-2 font-mono focus:outline-none focus:border-cyan-500 transition-colors"
					>
						{#each ringOffsetOptions as opt (opt.value)}
							<option value={opt.value}>{opt.label}</option>
						{/each}
					</select>
				</div>
			</div>

			<!-- Custom Decorations -->
			<div>
				<span id="decoration-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Decoration</span>
				<div role="group" aria-labelledby="decoration-label" class="grid grid-cols-1 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each beforeAfterOptions as opt (opt.value)}
						<button
							type="button"
							onclick={() => config.beforeAfter = opt.value}
							aria-pressed={config.beforeAfter === opt.value}
							class="px-2 py-1.5 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.beforeAfter === opt.value
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label}
						</button>
					{/each}
				</div>
			</div>
		</div>
	</div>

	<!-- Section 2: Flex Items & Alignment -->
	<div class="flex flex-col gap-3 border-t border-slate-800/50 pt-4">
		<span class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Flex Items & Alignment</span>
		<div class="flex flex-col gap-4">
			<!-- Items Count -->
			<div>
				<span id="items-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Items</span>
				<div role="group" aria-labelledby="items-label" class="grid grid-cols-4 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each [2, 4, 6, 8, 10, 12, 14, 16] as count (count)}
						<button
							type="button"
							onclick={() => config.itemCount = count}
							aria-pressed={config.itemCount === count}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.itemCount === count
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{count}
						</button>
					{/each}
				</div>
			</div>

			<!-- Flex Direction -->
			<div>
				<span id="direction-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Direction</span>
				<div role="group" aria-labelledby="direction-label" class="grid grid-cols-2 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					<button
						type="button"
						onclick={() => config.flexDirection = 'row'}
						aria-pressed={config.flexDirection === 'row'}
						class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
							{config.flexDirection === 'row'
								? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
								: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
					>
						Row
					</button>
					<button
						type="button"
						onclick={() => config.flexDirection = 'column'}
						aria-pressed={config.flexDirection === 'column'}
						class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
							{config.flexDirection === 'column'
								? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
								: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
					>
						Col
					</button>
				</div>
			</div>

			<!-- Justify Content -->
			<div>
				<span id="justify-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Justify</span>
				<div role="group" aria-labelledby="justify-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each [
						{ value: 'justify-start', label: 'Start' },
						{ value: 'justify-center', label: 'Center' },
						{ value: 'justify-end', label: 'End' },
						{ value: 'justify-between', label: 'Between' },
						{ value: 'justify-around', label: 'Around' }
					] as opt (opt)}
						<button
							type="button"
							onclick={() => config.justify = opt.value}
							aria-pressed={config.justify === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.justify === opt.value
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label}
						</button>
					{/each}
				</div>
			</div>

			<!-- Align Items -->
			<div>
				<span id="align-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Align</span>
				<div role="group" aria-labelledby="align-label" class="grid grid-cols-2 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each [
						{ value: 'items-start', label: 'Start' },
						{ value: 'items-center', label: 'Center' },
						{ value: 'items-end', label: 'End' },
						{ value: 'items-stretch', label: 'Stretch' }
					] as opt (opt)}
						<button
							type="button"
							onclick={() => config.align = opt.value}
							aria-pressed={config.align === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.align === opt.value
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label}
						</button>
					{/each}
				</div>
			</div>

			<!-- Item Width -->
			<div>
				<span id="width-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Item Width</span>
				<div role="group" aria-labelledby="width-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each [
						{ value: 'w-auto', label: 'Auto' },
						{ value: 'w-12', label: 'w-12' },
						{ value: 'w-16', label: 'w-16' },
						{ value: 'w-20', label: 'w-20' },
						{ value: 'w-24', label: 'w-24' },
						{ value: 'w-32', label: 'w-32' },
						{ value: 'w-full', label: 'Full' }
					] as opt (opt)}
						<button
							type="button"
							onclick={() => config.itemWidth = opt.value}
							aria-pressed={config.itemWidth === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.itemWidth === opt.value
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label}
						</button>
					{/each}
				</div>
			</div>

			<!-- Item Height -->
			<div>
				<span id="height-label" class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1.5">Item Height</span>
				<div role="group" aria-labelledby="height-label" class="grid grid-cols-3 gap-1 bg-slate-950 border border-slate-800/80 rounded-lg p-0.5 font-mono">
					{#each [
						{ value: 'h-auto', label: 'Auto' },
						{ value: 'h-10', label: 'h-10' },
						{ value: 'h-12', label: 'h-12' },
						{ value: 'h-16', label: 'h-16' },
						{ value: 'h-20', label: 'h-20' },
						{ value: 'h-24', label: 'h-24' }
					] as opt (opt)}
						<button
							type="button"
							onclick={() => config.itemHeight = opt.value}
							aria-pressed={config.itemHeight === opt.value}
							class="px-1 py-1 rounded-md text-[10px] text-center transition-colors cursor-pointer select-none
								{config.itemHeight === opt.value
									? 'bg-slate-800 text-cyan-400 font-bold border-t border-slate-700/30 shadow-sm'
									: 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'}"
						>
							{opt.label}
						</button>
					{/each}
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	.custom-scrollbar {
		scrollbar-gutter: stable;
	}
	.custom-scrollbar::-webkit-scrollbar {
		width: 6px;
	}
	.custom-scrollbar::-webkit-scrollbar-track {
		background: transparent;
	}
	.custom-scrollbar::-webkit-scrollbar-thumb {
		background: rgba(71, 85, 105, 0.4); /* slate-700/40 */
		border-radius: 9999px;
	}
	.custom-scrollbar::-webkit-scrollbar-thumb:hover {
		background: rgba(6, 182, 212, 0.8); /* cyan-500/80 */
	}
</style>
