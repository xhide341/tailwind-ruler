<script lang="ts">
	import Ruler from './Ruler.svelte';

	export interface PlaygroundConfig {
		padding: string;
		margin: string;
		gap: string;
		rounded: string;
		border: string;
		shadow: string;
		itemCount: number;
		unit: 'px' | 'rem' | 'tw';
		ring: string;
		ringColor: string;
		ringOffset: string;
		beforeAfter: string;
		flexDirection: 'row' | 'column';
		justify: string;
		align: string;
		itemWidth: string;
		itemHeight: string;
	}

	interface Props {
		config: PlaygroundConfig;
		activeHoverType: 'none' | 'padding' | 'margin' | 'gap';
	}

	let {
		config = $bindable(),
		activeHoverType = $bindable()
	}: Props = $props();

	// State for card geometry
	let cardWidth = $state(340);
	let cardHeight = $state(260);
	let cardX = $state(180);
	let cardY = $state(100);

	// Canvas dimensions (bound to elements)
	let canvasWidth = $state(800);
	let canvasHeight = $state(450);

	// Hover position coordinates
	let hoverX = $state<number | null>(null);
	let hoverY = $state<number | null>(null);

	// Bounding coordinates of the card
	let activeStart_x = $derived(cardX);
	let activeEnd_x = $derived(cardX + cardWidth);
	let activeStart_y = $derived(cardY);
	let activeEnd_y = $derived(cardY + cardHeight);

	// Measurement helper mappings
	const spacingMap: Record<string, number> = {
		'p-0': 0, 'p-2': 8, 'p-4': 16, 'p-6': 24, 'p-8': 32, 'p-12': 48,
		'm-0': 0, 'm-2': 8, 'm-4': 16, 'm-6': 24, 'm-8': 32, 'm-12': 48,
		'gap-2': 8, 'gap-4': 16, 'gap-6': 24, 'gap-8': 32, 'gap-12': 48
	};

	const ringWidthMap: Record<string, number> = {
		'ring-0': 0, 'ring-1': 1, 'ring-2': 2, 'ring-4': 4
	};

	const ringColorMap: Record<string, string> = {
		'ring-cyan-500': 'rgb(6, 182, 212)',
		'ring-violet-500': 'rgb(139, 92, 246)',
		'ring-emerald-500': 'rgb(16, 185, 129)',
		'ring-amber-500': 'rgb(245, 158, 11)',
		'ring-slate-700': 'rgb(71, 85, 105)'
	};

	const ringOffsetMap: Record<string, number> = {
		'ring-offset-0': 0, 'ring-offset-2': 2, 'ring-offset-4': 4
	};

	const shadowMap: Record<string, string> = {
		'shadow-none': '',
		'shadow-md': '0 4px 6px -1px rgba(0, 0, 0, 0.3), 0 2px 4px -2px rgba(0, 0, 0, 0.3)',
		'shadow-lg': '0 10px 15px -3px rgba(0, 0, 0, 0.4), 0 4px 6px -4px rgba(0, 0, 0, 0.4)',
		'shadow-2xl': '0 25px 50px -12px rgba(0, 0, 0, 0.5)'
	};

	let ringStyle = $derived.by(() => {
		const w = ringWidthMap[config.ring] ?? 0;
		const offset = ringOffsetMap[config.ringOffset] ?? 0;
		const color = ringColorMap[config.ringColor] ?? 'rgb(6, 182, 212)';
		const shadowValue = shadowMap[config.shadow] ?? '';

		let shadows: string[] = [];

		if (w > 0) {
			if (offset > 0) {
				shadows.push(`0 0 0 ${offset}px rgb(2, 6, 23)`);
				shadows.push(`0 0 0 ${offset + w}px ${color}`);
			} else {
				shadows.push(`0 0 0 ${w}px ${color}`);
			}
		}

		if (shadowValue) {
			shadows.push(shadowValue);
		}

		return shadows.length > 0 ? `box-shadow: ${shadows.join(', ')};` : '';
	});

	function getSpacingPixels(cls: string): number {
		return spacingMap[cls] ?? 0;
	}

	function formatUnit(pixels: number): string {
		if (config.unit === 'px') return `${Math.round(pixels)}px`;
		if (config.unit === 'rem') return `${(pixels / 16).toFixed(2)}rem`;
		if (config.unit === 'tw') return `${(pixels / 4).toFixed(1)}`;
		return '';
	}

	// Canvas pointer movement
	function handleCanvasPointerMove(e: PointerEvent) {
		const rect = (e.currentTarget as HTMLElement).getBoundingClientRect();
		hoverX = e.clientX - rect.left;
		hoverY = e.clientY - rect.top;
	}

	function handleCanvasPointerLeave() {
		hoverX = null;
		hoverY = null;
	}

	// Resizing handler
	function startResize(e: PointerEvent, direction: 'w' | 'h' | 'both') {
		e.preventDefault();
		e.stopPropagation();

		const target = e.target as HTMLElement;
		target.setPointerCapture(e.pointerId);

		const startWidth = cardWidth;
		const startHeight = cardHeight;
		const startPointerX = e.clientX;
		const startPointerY = e.clientY;

		function onPointerMove(moveEvent: PointerEvent) {
			const deltaX = moveEvent.clientX - startPointerX;
			const deltaY = moveEvent.clientY - startPointerY;

			if (direction === 'w' || direction === 'both') {
				cardWidth = Math.max(260, Math.min(canvasWidth - cardX - 20, startWidth + deltaX));
			}
			if (direction === 'h' || direction === 'both') {
				cardHeight = Math.max(180, Math.min(canvasHeight - cardY - 20, startHeight + deltaY));
			}
		}

		function onPointerUp(upEvent: PointerEvent) {
			target.releasePointerCapture(upEvent.pointerId);
			window.removeEventListener('pointermove', onPointerMove);
			window.removeEventListener('pointerup', onPointerUp);
		}

		window.addEventListener('pointermove', onPointerMove);
		window.addEventListener('pointerup', onPointerUp);
	}

	// Card dragging handler
	function startDrag(e: PointerEvent) {
		if (e.button !== 0) return; // Left click only

		const target = e.target as HTMLElement;
		// Do not drag if clicking buttons, select drop-down, or handles
		if (target.closest('.no-drag')) return;

		e.preventDefault();

		const startCardX = cardX;
		const startCardY = cardY;
		const startPointerX = e.clientX;
		const startPointerY = e.clientY;

		const currentTarget = e.currentTarget as HTMLElement;
		currentTarget.setPointerCapture(e.pointerId);

		function onPointerMove(moveEvent: PointerEvent) {
			const deltaX = moveEvent.clientX - startPointerX;
			const deltaY = moveEvent.clientY - startPointerY;

			cardX = Math.max(40, Math.min(canvasWidth - cardWidth - 40, startCardX + deltaX));
			cardY = Math.max(40, Math.min(canvasHeight - cardHeight - 40, startCardY + deltaY));
		}

		function onPointerUp(upEvent: PointerEvent) {
			currentTarget.releasePointerCapture(upEvent.pointerId);
			window.removeEventListener('pointermove', onPointerMove);
			window.removeEventListener('pointerup', onPointerUp);
		}

		window.addEventListener('pointermove', onPointerMove);
		window.addEventListener('pointerup', onPointerUp);
	}

	function handleCardKeyDown(e: KeyboardEvent) {
		const step = 8; // move by 8px steps
		if (e.key === 'ArrowLeft') {
			cardX = Math.max(40, cardX - step);
			e.preventDefault();
		} else if (e.key === 'ArrowRight') {
			cardX = Math.min(canvasWidth - cardWidth - 40, cardX + step);
			e.preventDefault();
		} else if (e.key === 'ArrowUp') {
			cardY = Math.max(40, cardY - step);
			e.preventDefault();
		} else if (e.key === 'ArrowDown') {
			cardY = Math.min(canvasHeight - cardHeight - 40, cardY + step);
			e.preventDefault();
		}
	}

	function handleResizeKeyDown(e: KeyboardEvent, direction: 'w' | 'h' | 'both') {
		const step = 8; // resize by 8px steps
		if (direction === 'w' || direction === 'both') {
			if (e.key === 'ArrowLeft') {
				cardWidth = Math.max(260, cardWidth - step);
				e.preventDefault();
			} else if (e.key === 'ArrowRight') {
				cardWidth = Math.max(260, Math.min(canvasWidth - cardX - 20, cardWidth + step));
				e.preventDefault();
			}
		}
		if (direction === 'h' || direction === 'both') {
			if (e.key === 'ArrowUp') {
				cardHeight = Math.max(180, cardHeight - step);
				e.preventDefault();
			} else if (e.key === 'ArrowDown') {
				cardHeight = Math.max(180, Math.min(canvasHeight - cardY - 20, cardHeight + step));
				e.preventDefault();
			}
		}
	}

	let contentEl = $state<HTMLDivElement>();

	$effect(() => {
		// Run this effect when layout properties change
		const _trigger = [
			config.itemCount,
			config.flexDirection,
			config.gap,
			config.padding,
			config.itemWidth,
			config.itemHeight
		];
		void _trigger;

		if (contentEl) {
			const paddingPixels = getSpacingPixels(config.padding) * 2;
			setTimeout(() => {
				if (contentEl) {
					const children = contentEl.children;
					let maxBottom = 0;
					for (let i = 0; i < children.length; i++) {
						const child = children[i] as HTMLElement;
						const bottom = child.offsetTop + child.offsetHeight;
						if (bottom > maxBottom) {
							maxBottom = bottom;
						}
					}
					if (maxBottom > 0) {
						const targetHeight = maxBottom + paddingPixels;
						cardHeight = Math.max(180, Math.min(canvasHeight - cardY - 20, targetHeight));
					}
				}
			}, 0);
		}
	});
