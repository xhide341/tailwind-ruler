<script lang="ts">
	// Interactive Cubic-Bezier & Animation Studio
	let p1 = $state({ x: 0.25, y: 0.1 });
	let p2 = $state({ x: 0.25, y: 1.0 });

	let isDraggingP1 = $state(false);
	let isDraggingP2 = $state(false);
	let svgElement = $state<SVGSVGElement>();

	// Animation Previews
	let activeState = $state(false);
	let isAnimating = $state(false);
	let playheadTime = $state(0);
	let startTime = 0;
	let duration = $state(800); // animation duration in ms
	let selectedPresetName = $state('Ease');

	const presets = [
		{ name: 'Ease', p1: { x: 0.25, y: 0.1 }, p2: { x: 0.25, y: 1.0 } },
		{ name: 'Linear', p1: { x: 0.0, y: 0.0 }, p2: { x: 1.0, y: 1.0 } },
		{ name: 'Ease-In', p1: { x: 0.42, y: 0.0 }, p2: { x: 1.0, y: 1.0 } },
		{ name: 'Ease-Out', p1: { x: 0.0, y: 0.0 }, p2: { x: 0.58, y: 1.0 } },
		{ name: 'Ease-In-Out', p1: { x: 0.42, y: 0.0 }, p2: { x: 0.58, y: 1.0 } },
		{ name: 'Overshoot', p1: { x: 0.34, y: 1.56 }, p2: { x: 0.64, y: 1.0 } },
		{ name: 'Anticipate', p1: { x: 0.6, y: -0.28 }, p2: { x: 0.735, y: 0.045 } }
	];

	function applyPreset(presetP1: { x: number, y: number }, presetP2: { x: number, y: number }, name: string) {
		p1 = { ...presetP1 };
		p2 = { ...presetP2 };
		selectedPresetName = name;
		triggerPlay();
	}

	function startDragP1(e: PointerEvent) {
		e.preventDefault();
		isDraggingP1 = true;
		window.addEventListener('pointermove', onPointerMove);
		window.addEventListener('pointerup', onPointerUp);
	}

	function startDragP2(e: PointerEvent) {
		e.preventDefault();
		isDraggingP2 = true;
		window.addEventListener('pointermove', onPointerMove);
		window.addEventListener('pointerup', onPointerUp);
	}

	function onPointerMove(e: PointerEvent) {
		if (!svgElement) return;
		const rect = svgElement.getBoundingClientRect();
		const localX = e.clientX - rect.left;
		const localY = e.clientY - rect.top;

		// Normalized X coordinate: [0.0, 1.0] maps to pixel width 40 to 220 (180px span)
		const nx = Math.max(0, Math.min(1, (localX - 40) / 180));
		// Normalized Y coordinate: progress [0.0, 1.0] maps to pixel height 220 to 70 (150px span)
		const ny = (220 - localY) / 150;

		if (isDraggingP1) {
			p1.x = Math.round(nx * 100) / 100;
			p1.y = Math.round(ny * 100) / 100;
			selectedPresetName = 'Custom';
		} else if (isDraggingP2) {
			p2.x = Math.round(nx * 100) / 100;
			p2.y = Math.round(ny * 100) / 100;
			selectedPresetName = 'Custom';
		}
	}

	function onPointerUp() {
		isDraggingP1 = false;
		isDraggingP2 = false;
		window.removeEventListener('pointermove', onPointerMove);
		window.removeEventListener('pointerup', onPointerUp);
	}

	// Trigger animation preview and start SVG playhead scrubber
	function triggerPlay() {
		activeState = !activeState;
		isAnimating = true;
		playheadTime = 0;
		startTime = performance.now();
		requestAnimationFrame(updatePlayhead);
	}

	function updatePlayhead(now: number) {
		if (!isAnimating) return;
		const elapsed = now - startTime;
		playheadTime = Math.min(1, elapsed / duration);
		if (playheadTime < 1) {
			requestAnimationFrame(updatePlayhead);
		} else {
			setTimeout(() => {
				isAnimating = false;
				playheadTime = 0;
			}, 150);
		}
	}

	// Calculate mathematical coordinate along Cubic Bezier curve for playhead dot
	let dotPos = $derived.by(() => {
		const t = playheadTime;
		const mt = 1 - t;
		const w0 = mt * mt * mt;
		const w1 = 3 * mt * mt * t;
		const w2 = 3 * mt * t * t;
		const w3 = t * t * t;

		// P0 = (40, 220), P1 = (40 + x1*180, 220 - y1*150), P2 = (40 + x2*180, 220 - y2*150), P3 = (220, 70)
		const cx = w0 * 40 + w1 * (40 + p1.x * 180) + w2 * (40 + p2.x * 180) + w3 * 220;
		const cy = w0 * 220 + w1 * (220 - p1.y * 150) + w2 * (220 - p2.y * 150) + w3 * 70;
		return { x: cx, y: cy };
	});

	// Cubic bezier class string
	let bezierString = $derived(`cubic-bezier(${p1.x.toFixed(2)}, ${p1.y.toFixed(2)}, ${p2.x.toFixed(2)}, ${p2.y.toFixed(2)})`);
	function handleBezierKeyDown(e: KeyboardEvent, pointIndex: number) {
		const step = 0.05;
		const pt = pointIndex === 1 ? p1 : p2;
		if (e.key === 'ArrowLeft') {
			pt.x = Math.max(0, Math.round((pt.x - step) * 100) / 100);
			selectedPresetName = 'Custom';
			e.preventDefault();
		} else if (e.key === 'ArrowRight') {
			pt.x = Math.min(1, Math.round((pt.x + step) * 100) / 100);
			selectedPresetName = 'Custom';
			e.preventDefault();
		} else if (e.key === 'ArrowDown') {
			pt.y = Math.round((pt.y - step) * 100) / 100;
			selectedPresetName = 'Custom';
			e.preventDefault();
		} else if (e.key === 'ArrowUp') {
			pt.y = Math.round((pt.y + step) * 100) / 100;
			selectedPresetName = 'Custom';
			e.preventDefault();
		}
	}
