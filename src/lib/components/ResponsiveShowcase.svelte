<script lang="ts">
	// Responsive Design Showcase Svelte 5 component
	let containerWidth = $state(1280);
	let marginRight = $state(0);
	let isInitialized = $state(false);
	let isDragging = $state(false);
	
	let startMarginRight = 0;
	let startMouseX = 0;

	// Card width derived from containerWidth and marginRight
	let cardWidth = $derived(Math.max(375, containerWidth - marginRight));

	// Initialize marginRight once containerWidth is measured
	$effect(() => {
		if (containerWidth && !isInitialized) {
			marginRight = Math.max(0, containerWidth - 768); // start at 768px width (medium)
			isInitialized = true;
		}
	});

	const presets = [
		{ name: 'Mobile', width: 375 },
		{ name: 'sm', width: 640 },
		{ name: 'md', width: 768 },
		{ name: 'lg', width: 1024 },
		{ name: 'xl', width: 1280 }
	];

	let activePreset = $derived(
		cardWidth < 640 ? 'Mobile' :
		cardWidth < 768 ? 'sm' :
		cardWidth < 1024 ? 'md' :
		cardWidth < 1280 ? 'lg' : 'xl'
	);

	// Quick helper to set the width based on predefined breakpoints
	function setPresetBreakpoint(width: number) {
		marginRight = Math.max(0, Math.min(containerWidth - 375, containerWidth - width));
	}

	function onDragStart(e: MouseEvent | TouchEvent) {
		isDragging = true;
		startMarginRight = marginRight;
		const pageX = 'touches' in e ? e.touches[0].pageX : e.pageX;
		startMouseX = pageX;

		window.addEventListener('mousemove', onDragMove);
		window.addEventListener('mouseup', onDragEnd);
		window.addEventListener('touchmove', onDragMove, { passive: false });
		window.addEventListener('touchend', onDragEnd);
	}

	function onDragMove(e: MouseEvent | TouchEvent) {
		if (!isDragging) return;
		const pageX = 'touches' in e ? e.touches[0].pageX : e.pageX;
		const deltaX = pageX - startMouseX;

		// Move handle left: increases marginRight (shrinks card)
		// Move handle right: decreases marginRight (expands card)
		marginRight = Math.max(0, Math.min(containerWidth - 375, startMarginRight - deltaX));
	}

	function onDragEnd() {
		isDragging = false;
		window.removeEventListener('mousemove', onDragMove);
		window.removeEventListener('mouseup', onDragEnd);
		window.removeEventListener('touchmove', onDragMove);
		window.removeEventListener('touchend', onDragEnd);
	}
	function handleResizeKeyDown(e: KeyboardEvent) {
		const step = 20; // 20px steps for responsiveness resizing
		if (e.key === 'ArrowLeft') {
			// Shrink card width: increases marginRight
			marginRight = Math.max(0, Math.min(containerWidth - 375, marginRight + step));
			e.preventDefault();
		} else if (e.key === 'ArrowRight') {
			// Expand card width: decreases marginRight
			marginRight = Math.max(0, Math.min(containerWidth - 375, marginRight - step));
			e.preventDefault();
		}
	}
</script>

<!-- Main Simulator Outer Container -->
<div 
	class="h-[580px] relative overflow-hidden bg-gray-950/2.5 after:pointer-events-none after:absolute after:inset-0 after:inset-ring after:inset-ring-gray-950/5 dark:after:inset-ring-white/10 bg-[radial-gradient(var(--pattern-fg)_1px,transparent_0)] bg-size-[10px_10px] bg-fixed [--pattern-fg:var(--color-gray-950)]/5 dark:[--pattern-fg:var(--color-white)]/10"