</script>

<div class="grid grid-cols-[28px_1fr] grid-rows-[28px_1fr] h-[750px] w-full bg-slate-950 relative select-none">
	<!-- Corner Area -->
	<div class="bg-slate-950 border-r border-b border-slate-800/80 flex items-center justify-center text-slate-500 font-mono text-[9px]">
		<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" class="w-3.5 h-3.5 opacity-30">
			<path d="M3 2a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1H3ZM3 6a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1H3ZM2 12a1 1 0 0 1 1-1h1a1 1 0 0 1 1 1v1a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-1ZM7 2a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1H7ZM7 6a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1H7ZM6 12a1 1 0 0 1 1-1h1a1 1 0 0 1 1 1v1a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1v-1ZM12 2a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1h-1ZM11 7a1 1 0 0 1 1-1h1a1 1 0 0 1 1 1v1a1 1 0 0 1-1 1h-1a1 1 0 0 1-1-1V7ZM12 11a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1v-1a1 1 0 0 0-1-1h-1Z" />
		</svg>
	</div>

	<!-- Top Ruler -->
	<Ruler
		orientation="horizontal"
		size={canvasWidth}
		unit={config.unit}
		activeStart={activeStart_x}
		activeEnd={activeEnd_x}
		hoverPos={hoverX}
	/>

	<!-- Left Ruler -->
	<Ruler
		orientation="vertical"
		size={canvasHeight}
		unit={config.unit}
		activeStart={activeStart_y}
		activeEnd={activeEnd_y}
		hoverPos={hoverY}
	/>

	<!-- Canvas Work Area -->
	<div
		bind:clientWidth={canvasWidth}
		bind:clientHeight={canvasHeight}
		onpointermove={handleCanvasPointerMove}
		onpointerleave={handleCanvasPointerLeave}
		class="relative w-full h-full overflow-hidden bg-slate-950 cursor-crosshair"
		style="background-image: radial-gradient(circle, rgba(255,255,255,0.20) 1px, transparent 1px); background-size: 20px 20px;"
		role="application"
		aria-label="Ruler Canvas Playground"
	>
		<!-- SVG Overlay for Guides & Projections -->
		<svg aria-hidden="true" focusable="false" class="absolute inset-0 w-full h-full pointer-events-none z-0">
			<!-- Horizontal Guidelines to Left Ruler -->
			<line
				x1="0"
				y1={cardY}
				x2={cardX}
				y2={cardY}
				class="stroke-violet-500/40 stroke-1"
				stroke-dasharray="3,3"
			/>
			<line
				x1="0"
				y1={cardY + cardHeight}
				x2={cardX}
				y2={cardY + cardHeight}
				class="stroke-violet-500/40 stroke-1"
				stroke-dasharray="3,3"
			/>

			<!-- Vertical Guidelines to Top Ruler -->
			<line
				x1={cardX}
				y1="0"
				x2={cardX}
				y2={cardY}
				class="stroke-cyan-500/40 stroke-1"
				stroke-dasharray="3,3"
			/>
			<line
				x1={cardX + cardWidth}
				y1="0"
				x2={cardX + cardWidth}
				y2={cardY}
				class="stroke-cyan-500/40 stroke-1"
				stroke-dasharray="3,3"
			/>

			<!-- Mouse Tracking Crosshair lines -->
			{#if hoverX !== null && hoverY !== null}
				<line
					x1={hoverX}
					y1="0"
					x2={hoverX}
					y2={canvasHeight}
					class="stroke-slate-700/50 stroke-[0.8]"
					stroke-dasharray="1,4"
				/>
				<line
					x1="0"
					y1={hoverY}
					x2={canvasWidth}
					y2={hoverY}
					class="stroke-slate-700/50 stroke-[0.8]"
					stroke-dasharray="1,4"
				/>
			{/if}
		</svg>

		<!-- Spacing Labels on Guidelines -->
		<!-- Width Tag -->
		<div
			aria-hidden="true"
			class="absolute pointer-events-none select-none bg-slate-900/90 border border-slate-700/60 px-2 py-0.5 rounded text-[10px] font-mono text-cyan-400 shadow-lg flex items-center gap-1 z-10"
			style:left="{cardX + cardWidth / 2 - 40}px"
			style:top="{cardY - 24}px"
			style:width="80px"
			style:justify-content="center"
		>
			{#if config.unit === 'tw'}
				w-{(cardWidth / 4).toFixed(0)}
			{:else if config.unit === 'rem'}
				{(cardWidth / 16).toFixed(1)}r
			{:else}
				{cardWidth}px
			{/if}
		</div>

		<!-- Height Tag -->
		<div
			aria-hidden="true"
			class="absolute pointer-events-none select-none bg-slate-900/90 border border-slate-700/60 px-2 py-0.5 rounded text-[10px] font-mono text-violet-400 shadow-lg flex items-center gap-1 z-10"
			style:left="{cardX - 85}px"
			style:top="{cardY + cardHeight / 2 - 10}px"
			style:width="80px"
			style:justify-content="center"
		>
			{#if config.unit === 'tw'}
				h-{(cardHeight / 4).toFixed(0)}
			{:else if config.unit === 'rem'}
				{(cardHeight / 16).toFixed(1)}r
			{:else}
				{cardHeight}px
			{/if}
		</div>

		<!-- Margin Highlight Area -->
		{#if activeHoverType === 'margin'}
			<div
				aria-hidden="true"
				class="absolute pointer-events-none rounded-2xl border border-dashed border-amber-500/40 bg-amber-500/5 transition-all duration-150"
				style:left="{cardX - getSpacingPixels(config.margin)}px"
				style:top="{cardY - getSpacingPixels(config.margin)}px"
				style:width="{cardWidth + getSpacingPixels(config.margin) * 2}px"
				style:height="{cardHeight + getSpacingPixels(config.margin) * 2}px"
			>
				<div class="absolute -top-5 left-0 font-mono text-[9px] font-semibold text-amber-400 bg-slate-950 border border-amber-500/20 px-1.5 py-0.5 rounded shadow-lg">
					margin: {formatUnit(getSpacingPixels(config.margin))}
				</div>
			</div>
		{/if}

		<!-- Measured Card Container (Draggable) -->
		<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
		<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div
			onpointerdown={startDrag}
			onkeydown={handleCardKeyDown}
			tabindex="0"
			role="region"
			aria-label="Interactive layout preview card. Use Arrow keys to move, and Tab to focus resize handles."
			class="absolute bg-slate-900/95 border border-slate-800/80 text-slate-100 flex flex-col group/card shadow-2xl rounded-2xl active:cursor-grabbing select-none focus:outline-none focus:ring-2 focus:ring-cyan-500"
			class:cursor-grab={true}
			style:left="{cardX}px"
			style:top="{cardY}px"
			style:width="{cardWidth}px"
			style:height="{cardHeight}px"
			style:padding="{getSpacingPixels(config.padding)}px"
		>
			{#if config.beforeAfter === 'ruler-lines'}
				<!-- Ruler Lines decoration -->
				<div class="absolute top-0 h-px w-[200vw] bg-slate-800 left-[100vw] pointer-events-none z-10"></div>
				<div class="absolute bottom-0 h-px w-[200vw] bg-slate-800 left-[100vw] pointer-events-none z-10"></div>
			{/if}

			{#if config.beforeAfter === 'pattern-borders'}
				<!-- Pattern Borders decoration -->
				<div class="absolute top-0 bottom-0 left-0 w-3 border-r border-slate-800/60 bg-[repeating-linear-gradient(315deg,var(--pattern-fg)_0,var(--pattern-fg)_1px,transparent_0,transparent_50%)] bg-size-[6px_6px] bg-fixed [--pattern-fg:var(--color-white)]/10 z-10 pointer-events-none"></div>
				<div class="absolute top-0 bottom-0 right-0 w-3 border-l border-slate-800/60 bg-[repeating-linear-gradient(315deg,var(--pattern-fg)_0,var(--pattern-fg)_1px,transparent_0,transparent_50%)] bg-size-[6px_6px] bg-fixed [--pattern-fg:var(--color-white)]/10 z-10 pointer-events-none"></div>
			{/if}

			<!-- Card Content Wrapper -->
			<div class="relative h-full w-full overflow-hidden">
				<!-- Flex Items Container -->
				<div 
					bind:this={contentEl}
					class="flex min-h-full w-full transition-colors duration-200 rounded-lg no-drag {activeHoverType === 'gap' ? 'bg-violet-500/10' : ''}"
					class:flex-row={config.flexDirection === 'row'}
					class:flex-col={config.flexDirection === 'column'}
					class:flex-wrap={true}
					class:justify-start={config.justify === 'justify-start'}
					class:justify-center={config.justify === 'justify-center'}
					class:justify-end={config.justify === 'justify-end'}
					class:justify-between={config.justify === 'justify-between'}
					class:justify-around={config.justify === 'justify-around'}
					class:items-start={config.align === 'items-start'}
					class:items-center={config.align === 'items-center'}
					class:items-end={config.align === 'items-end'}
					class:items-stretch={config.align === 'items-stretch'}
					style:gap="{getSpacingPixels(config.gap)}px"
				>
					{#each Array.from(Array(config.itemCount).keys()) as i (i)}
						<div 
							class="bg-slate-950/60 flex flex-col justify-center items-center text-center p-2 box-border select-none transition-all {config.border !== 'border-none' ? 'border-slate-800/80' : ''}"
							class:border-none={config.border === 'border-none'}
							class:border={config.border === 'border' || config.border === 'border-dashed'}
							class:border-2={config.border === 'border-2'}
							class:border-dashed={config.border === 'border-dashed'}
							class:rounded-none={config.rounded === 'rounded-none'}
							class:rounded-md={config.rounded === 'rounded-md'}
							class:rounded-lg={config.rounded === 'rounded-lg'}
							class:rounded-2xl={config.rounded === 'rounded-2xl'}
							class:rounded-3xl={config.rounded === 'rounded-3xl'}
							style={ringStyle}
							class:w-12={config.itemWidth === 'w-12'}
							class:w-16={config.itemWidth === 'w-16'}
							class:w-20={config.itemWidth === 'w-20'}
							class:w-24={config.itemWidth === 'w-24'}
							class:w-32={config.itemWidth === 'w-32'}
							class:w-auto={config.itemWidth === 'w-auto'}
							class:w-full={config.itemWidth === 'w-full'}
							class:h-10={config.itemHeight === 'h-10'}
							class:h-12={config.itemHeight === 'h-12'}
							class:h-16={config.itemHeight === 'h-16'}
							class:h-20={config.itemHeight === 'h-20'}
							class:h-24={config.itemHeight === 'h-24'}
							class:h-auto={config.itemHeight === 'h-auto'}
						>
							<span class="text-[9px] text-slate-500 block uppercase font-bold tracking-wider">Item {i + 1}</span>
							<span class="text-[10px] font-semibold text-slate-300 font-mono mt-0.5">#{i + 1}</span>
						</div>
					{/each}
				</div>

				<!-- Padding Highlight Overlay (Chrome DevTools style) -->
				{#if activeHoverType === 'padding'}
					<div
						aria-hidden="true"
						class="absolute pointer-events-none bg-emerald-500/5 border border-solid border-emerald-500/20"
						style:top="-{getSpacingPixels(config.padding)}px"
						style:left="-{getSpacingPixels(config.padding)}px"
						style:width="{cardWidth}px"
						style:height="{cardHeight}px"
						style:border-width="{getSpacingPixels(config.padding)}px"
					>
						<div class="absolute top-1.5 left-1.5 font-mono text-[8px] font-bold text-emerald-400 bg-slate-950 border border-emerald-500/20 px-1 py-0.5 rounded shadow">
							padding: {formatUnit(getSpacingPixels(config.padding))}
						</div>
					</div>
				{/if}

				<!-- Gap Highlight Label Overlay -->
				{#if activeHoverType === 'gap'}
					<div aria-hidden="true" class="absolute inset-0 flex items-center justify-center pointer-events-none">
						<div class="font-mono text-[8px] font-bold text-violet-400 bg-slate-950 border border-violet-500/20 px-1.5 py-0.5 rounded shadow-lg">
							gap: {formatUnit(getSpacingPixels(config.gap))}
						</div>
					</div>
				{/if}
			</div>

			<!-- Resize Handles -->
			<!-- Right Handle -->
			<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
			<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
			<div
				onpointerdown={(e) => startResize(e, 'w')}
				onkeydown={(e) => handleResizeKeyDown(e, 'w')}
				class="absolute top-0 right-0 w-2 h-full cursor-ew-resize hover:bg-cyan-500/20 active:bg-cyan-500/40 transition-colors z-20 no-drag focus:outline-none focus:bg-cyan-500/35"
				role="separator"
				aria-label="Resize card width"
				tabindex="0"
				aria-valuenow={cardWidth}
				aria-valuemin="260"
				aria-valuemax={canvasWidth - cardX - 20}
			></div>

			<!-- Bottom Handle -->
			<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
			<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
			<div
				onpointerdown={(e) => startResize(e, 'h')}
				onkeydown={(e) => handleResizeKeyDown(e, 'h')}
				class="absolute bottom-0 left-0 w-full h-2 cursor-ns-resize hover:bg-cyan-500/20 active:bg-cyan-500/40 transition-colors z-20 no-drag focus:outline-none focus:bg-cyan-500/35"
				role="separator"
				aria-label="Resize card height"
				tabindex="0"
				aria-valuenow={cardHeight}
				aria-valuemin="180"
				aria-valuemax={canvasHeight - cardY - 20}
			></div>

			<!-- Bottom-Right Handle -->
			<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
			<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
			<div
				onpointerdown={(e) => startResize(e, 'both')}
				onkeydown={(e) => handleResizeKeyDown(e, 'both')}
				class="absolute bottom-0 right-0 w-5 h-5 cursor-nwse-resize hover:bg-cyan-500/30 active:bg-cyan-500/50 flex items-end justify-end p-1 z-20 no-drag focus:outline-none focus:bg-cyan-500/35 group"
				role="separator"
				aria-label="Resize card width and height"
				tabindex="0"
				aria-valuenow={cardWidth}
				aria-valuemin="260"
				aria-valuemax={canvasWidth - cardX - 20}
			>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					viewBox="0 0 10 10"
					class="w-2.5 h-2.5 fill-slate-500 group-hover/card:fill-cyan-400 transition-colors"
				>
					<path d="M10,0 L10,10 L0,10 Z M10,4 L4,10 Z M10,7 L7,10 Z" />
				</svg>
			</div>
		</div>
	</div>
</div>
