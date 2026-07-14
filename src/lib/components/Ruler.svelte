<script lang="ts">
	interface Props {
		orientation?: 'horizontal' | 'vertical';
		size?: number;
		unit?: 'px' | 'rem' | 'tw';
		activeStart?: number;
		activeEnd?: number;
		hoverPos?: number | null;
	}

	let {
		orientation = 'horizontal',
		size = 800,
		unit = 'px',
		activeStart = 0,
		activeEnd = 0,
		hoverPos = null
	}: Props = $props();

	// Calculate tick settings based on the unit
	let tickData = $derived.by(() => {
		const list: { pos: number; type: 'major' | 'medium' | 'minor'; label?: string }[] = [];
		let minorStep = 5;
		let mediumStep = 10;
		let majorStep = 50;

		if (unit === 'rem') {
			minorStep = 4;   // 0.25 rem = 4px
			mediumStep = 16; // 1 rem = 16px
			majorStep = 32;  // 2 rem = 32px
		} else if (unit === 'tw') {
			minorStep = 4;   // 1 tw = 4px
			mediumStep = 20; // 5 tw = 20px
			majorStep = 40;  // 10 tw = 40px
		}

		for (let pos = 0; pos <= size; pos += minorStep) {
			let type: 'major' | 'medium' | 'minor' = 'minor';
			let label: string | undefined;

			if (pos % majorStep === 0) {
				type = 'major';
				if (unit === 'px') {
					label = `${pos}`;
				} else if (unit === 'rem') {
					label = `${pos / 16}rem`;
				} else if (unit === 'tw') {
					label = `${pos / 4}`; // e.g. w-10 -> 10
				}
			} else if (pos % mediumStep === 0) {
				type = 'medium';
			}

			list.push({ pos, type, label });
		}
		return list;
	});

	// Formatting hover positions
	let hoverValueText = $derived.by(() => {
		if (hoverPos === null) return '';
		if (unit === 'px') return `${Math.round(hoverPos)}px`;
		if (unit === 'rem') return `${(hoverPos / 16).toFixed(2)}rem`;
		if (unit === 'tw') return `${(hoverPos / 4).toFixed(1)}`;
		return '';
	});
</script>

<div
	aria-hidden="true"
	class="relative select-none overflow-hidden bg-slate-950/90 text-slate-400 border-slate-800/80 font-mono transition-colors duration-200"
	class:h-7={orientation === 'horizontal'}
	class:w-7={orientation === 'vertical'}
	class:w-full={orientation === 'horizontal'}
	class:h-full={orientation === 'vertical'}
	class:border-b={orientation === 'horizontal'}
	class:border-r={orientation === 'vertical'}
>
	<svg
		class="absolute inset-0 w-full h-full"
		xmlns="http://www.w3.org/2000/svg"
	>
		<!-- Highlight active range (bounding box of the element) -->
		{#if activeStart !== activeEnd && activeEnd > activeStart}
			{#if orientation === 'horizontal'}
				<!-- Horizontal Highlight -->
				<rect
					x={activeStart}
					y="0"
					width={activeEnd - activeStart}
					height="28"
					class="fill-cyan-500/10 stroke-x-0"
				/>
				<!-- Bottom highlight line -->
				<line
					x1={activeStart}
					y1="27"
					x2={activeEnd}
					y2="27"
					class="stroke-cyan-500/50 stroke-[1.5]"
				/>
			{:else}
				<!-- Vertical Highlight -->
				<rect
					x="0"
					y={activeStart}
					width="28"
					height={activeEnd - activeStart}
					class="fill-violet-500/10 stroke-x-0"
				/>
				<!-- Right highlight line -->
				<line
					x1="27"
					y1={activeStart}
					x2="27"
					y2={activeEnd}
					class="stroke-violet-500/50 stroke-[1.5]"
				/>
			{/if}
		{/if}

		<!-- Ticks and Labels -->
		{#each tickData as tick (tick.pos)}
			{#if orientation === 'horizontal'}
				<!-- Horizontal Ticks -->
				{#if tick.type === 'major'}
					<line
						x1={tick.pos}
						y1="14"
						x2={tick.pos}
						y2="28"
						class="stroke-slate-600 stroke-[1.5]"
					/>
					{#if tick.label && tick.pos > 10}
						<text
							x={tick.pos - 3}
							y="10"
							class="fill-slate-500 font-mono text-[8px] tracking-tight font-medium"
						>
							{tick.label}
						</text>
					{/if}
				{:else if tick.type === 'medium'}
					<line
						x1={tick.pos}
						y1="18"
						x2={tick.pos}
						y2="28"
						class="stroke-slate-700 stroke-[1]"
					/>
				{:else}
					<line
						x1={tick.pos}
						y1="22"
						x2={tick.pos}
						y2="28"
						class="stroke-slate-800/80 stroke-[0.8]"
					/>
				{/if}
			{:else}
				<!-- Vertical Ticks -->
				{#if tick.type === 'major'}
					<line
						x1="14"
						y1={tick.pos}
						x2="28"
						y2={tick.pos}
						class="stroke-slate-600 stroke-[1.5]"
					/>
					{#if tick.label && tick.pos > 10}
						<text
							x="2"
							y={tick.pos + 3}
							class="fill-slate-500 font-mono text-[8px] tracking-tight font-medium"
						>
							{tick.label}
						</text>
					{/if}
				{:else if tick.type === 'medium'}
					<line
						x1="18"
						y1={tick.pos}
						x2="28"
						y2={tick.pos}
						class="stroke-slate-700 stroke-[1]"
					/>
				{:else}
					<line
						x1="22"
						y1={tick.pos}
						x2="28"
						y2={tick.pos}
						class="stroke-slate-800/80 stroke-[0.8]"
					/>
				{/if}
			{/if}
		{/each}

		<!-- Mouse Hover Position Line -->
		{#if hoverPos !== null}
			{#if orientation === 'horizontal'}
				<line
					x1={hoverPos}
					y1="0"
					x2={hoverPos}
					y2="28"
					class="stroke-cyan-400 stroke-[1.2] opacity-80"
				/>
			{:else}
				<line
					x1="0"
					y1={hoverPos}
					x2="28"
					y2={hoverPos}
					class="stroke-violet-400 stroke-[1.2] opacity-80"
				/>
			{/if}
		{/if}
	</svg>

	<!-- Floating Hover Label -->
	{#if hoverPos !== null && hoverPos > 20 && hoverPos < size - 30}
		<div
			class="absolute font-mono text-[8px] bg-slate-900 px-1 border border-slate-700 rounded text-slate-300 pointer-events-none select-none z-10 shadow-lg"
			style:left={orientation === 'horizontal' ? `${hoverPos + 6}px` : '2px'}
			style:top={orientation === 'horizontal' ? '2px' : `${hoverPos + 4}px`}
		>
			{hoverValueText}
		</div>
	{/if}
</div>