</script>

<div class="grid grid-cols-1 lg:grid-cols-[380px_1fr] border border-slate-800/80 bg-slate-950 overflow-hidden shadow-2xl relative select-none w-full h-[580px]">
	<!-- Left Side: Curve Coordinate Editor -->
	<div class="flex flex-col bg-slate-900/40 border-b lg:border-b-0 lg:border-r border-slate-800/80 px-5 py-8 font-sans h-full justify-between select-none">
		<div class="flex flex-col gap-5">
			<!-- Section Title & Copy Utility -->
			<div class="flex flex-col gap-1.5 h-14 justify-between">
				<span class="text-sm/relaxed pl-1 font-bold text-slate-300 tracking-wider">Cubic Bezier Graph</span>
				<div class="flex items-center gap-2 w-full h-8">
					<div class="flex-1 text-[10px] font-mono text-cyan-400 bg-slate-950 border border-slate-800/60 rounded px-2.5 py-1.5 select-all truncate whitespace-nowrap">
						ease-[{bezierString}]
					</div>
					<button
						onclick={() => navigator.clipboard.writeText(`ease-[${bezierString}]`)}
						class="px-2.5 py-1.5 h-full bg-slate-950 border border-slate-800/60 text-slate-400 hover:text-cyan-400 transition-colors text-[10px] rounded cursor-pointer font-mono flex items-center justify-center"
						title="Copy Tailwind utility class"
					>
						Copy
					</button>
				</div>
			</div>

			<!-- SVG Graph Grid -->
			<div class="flex justify-center items-center bg-slate-950/70 border border-slate-800/40 rounded-xl p-2 select-none relative bg-[radial-gradient(var(--pattern-fg)_1px,transparent_0)] bg-size-[16px_16px] [--pattern-fg:rgba(255,255,255,0.08)]">
				<svg
					bind:this={svgElement}
					width="260"
					height="300"
					class="overflow-visible select-none"
				>
					<!-- Grid helper gridlines -->
					<!-- Horizontal grid line 1.0 (Top) -->
					<line aria-hidden="true" x1="40" y1="70" x2="220" y2="70" class="stroke-slate-800 stroke-1" stroke-dasharray="2,4" />
					<text aria-hidden="true" x="12" y="74" class="fill-slate-500 font-mono text-[9px]">1.0</text>
					
					<!-- Horizontal grid line 0.0 (Bottom) -->
					<line aria-hidden="true" x1="40" y1="220" x2="220" y2="220" class="stroke-slate-800 stroke-1" stroke-dasharray="2,4" />
					<text aria-hidden="true" x="12" y="224" class="fill-slate-500 font-mono text-[9px]">0.0</text>

					<!-- Vertical grid line 1.0 (Right) -->
					<line aria-hidden="true" x1="220" y1="70" x2="220" y2="220" class="stroke-slate-800 stroke-1" stroke-dasharray="2,4" />
					<text aria-hidden="true" x="215" y="238" class="fill-slate-500 font-mono text-[9px]">1.0</text>

					<!-- Vertical grid line 0.0 (Left) -->
					<line aria-hidden="true" x1="40" y1="70" x2="40" y2="220" class="stroke-slate-800 stroke-1" stroke-dasharray="2,4" />
					<text aria-hidden="true" x="36" y="238" class="fill-slate-500 font-mono text-[9px]">0.0</text>

					<!-- Bezier Anchor Connector Lines -->
					<line aria-hidden="true" x1="40" y1="220" x2={40 + p1.x * 180} y2={220 - p1.y * 150} class="stroke-emerald-500/50 stroke-1" />
					<line aria-hidden="true" x1="220" y1="70" x2={40 + p2.x * 180} y2={220 - p2.y * 150} class="stroke-violet-500/50 stroke-1" />

					<!-- Main Bezier Curve Path -->
					<path
						aria-hidden="true"
						d="M 40,220 C {40 + p1.x * 180},{220 - p1.y * 150} {40 + p2.x * 180},{220 - p2.y * 150} 220,70"
						class="stroke-cyan-500 stroke-3 fill-none drop-shadow-[0_0_6px_rgba(6,182,212,0.4)]"
					/>

					<!-- Draggable Handle Nodes -->
					<!-- P1 (Emerald) -->
					<!-- svelte-ignore a11y_no_noninteractive_element_to_interactive_role -->
					<circle
						cx={40 + p1.x * 180}
						cy={220 - p1.y * 150}
						r="8"
						onpointerdown={startDragP1}
						onkeydown={(e) => handleBezierKeyDown(e, 1)}
						role="slider"
						aria-label="Bezier control point 1"
						tabindex="0"
						aria-valuenow={p1.x}
						aria-valuemin="0"
						aria-valuemax="1"
						aria-valuetext="X: {p1.x.toFixed(2)}, Y: {p1.y.toFixed(2)}"
						class="fill-emerald-400 stroke-slate-950 stroke-2 hover:fill-emerald-350 hover:stroke-white focus:outline-none focus:stroke-white focus:ring-2 focus:ring-cyan-500 transition-colors duration-150 cursor-grab active:cursor-grabbing"
					/>
					
					<!-- P2 (Violet) -->
					<!-- svelte-ignore a11y_no_noninteractive_element_to_interactive_role -->
					<circle
						cx={40 + p2.x * 180}
						cy={220 - p2.y * 150}
						r="8"
						onpointerdown={startDragP2}
						onkeydown={(e) => handleBezierKeyDown(e, 2)}
						role="slider"
						aria-label="Bezier control point 2"
						tabindex="0"
						aria-valuenow={p2.x}
						aria-valuemin="0"
						aria-valuemax="1"
						aria-valuetext="X: {p2.x.toFixed(2)}, Y: {p2.y.toFixed(2)}"
						class="fill-violet-400 stroke-slate-950 stroke-2 hover:fill-violet-350 hover:stroke-white focus:outline-none focus:stroke-white focus:ring-2 focus:ring-cyan-500 transition-colors duration-150 cursor-grab active:cursor-grabbing"
					/>

					<!-- Glowing Scrubber Scannable Playhead Dot -->
					{#if isAnimating}
						<circle
							cx={dotPos.x}
							cy={dotPos.y}
							r="5"
							class="fill-cyan-400 stroke-white stroke-1 shadow-lg pointer-events-none"
						/>
					{/if}
				</svg>
			</div>
		</div>

		<!-- Coordinate Readout Panel -->
		<div class="flex flex-col gap-2 border-slate-800/40 font-sans">
			<span class="font-bold pl-1 text-slate-300 tracking-wider text-sm/relaxed">Control Points</span>
			<div class="grid grid-cols-2 gap-2">
				<div class="bg-slate-950 border border-slate-800/60 rounded-xl p-3 flex flex-col justify-center">
					<span class="text-emerald-400 font-semibold text-[11px] uppercase tracking-wider">Point 1 (P1)</span>
					<div class="flex items-baseline gap-4 mt-1.5">
						<span class="text-slate-400 text-xs font-medium">X:<span class="text-slate-200 font-bold text-lg ml-1.5">{p1.x.toFixed(2)}</span></span>
						<span class="text-slate-400 text-xs font-medium">Y:<span class="text-slate-200 font-bold text-lg ml-1.5">{p1.y.toFixed(2)}</span></span>
					</div>
				</div>
				<div class="bg-slate-950 border border-slate-800/60 rounded-xl p-3 flex flex-col justify-center">
					<span class="text-violet-400 font-semibold text-[11px] uppercase tracking-wider">Point 2 (P2)</span>
					<div class="flex items-baseline gap-4 mt-1.5">
						<span class="text-slate-400 text-xs font-medium">X:<span class="text-slate-200 font-bold text-lg ml-1.5">{p2.x.toFixed(2)}</span></span>
						<span class="text-slate-400 text-xs font-medium">Y:<span class="text-slate-200 font-bold text-lg ml-1.5">{p2.y.toFixed(2)}</span></span>
					</div>
				</div>
			</div>
		</div>
	</div>

	<!-- Right Side: Preview Workbench -->
	<div class="flex flex-col flex-1 items-center p-6 gap-6 relative border-l border-slate-800/80 h-full justify-between bg-slate-950/20 bg-[radial-gradient(var(--pattern-fg)_1px,transparent_0)] bg-size-[16px_16px] [--pattern-fg:rgba(255,255,255,0.08)]">
		<!-- Play/Trigger Button at top-right corner -->
		<button
			onclick={triggerPlay}
			class="absolute top-4 right-4 size-8 flex items-center justify-center bg-slate-900 hover:bg-slate-850 border border-slate-800 hover:border-cyan-500/50 hover:text-cyan-400 text-slate-400 rounded transition-all cursor-pointer shadow-lg active:scale-90 z-20"
			title="Trigger preview animation"
			aria-label="Play animation preview"
		>
			<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="size-4">
				<path stroke-linecap="round" stroke-linejoin="round" d="M5.25 5.653c0-.856.917-1.398 1.667-.986l11.54 6.347a1.125 1.125 0 0 1 0 1.972l-11.54 6.347a1.125 1.125 0 0 1-1.667-.986V5.653Z" />
			</svg>
		</button>

		<!-- Workbench Top Axis Metrics -->
		<div class="w-full flex justify-between items-center font-mono text-sm text-slate-500 pr-8">
			<span>Animation Workbench</span>
			<span>Duration: {duration}ms</span>
		</div>

		<!-- Main Animation Area -->
		<div class="flex-1 w-full flex items-center justify-center gap-12 max-sm:flex-col">
			<!-- Slider Block -->
			<div class="flex flex-col items-center gap-3">
				<span class="text-[9px] font-mono text-slate-500 uppercase">Translate & Color</span>
				<div class="w-64 h-12 bg-slate-950/80 border border-slate-800/60 rounded-full p-1 flex items-center relative overflow-hidden">
					<div
						class="size-10 rounded-full shadow-lg transition-all absolute"
						class:bg-cyan-500={!activeState}
						class:bg-violet-500={activeState}
						class:shadow-cyan-500={!activeState}
						class:shadow-violet-500={activeState}
						style="
							transform: translate3d({activeState ? '208px' : '0px'}, 0, 0);
							transition-duration: {duration}ms;
							transition-timing-function: {bezierString};
						"
					></div>
				</div>
			</div>

			<!-- Card Scale/Rotate Block -->
			<div class="flex flex-col items-center gap-3">
				<span class="text-[9px] font-mono text-slate-500 uppercase">Scale & Rotate 3D</span>
				<button
					type="button"
					class="size-24 border border-slate-800 rounded-2xl flex flex-col items-center justify-center text-center shadow-2xl transition-all cursor-pointer bg-slate-900/80 hover:border-cyan-500/40 select-none"
					class:scale-110={activeState}
					class:rotate-12={activeState}
					class:bg-slate-800={activeState}
					class:text-cyan-400={activeState}
					class:text-slate-400={!activeState}
					style="
						transform: scale({activeState ? 1.1 : 1.0}) rotate({activeState ? 12 : 0}deg);
						transition-duration: {duration}ms;
						transition-timing-function: {bezierString};
					"
					onclick={triggerPlay}
					aria-label="Scale and rotate preview box"
				>
					<span class="text-[9px] uppercase font-bold tracking-wider mt-1.5 select-none">Click Me</span>
				</button>
			</div>
		</div>

		<!-- Action Bars & Preset Easing Selector -->
		<div class="w-full flex flex-col gap-3 pt-3 border-t border-slate-800/40">
			<!-- Slider controls for duration -->
			<div class="flex items-center gap-4 w-full">
				<span class="text-[10px] font-mono text-slate-500 uppercase whitespace-nowrap">Duration</span>
				<input
					type="range"
					min="200"
					max="2000"
					step="50"
					bind:value={duration}
					aria-label="Animation duration in milliseconds"
					class="flex-1 h-1 rounded border border-slate-800 cursor-pointer duration-slider"
					style="background: linear-gradient(to right, #06b6d4 0%, #06b6d4 {((duration - 200) / 1800) * 100}%, #0f172a {((duration - 200) / 1800) * 100}%, #0f172a 100%) !important;"
				/>
				<span class="text-[10px] font-mono text-slate-400 w-12 text-right">{duration}ms</span>
			</div>

			<!-- Preset Curves Selector Segmented Radio Bar -->
			<div class="w-full flex justify-center">
				<div 
					role="radiogroup"
					aria-label="Cubic Bezier presets"
					class="w-max max-w-full bg-slate-950 border border-slate-900/60 rounded-full p-1 flex items-center gap-1 overflow-x-auto no-scrollbar font-mono"
				>
					{#each presets as prs (prs.name)}
						<button
							type="button"
							role="radio"
							aria-checked={selectedPresetName === prs.name}
							onclick={() => applyPreset(prs.p1, prs.p2, prs.name)}
							class="px-4 py-2 border rounded-full text-[11px] cursor-pointer outline-none focus:outline-none select-none transition-all whitespace-nowrap
								{selectedPresetName === prs.name
									? 'bg-cyan-500/20 border-cyan-500/30 text-cyan-300 font-semibold shadow-sm'
									: 'border-transparent text-slate-400 hover:text-slate-200 bg-transparent'}"
						>
							{prs.name}
						</button>
					{/each}
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	.duration-slider {
		-webkit-appearance: none;
		appearance: none;
		width: 100%;
		height: 4px; /* h-1 is 4px */
		border: 1px solid #1e293b !important; /* border-slate-800 */
		border-radius: 9999px !important;
		outline: none !important;
		opacity: 1 !important;
		transition: none !important;
	}

	.duration-slider:hover,
	.duration-slider:focus,
	.duration-slider:active {
		opacity: 1 !important;
		outline: none !important;
		box-shadow: none !important;
		border-color: #1e293b !important;
	}

	/* Webkit custom track override */
	.duration-slider::-webkit-slider-runnable-track {
		background: transparent !important;
		border: none !important;
		height: 4px !important;
	}

	/* Firefox custom track override */
	.duration-slider::-moz-range-track {
		background: transparent !important;
		border: none !important;
		height: 4px !important;
	}

	/* Webkit custom thumb */
	.duration-slider::-webkit-slider-thumb {
		-webkit-appearance: none;
		appearance: none;
		width: 12px;
		height: 12px;
		border-radius: 50% !important;
		background: #06b6d4 !important; /* cyan-500 */
		cursor: pointer;
		border: none !important;
		margin-top: -4px !important; /* Centering hack: (4px / 2) - (12px / 2) */
		transition: none !important;
		box-shadow: none !important;
	}

	.duration-slider::-webkit-slider-thumb:hover,
	.duration-slider::-webkit-slider-thumb:focus,
	.duration-slider::-webkit-slider-thumb:active {
		background: #06b6d4 !important;
		filter: none !important;
		box-shadow: none !important;
		transform: none !important;
	}

	/* Firefox custom thumb */
	.duration-slider::-moz-range-thumb {
		width: 12px;
		height: 12px;
		border-radius: 50% !important;
		background: #06b6d4 !important; /* cyan-500 */
		cursor: pointer;
		border: none !important;
		transition: none !important;
		box-shadow: none !important;
	}

	.duration-slider::-moz-range-thumb:hover,
	.duration-slider::-moz-range-thumb:focus,
	.duration-slider::-moz-range-thumb:active {
		background: #06b6d4 !important;
		filter: none !important;
		box-shadow: none !important;
		transform: none !important;
	}
</style>