>
	<div 
		class="group flex flex-col justify-center h-full gap-2 p-6 pb-20"
		data-has-sm={cardWidth >= 640 ? 'true' : undefined}
		data-has-md={cardWidth >= 768 ? 'true' : undefined}
		data-has-lg={cardWidth >= 1024 ? 'true' : undefined}
		data-has-xl={cardWidth >= 1280 ? 'true' : undefined}
		data-dragging={isDragging ? 'true' : undefined}
	>
		<!-- Top axis ticks & labels -->
		<div aria-hidden="true" class="flex justify-start not-sm:hidden">
			<!-- Mobile -->
			<div class="flex w-10 shrink-0 grow-0 gap-2">
				<div class="h-8 w-px shrink-0 bg-gray-950/20 dark:bg-white/30"></div>
				<span class="text-gray-950 dark:text-white">
					<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">Mobile</div>
				</span>
			</div>
			<!-- sm -->
			<div class="ml-150 flex w-32 shrink-0 grow-0 gap-2">
				<div class="h-8 w-px shrink-0 bg-gray-950/20 not-group-has-data-sm:bg-gray-950/5 dark:bg-white/30 dark:not-group-has-data-sm:bg-white/10"></div>
				<span class="not-group-has-data-sm:opacity-40">
					<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">sm</div>
				</span>
			</div>
			<!-- md -->
			<div class="flex w-64 shrink-0 grow-0 gap-2">
				<div class="h-8 w-px shrink-0 bg-gray-950/20 not-group-has-data-md:bg-gray-950/5 dark:bg-white/30 dark:not-group-has-data-md:bg-white/10"></div>
				<span class="not-group-has-data-md:opacity-40">
					<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">md</div>
				</span>
			</div>
			<!-- lg -->
			<div class="flex w-64 shrink-0 grow-0 gap-2">
				<div class="h-8 w-px shrink-0 bg-gray-950/20 not-group-has-data-lg:bg-gray-950/5 dark:bg-white/30 dark:not-group-has-data-lg:bg-white/10"></div>
				<span class="not-group-has-data-lg:opacity-40">
					<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">lg</div>
				</span>
			</div>
			<!-- xl -->
			<div class="flex w-64 shrink-0 grow-0 gap-2">
				<div class="h-8 w-px shrink-0 bg-gray-950/20 not-group-has-data-xl:bg-gray-950/5 dark:bg-white/30 dark:not-group-has-data-xl:bg-white/10"></div>
				<span class="not-group-has-data-xl:opacity-40">
					<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">xl</div>
				</span>
			</div>
		</div>

		<!-- Container Area with Resizable Card & Handles -->
		<div class="relative w-full" bind:clientWidth={containerWidth}>
			<!-- Container with dynamic width driven by margin-right -->
			<div class="@container max-sm:mr-0!" style="margin-right: {marginRight}px;">
				<div class="relative grid gap-10 rounded-t-2xl bg-white p-6 pb-10 ring ring-gray-950/5 @min-[theme(--breakpoint-lg)]:grid-cols-2 @min-[theme(--breakpoint-lg)]:px-20 @min-[theme(--breakpoint-lg)]:py-8 @min-[theme(--breakpoint-lg)]:pb-10 dark:bg-gray-950 dark:ring-white/10 h-[440px]">
					<!-- Content Section -->
					<div class="flex flex-1 flex-col">
						<!-- Top mobile/tablet small layout image banner -->
						<div class="relative mb-4 overflow-hidden rounded-lg @max-[theme(--breakpoint-xl)]:-mx-4 @max-[theme(--breakpoint-xl)]:-mt-4 @min-[theme(--breakpoint-lg)]:hidden">
							<div class="grid grid-cols-1 gap-2 @min-[theme(--breakpoint-sm)]:grid-cols-4">
								<img alt="" src="/_next/static/media/responsive-1.10chodfonif1e.png" class="h-48 w-full rounded-lg bg-gray-950/5 object-cover @min-[theme(--breakpoint-sm)]:col-span-2 @min-[theme(--breakpoint-sm)]:h-40">
								<img alt="" src="/_next/static/media/responsive-2.0cdenvbjn04n3.png" class="col-span-2 h-48 w-full rounded-lg bg-gray-950/5 object-cover @max-[theme(--breakpoint-sm)]:hidden @min-[theme(--breakpoint-md)]:col-span-1 @min-[theme(--breakpoint-sm)]:h-40">
								<img alt="" src="/_next/static/media/responsive-3.00654hu_8u-c4.png" class="h-48 w-full rounded-lg bg-gray-950/5 object-cover @max-[theme(--breakpoint-md)]:hidden @min-[theme(--breakpoint-sm)]:h-40">
							</div>
							<div class="absolute inset-0 flex flex-col justify-end gap-2 bg-linear-to-t from-gray-950 via-gray-950/40 to-transparent p-6 @min-[theme(--breakpoint-sm)]:hidden">
								<span class="text-sm/6 font-semibold text-white/80">Entire house</span>
								<span class="text-xl/6 font-semibold text-white">Beach House on Lake Huron</span>
							</div>
						</div>

						<span class="font-medium text-gray-500 @max-[theme(--breakpoint-sm)]:hidden dark:text-gray-500">Entire house</span>
						
						<div class="grid grid-cols-1 gap-4 @min-[theme(--breakpoint-sm)]:grid-cols-[1fr_auto] @min-[theme(--breakpoint-xl)]:grid-cols-1">
							<div>
								<h3 class="mt-2 text-3xl font-semibold text-gray-950 @max-[theme(--breakpoint-sm)]:hidden dark:text-white">Beach House on Lake Huron</h3>
								<span class="mt-2 flex gap-2">
									<span class="flex items-center gap-1 text-pink-600 dark:text-pink-500">
										<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true" class="size-4">
											<path fill-rule="evenodd" d="M8 1.75a.75.75 0 0 1 .692.462l1.41 3.393 3.664.293a.75.75 0 0 1 .428 1.317l-2.791 2.39.853 3.575a.75.75 0 0 1-1.12.814L7.998 12.08l-3.135 1.915a.75.75 0 0 1-1.12-.814l.852-3.574-2.79-2.39a.75.75 0 0 1 .427-1.318l3.663-.293 1.41-3.393A.75.75 0 0 1 8 1.75Z" clip-rule="evenodd"></path>
										</svg>
										<span class="text-sm/6 font-medium">4.86</span>
									</span>
									<span class="text-sm/6 text-gray-500">(128 reviews)</span>
									<span class="text-pink-300 dark:text-gray-600">·</span>
									<span class="text-sm/6 font-medium text-pink-600 dark:text-pink-500">Bayfield, ON</span>
								</span>
							</div>
							<div class="@min-[theme(--breakpoint-lg)]:hidden">
								<button type="button" class="w-full rounded-lg bg-pink-500 px-3 py-2 text-sm/6 font-bold text-white hover:bg-pink-400 transition-colors cursor-pointer @min-[theme(--breakpoint-sm)]:w-auto">Check availability</button>
							</div>
						</div>

						<div>
							<p class="mt-4 line-clamp-2 text-sm/6 text-gray-600 @min-[theme(--breakpoint-xl)]:max-w-md dark:text-gray-400">
								This sunny and spacious beach house is for those seeking a premium lakeside getaway. Experience modern architecture on the beautiful shores of Lake Huron.
								<span class="hidden font-bold text-pink-600 before:text-white sm:@max-[theme(--breakpoint-sm)]:inline-block dark:text-pink-500">Show more</span>
							</p>
							<span class="mt-3 inline-block shrink-0 text-sm/6 font-semibold text-pink-600 dark:text-pink-500 cursor-pointer hover:text-pink-400">Show more</span>
						</div>

						<div class="mt-6 @max-[theme(--breakpoint-lg)]:hidden">
							<button type="button" class="w-auto rounded-lg bg-pink-500 px-3 py-2 text-sm/6 font-bold text-white hover:bg-pink-400 transition-colors cursor-pointer">Check availability</button>
						</div>
					</div>

					<!-- Desktop/Large screen image gallery grid -->
					<div class="grid grid-cols-4 grid-rows-2 gap-2 self-start @max-[theme(--breakpoint-lg)]:hidden">
						<img alt="" src="/_next/static/media/responsive-1.10chodfonif1e.png" class="col-span-4 h-[150px] w-full rounded-lg bg-gray-950/5 object-cover @min-[theme(--breakpoint-xl)]:col-span-2 @min-[theme(--breakpoint-xl)]:row-span-2 @min-[theme(--breakpoint-xl)]:aspect-square @min-[theme(--breakpoint-xl)]:h-[308px]">
						<img alt="" src="/_next/static/media/responsive-2.0cdenvbjn04n3.png" class="col-span-2 h-[150px] w-full rounded-lg bg-gray-950/5 object-cover @max-[theme(--breakpoint-xl)]:aspect-square @min-[theme(--breakpoint-xl)]:col-span-1">
						<img alt="" src="/_next/static/media/responsive-3.00654hu_8u-c4.png" class="col-span-2 h-[150px] w-full rounded-lg bg-gray-950/5 object-cover @max-[theme(--breakpoint-xl)]:aspect-square @min-[theme(--breakpoint-xl)]:col-span-1">
						<div class="contents @max-[theme(--breakpoint-xl)]:hidden">
							<img alt="" src="/_next/static/media/responsive-4.0tgrujz.2n-61.png" class="aspect-square size-[150px] rounded-lg bg-gray-950/5 object-cover">
							<img alt="" src="/_next/static/media/responsive-5.0o6kz.kakewtv.png" class="aspect-square size-[150px] rounded-lg bg-gray-950/5 object-cover">
						</div>
					</div>
				</div>
			</div>

			<!-- Drag resize handle -->
			<div>
				<!-- svelte-ignore a11y_no_noninteractive_element_to_interactive_role -->
				<div title="Drag to resize" 
					role="slider"
					aria-label="Resize preview width"
					tabindex="0"
					aria-valuenow={cardWidth}
					aria-valuemin="375"
					aria-valuemax={containerWidth}
					onkeydown={handleResizeKeyDown}
					class="pointer-events-auto absolute top-1/2 -right-4 z-50 -mt-6 h-12 w-1.5 cursor-ew-resize rounded-full max-lg:hidden bg-slate-950/30 group-data-dragging:bg-pink-500/80 hover:bg-pink-500/80 dark:bg-slate-600 dark:group-data-dragging:bg-pink-400 dark:hover:bg-pink-400 transition-colors focus:outline-none focus:ring-2 focus:ring-pink-500"
					draggable="false" 
					style="transform: translateX(-{marginRight}px); user-select: none; touch-action: pan-y;"
					onmousedown={onDragStart}
					ontouchstart={onDragStart}
				></div>
			</div>
		</div>
	</div>

	<!-- Width debug tracker (permanently visible at the bottom) -->
	<div class="absolute bottom-7 left-6 font-mono text-[11px] text-slate-400 z-20">
		Width: <span class="text-pink-500 dark:text-pink-400 font-semibold">{Math.round(cardWidth)}px</span>
	</div>

	<!-- Segmented Radio Selector inside dotted container -->
	<div 
		role="radiogroup"
		aria-label="Responsive width presets"
		class="absolute bottom-5 left-1/2 -translate-x-1/2 z-20 bg-slate-950/80 border border-slate-900/60 backdrop-blur-md rounded-full p-1 flex items-center gap-0.5 shadow-xl w-max min-w-max whitespace-nowrap"
	>
		{#each presets as preset (preset.name)}
			<button 
				role="radio"
				aria-checked={activePreset === preset.name}
				onclick={() => setPresetBreakpoint(preset.width)}
				class="px-3 py-1.5 rounded-full text-[11px] font-mono cursor-pointer outline-none focus:outline-none select-none
					{activePreset === preset.name 
						? 'bg-slate-800 text-cyan-400 font-semibold border-t border-slate-700/50 shadow-sm shadow-black/40' 
						: 'text-slate-400 hover:text-slate-200 bg-transparent'}"
			>
				{preset.name}
			</button>
		{/each}
	</div>
</div>

<style>
	/* Custom CSS rules to support Tailwind v4 fallback for group-has selectors */
	.group:not([data-has-sm]) .not-group-has-data-sm\:bg-gray-950\/5 {
		background-color: rgba(3, 7, 18, 0.05) !important;
	}
	.group:not([data-has-sm]) .not-group-has-data-sm\:opacity-40 {
		opacity: 0.4 !important;
	}

	.group:not([data-has-md]) .not-group-has-data-md\:bg-gray-950\/5 {
		background-color: rgba(3, 7, 18, 0.05) !important;
	}
	.group:not([data-has-md]) .not-group-has-data-md\:opacity-40 {
		opacity: 0.4 !important;
	}

	.group:not([data-has-lg]) .not-group-has-data-lg\:bg-gray-950\/5 {
		background-color: rgba(3, 7, 18, 0.05) !important;
	}
	.group:not([data-has-lg]) .not-group-has-data-lg\:opacity-40 {
		opacity: 0.4 !important;
	}

	.group:not([data-has-xl]) .not-group-has-data-xl\:bg-gray-950\/5 {
		background-color: rgba(3, 7, 18, 0.05) !important;
	}
	.group:not([data-has-xl]) .not-group-has-data-xl\:opacity-40 {
		opacity: 0.4 !important;
	}
</style>
