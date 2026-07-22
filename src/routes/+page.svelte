<script lang="ts">
	import imageDemo from '$lib/assets/mrbituin.png';
	import Workspace from '$lib/components/Workspace.svelte';
	import ControlPanel from '$lib/components/ControlPanel.svelte';
	import ResponsiveShowcase from '$lib/components/ResponsiveShowcase.svelte';
	import Animation from '$lib/components/Animation.svelte';

	let config = $state({
		padding: 'p-6',
		margin: 'm-4',
		gap: 'gap-4',
		rounded: 'rounded-2xl',
		border: 'border',
		shadow: 'shadow-2xl',
		itemCount: 4,
		unit: 'px' as 'px' | 'rem' | 'tw',
		ring: 'ring-0',
		ringColor: 'ring-cyan-500',
		ringOffset: 'ring-offset-0',
		beforeAfter: 'none',
		flexDirection: 'row' as 'row' | 'column',
		justify: 'justify-center',
		align: 'items-center',
		itemWidth: 'w-20',
		itemHeight: 'h-16'
	});

	let activeHoverType = $state<'none' | 'padding' | 'margin' | 'gap'>('none');
	let themeSlider = $state(50);

	let filters = [
		{ name: 'blur-sm', class: 'backdrop-blur-sm' },
		{ name: 'brightness-150', class: 'backdrop-brightness-150' },
		{ name: 'grayscale', class: 'backdrop-grayscale' },
		{ name: 'contrast-150', class: 'backdrop-contrast-150' },
		{ name: 'saturate-200', class: 'backdrop-saturate-200' },
		{ name: 'sepia', class: 'backdrop-sepia' }
	];
	let selectedFilter = $state('backdrop-blur-sm');
	let activeIndex = $state(0);

	let containerWidth = $state(0);

	// Drag-to-scroll state for desktop mice
	let isDragging = $state(false);
	let startX = 0;
	let dragX = $state(0);

	// Calculate exact positioning offset in pixels
	let offsetX = $derived(containerWidth / 2 - 144 - activeIndex * 328 + dragX);

	function onMouseDown(e: MouseEvent) {
		isDragging = true;
		startX = e.pageX;
		dragX = 0;
	}

	function onMouseMove(e: MouseEvent) {
		if (!isDragging) return;
		e.preventDefault();
		dragX = e.pageX - startX;
	}

	function onMouseUpOrLeave() {
		if (!isDragging) return;
		isDragging = false;
		// Determine snap threshold
		if (dragX < -60) {
			activeIndex = (activeIndex + 1) % filters.length;
		} else if (dragX > 60) {
			activeIndex = (activeIndex - 1 + filters.length) % filters.length;
		}
		dragX = 0;
		selectedFilter = filters[activeIndex].class;
	}

	function selectFilter(filterClass: string, index: number) {
		selectedFilter = filterClass;
		activeIndex = index;
	}

	$effect(() => {
		const interval = setInterval(() => {
			if (!isDragging) {
				activeIndex = (activeIndex + 1) % filters.length;
				selectFilter(filters[activeIndex].class, activeIndex);
			}
		}, 3000);
		return () => clearInterval(interval);
	});
</script>

<svelte:head>
	<title>TailwindRuler - Interactive Tailwind Spacing & Measurement Playground</title>
	<meta
		name="description"
		content="Visual spacing canvas for Tailwind CSS layouts. Measure margins, paddings, gaps, and borders with live guidelines and DevTools-style diagnostics."
	/>
</svelte:head>

<!-- Core layout wrapper -->
<div
	class="min-h-screen bg-slate-950 text-slate-100 font-sans selection:bg-cyan-500/20 relative overflow-x-hidden"
>
	<!-- Navigation Bar -->
	<header class="sticky top-0 z-40 border-b border-slate-900 bg-slate-950/80 backdrop-blur-md">
		<div class="max-w-full px-6 h-16 flex items-center justify-between">
			<span class="font-bold text-slate-100 tracking-tight text-lg font-mono"
				>Tailwind<span class="text-cyan-400">Ruler</span></span
			>

			<!-- Actions & Navigation -->
			<div class="flex items-center gap-5">
				<nav
					class="hidden sm:flex items-center gap-5 text-xs font-mono tracking-wider uppercase text-slate-400"
				>
					<a href="#playground" class="hover:text-cyan-400 transition-colors">Playground</a>
					<a href="#showcase" class="hover:text-cyan-400 transition-colors">Showcase</a>
					<a href="#animation" class="hover:text-cyan-400 transition-colors">Animations</a>
					<button
						onclick={(e) => e.preventDefault()}
						class="uppercase hover:text-cyan-400 transition-colors cursor-pointer">Docs</button
					>
				</nav>
				<span class="hidden sm:block w-px h-4 bg-slate-900" aria-hidden="true"></span>
				<a
					href="https://github.com"
					target="_blank"
					rel="noopener noreferrer"
					class="text-slate-400 hover:text-slate-100 p-1.5 rounded-full transition-all active:scale-95 flex items-center justify-center"
					aria-label="Star on GitHub"
				>
					<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 128 128" class="w-6 h-6">
						<g fill="currentColor">
							<path
								fill-rule="evenodd"
								clip-rule="evenodd"
								d="M64 5.103c-33.347 0-60.388 27.035-60.388 60.388 0 26.682 17.303 49.317 41.297 57.303 3.017.56 4.125-1.31 4.125-2.905 0-1.44-.056-6.197-.082-11.243-16.8 3.653-20.345-7.125-20.345-7.125-2.747-6.98-6.705-8.836-6.705-8.836-5.48-3.748.413-3.67.413-3.67 6.063.425 9.257 6.223 9.257 6.223 5.386 9.23 14.127 6.562 17.573 5.02.542-3.903 2.107-6.568 3.834-8.076-13.413-1.525-27.514-6.704-27.514-29.843 0-6.593 2.36-11.98 6.223-16.21-.628-1.52-2.695-7.662.584-15.98 0 0 5.07-1.623 16.61 6.19C53.7 35 58.867 34.327 64 34.304c5.13.023 10.3.694 15.127 2.033 11.526-7.813 16.59-6.19 16.59-6.19 3.287 8.317 1.22 14.46.593 15.98 3.872 4.23 6.215 9.617 6.215 16.21 0 23.194-14.127 28.3-27.574 29.796 2.167 1.874 4.097 5.55 4.097 11.183 0 8.08-.07 14.583-.07 16.572 0 1.607 1.088 3.49 4.148 2.897 23.98-7.994 41.263-30.622 41.263-57.294C124.388 32.14 97.35 5.104 64 5.104z"
							/>
							<path
								d="M26.484 91.806c-.133.3-.605.39-1.035.185-.44-.196-.685-.605-.543-.906.13-.31.603-.395 1.04-.188.44.197.69.61.537.91zm2.446 2.729c-.287.267-.85.143-1.232-.28-.396-.42-.47-.983-.177-1.254.298-.266.844-.14 1.24.28.394.426.472.984.17 1.255zM31.312 98.012c-.37.258-.976.017-1.35-.52-.37-.538-.37-1.183.01-1.44.373-.258.97-.025 1.35.507.368.545.368 1.19-.01 1.452zm3.261 3.361c-.33.365-1.036.267-1.552-.23-.527-.487-.674-1.18-.343-1.544.336-.366 1.045-.264 1.564.23.527.486.686 1.18.333 1.543zm4.5 1.951c-.147.473-.825.688-1.51.486-.683-.207-1.13-.76-.99-1.238.14-.477.823-.7 1.512-.485.683.206 1.13.756.988 1.237zm4.943.361c.017.498-.563.91-1.28.92-.723.017-1.308-.387-1.315-.877 0-.503.568-.91 1.29-.924.717-.013 1.306.387 1.306.88zm4.598-.782c.086.485-.413.984-1.126 1.117-.7.13-1.35-.172-1.44-.653-.086-.498.422-.997 1.122-1.126.714-.123 1.354.17 1.444.663zm0 0"
							/>
						</g>
					</svg>
				</a>
			</div>
		</div>
	</header>

	<!-- Parent Grid Layout -->
	<div
		class="grid min-h-dvh grid-cols-1 grid-rows-[1fr_1px_auto_1px_auto] justify-center [--gutter-width:2.5rem] md:-mx-4 md:grid-cols-[var(--gutter-width)_minmax(0,var(--breakpoint-2xl))_var(--gutter-width)] lg:mx-0"
	>
		<!-- Left Border -->
		<div
			class="col-start-1 row-span-full row-start-1 hidden border-x border-x-(--pattern-fg) bg-[repeating-linear-gradient(315deg,var(--pattern-fg)_0,var(--pattern-fg)_1px,transparent_0,transparent_50%)] bg-size-[10px_10px] bg-fixed [--pattern-fg:var(--color-black)]/5 md:block dark:[--pattern-fg:var(--color-white)]/10 z-30"
		></div>

		<!-- Right Border -->
		<div
			class="col-start-3 row-span-full row-start-1 hidden border-x border-x-(--pattern-fg) bg-[repeating-linear-gradient(315deg,var(--pattern-fg)_0,var(--pattern-fg)_1px,transparent_0,transparent_50%)] bg-size-[10px_10px] bg-fixed [--pattern-fg:var(--color-black)]/5 md:block dark:[--pattern-fg:var(--color-white)]/10 z-30"
		></div>

		<!-- Main Content Wrapper -->
		<div
			class="col-start-1 md:col-start-2 row-span-full row-start-1 min-h-screen flex flex-col relative"
		>
			<!-- Measurement Guide Spacer -->
			<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
			<div
				aria-hidden="true"
				class="flex h-16 items-end px-2 font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-24 dark:text-slate-400/25"
			>
				<span class="hidden max-sm:inline">text-4xl{' '}</span><span class="hidden sm:max-lg:inline"
					>text-5xl{' '}</span
				><span class="hidden lg:inline">text-6xl{' '}</span
				>text-slate-100{' '}tracking-tighter{' '}<span class="max-sm:hidden">text-balance</span>
			</div>

			<!-- Hero Section -->
			<section
				class="max-w-full px-2 text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
			>
				<h1
					class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium max-sm:px-4 sm:text-5xl lg:text-6xl whitespace-pre-wrap"
				>
					Visualize the box model.<br />Master Tailwind CSS spacing.
				</h1>
			</section>

			<!-- Hero Description Guide Spacer -->
			<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
			<div
				aria-hidden="true"
				class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
			>
				<span>text-lg/7{' '}</span><span>text-gray-400{' '}</span>
			</div>

			<!-- Hero Description Section -->
			<section
				class="px-2 max-w-full text-start relative z-35 text-pretty w-full before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
			>
				<p class="relative z-10 text-gray-400 text-lg/7 max-w-2xl font-medium">
					A simple interactive site in appreciation to
					<span class="text-sky-400 decoration-sky-400/50 transition-colors"> Tailwind CSS </span>.
				</p>
			</section>

			<!-- Control Panel & Playground Sandbox Section -->
			<section id="playground" class="scroll-mt-20 flex flex-col w-full border-t border-slate-900">
				<div>
					<!-- Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-12 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-12 dark:text-slate-400/25"
					>
						<span>text-4xl{' '}</span><span>text-slate-100{' '}</span>tracking-tighter{' '}<span
							class="max-sm:hidden">text-balance</span
						>
					</div>

					<section
						class="px-2 max-w-full text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<h2
							class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium sm:text-4xl lg:text-4xl whitespace-pre text-slate-100 text-start"
						>
							Control Panel
						</h2>
					</section>

					<!-- Description Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
					>
						<span>text-md{' '}</span><span>text-slate-400{' '}</span>
					</div>

					<section
						class="px-2 max-w-full text-start relative z-35 text-pretty w-full before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<p class="relative z-10 text-slate-400 text-md pt-2 pb-0.5 text-pretty max-w-xl">
							Configure margins, padding, gaps, and borders to see precise guidelines, overlays, and
							layout behaviors in real-time.
						</p>
					</section>
				</div>

				<!-- Playground Sandbox Area -->
				<div
					class="max-w-full px-0 relative z-10 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
				>
					<div class="flex flex-col w-full">
						<div
							class="grid grid-cols-1 lg:grid-cols-[380px_1fr] border border-slate-800/80 bg-slate-950 overflow-hidden shadow-2xl"
						>
							<ControlPanel bind:config bind:activeHoverType />
							<Workspace bind:config bind:activeHoverType />
						</div>
					</div>
				</div>
			</section>

			<!-- Theme Comparison Section -->
			<section id="showcase" class="scroll-mt-20 flex flex-col w-full border-t border-slate-900">
				<div class="">
					<!-- Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-12 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-12 dark:text-slate-400/25"
					>
						<span>text-4xl{' '}</span><span>text-slate-100{' '}</span>tracking-tighter{' '}<span
							class="max-sm:hidden">text-balance</span
						>
					</div>
					<section
						class="px-2 max-w-full text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<h2
							class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium sm:text-4xl lg:text-4xl whitespace-pre text-slate-100 text-start"
						>
							Light & Dark Mode
						</h2>
					</section>
					<!-- Description Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
					>
						<span>text-md{' '}</span><span>text-slate-400{' '}</span>
					</div>
					<section
						class="px-2 max-w-full text-start relative z-35 text-pretty w-full before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<p class="relative z-10 text-slate-400 text-md pt-2 pb-0.5 text-pretty max-w-xl">
							Compare light and dark theme configurations side-by-side. Drag the interactive
							vertical divider to preview how components adapt to dark mode in real-time.
						</p>
					</section>
				</div>

				<!-- Comparison Slider Outer Wrapper -->
				<div class="relative w-full h-[550px] select-none">
					<!-- Comparison Slider Dotted Pattern Container -->
					<div
						class="relative w-full h-full border-slate-900 bg-slate-950/40 backdrop-blur-sm overflow-hidden flex items-center justify-center"
						style="background-image: radial-gradient(circle, rgba(255,255,255,0.15) 1px, transparent 1px); background-size: 20px 20px;"
					>
						<div class="isolate flex h-full w-full items-center justify-center">
							<div
								class="relative grid h-112 w-[375px] grid-cols-1 grid-rows-1 overflow-hidden rounded-t-4xl bg-gray-950/10 outline outline-gray-950/10 dark:outline-white/10 group shadow-2xl"
							>
								<div class="col-start-1 row-start-1">
									<img
										class="absolute inset-0 [clip:rect(0px,calc(var(--midpoint)-var(--offset)),621px,0px)]"
										src="/_next/static/media/dark-mode.light.0tx34lu8jwt_1.png"
										style="--offset: {(0.5 - themeSlider / 100) *
											375}px; --midpoint: calc(375px / 2);"
										alt="Tailwind CSS UI Light Mode Preview"
									/>
								</div>
								<div class="col-start-1 row-start-1">
									<img
										src="/_next/static/media/dark-mode.dark.11szx9d7s4zjz.png"
										alt="Tailwind CSS UI Dark Mode Preview"
									/>
								</div>

								<!-- VERTICAL SLIDER HANDLE & DIVIDER -->
								<div
									class="absolute top-0 bottom-0 w-0.5 bg-linear-to-b from-cyan-500/20 via-cyan-400 to-cyan-500/20 pointer-events-none z-10"
									style="left: {themeSlider}%"
								>
									<div
										class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-9 h-9 rounded-full bg-slate-950 border border-slate-800 text-slate-300 flex items-center justify-center cursor-ew-resize group-hover:scale-110 transition-all duration-150 shadow-lg shadow-cyan-500/10"
									>
										<svg
											xmlns="http://www.w3.org/2000/svg"
											fill="none"
											viewBox="0 0 24 24"
											stroke-width="2.5"
											stroke="currentColor"
											class="w-4 h-4"
										>
											<path
												stroke-linecap="round"
												stroke-linejoin="round"
												d="M8.25 15 12 18.75 15.75 15m-7.5-6L12 5.25 15.75 9"
												class="rotate-90"
											/>
										</svg>
									</div>
								</div>

								<!-- SLIDER RANGE INPUT -->
								<input
									type="range"
									aria-label="Light and dark theme comparison slider"
									min="0"
									max="100"
									bind:value={themeSlider}
									class="absolute inset-0 w-full h-full opacity-0 cursor-ew-resize z-20"
								/>
							</div>
						</div>
					</div>
				</div>
			</section>

			<!-- Backdrop Filters Showcase Section -->
			<section
				id="filters-showcase"
				class="scroll-mt-20 flex flex-col w-full border-t border-slate-900"
			>
				<div>
					<!-- Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-12 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-12 dark:text-slate-400/25"
					>
						<span>text-4xl{' '}</span><span>text-slate-100{' '}</span>tracking-tighter{' '}<span
							class="max-sm:hidden">text-balance</span
						>
					</div>
					<section
						class="px-2 max-w-full text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<h2
							class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium sm:text-4xl lg:text-4xl whitespace-pre text-slate-100 text-start"
						>
							Backdrop Filters
						</h2>
					</section>
					<!-- Description Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
					>
						<span>text-md{' '}</span><span>text-slate-400{' '}</span>
					</div>
					<section
						class="px-2 max-w-full text-start relative z-35 text-pretty w-full flex flex-col sm:flex-row justify-between sm:items-end gap-1 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<p class="relative z-10 text-slate-400 text-md pt-2 pb-0.5 text-pretty max-w-xl">
							Interact with various backdrop filter effects. Swipe the card slider or select a
							preset option below to test Tailwind CSS blur, grayscale, and saturation utilities.
						</p>
						<span
							class="relative z-10 text-[10px] text-slate-500 font-mono sm:mb-1.5 whitespace-nowrap"
						>
							Photo credits to mr bituin
						</span>
					</section>
				</div>

				<!-- Filters Showcase Outer Wrapper -->
				<div class="relative w-full h-[550px] select-none flex flex-col">
					<!-- Slider Container matching Left card's border and padding -->
					<div
						bind:clientWidth={containerWidth}
						class="relative w-full flex-1 border border-slate-900 bg-slate-950/40 backdrop-blur-sm overflow-hidden flex items-center justify-start"
						style="background-image: radial-gradient(circle, rgba(255,255,255,0.15) 1px, transparent 1px); background-size: 20px 20px;"
					>
						<div
							class="@container relative flex size-full items-center justify-start overflow-hidden"
						>
							<!-- svelte-ignore a11y_no_static_element_interactions -->
							<div
								onmousedown={onMouseDown}
								onmousemove={onMouseMove}
								onmouseup={onMouseUpOrLeave}
								onmouseleave={onMouseUpOrLeave}
								class="no-scrollbar z-10 -my-1 flex gap-10 w-full select-none
								{isDragging ? 'cursor-grabbing' : 'cursor-grab'}"
								style="scrollbar-width: none; -ms-overflow-style: none;
								transform: translate3d({offsetX}px, -55px, 0);
								transition: {isDragging ? 'none' : 'transform 0.5s cubic-bezier(0.25, 1, 0.5, 1)'};
								width: max-content; will-change: transform;"
							>
								<!-- Blur -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-blur-sm', 0)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-blur-sm' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">blur-sm</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-blur-sm"></div>
									</div>
								</div>

								<!-- Brightness -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-brightness-150', 1)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-brightness-150' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">
										brightness-150
									</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-brightness-150"></div>
									</div>
								</div>

								<!-- Grayscale -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-grayscale', 2)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-grayscale' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">grayscale</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-grayscale"></div>
									</div>
								</div>

								<!-- Contrast -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-contrast-150', 3)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-contrast-150' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">
										contrast-150
									</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-contrast-150"></div>
									</div>
								</div>

								<!-- Saturate -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-saturate-200', 4)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-saturate-200' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">
										saturate-200
									</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-saturate-200"></div>
									</div>
								</div>

								<!-- Sepia -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									data-target="true"
									onclick={() => selectFilter('backdrop-sepia', 5)}
									class="flex flex-col items-center gap-2 flex-none cursor-pointer
									{selectedFilter === 'backdrop-sepia' ? 'opacity-100' : 'opacity-40'}"
									aria-hidden="true"
									tabindex="-1"
								>
									<div class="font-mono text-[13px]/7 text-gray-950 dark:text-white">sepia</div>
									<div
										class="shadow ring inset-ring ring-gray-950/10 inset-ring-white/20 rounded-lg overflow-hidden"
									>
										<div class="size-72 bg-white/15 backdrop-sepia"></div>
									</div>
								</div>
							</div>

							<!-- Center background image (shifted to match visual vertical center of cards) -->
							<div
								class="absolute inset-0 flex items-center justify-center pointer-events-none select-none z-0"
								style="transform: translate3d(0, -40px, 0);"
							>
								<img
									alt="Filter Backdrop Preview"
									src={imageDemo}
									class="size-64 inset-ring inset-ring-gray-950/10 object-cover rounded-xl shadow-xl"
								/>
							</div>

							<!-- Segmented Radio Selector inside dotted container -->
							<div
								role="radiogroup"
								aria-label="Backdrop filter presets"
								class="absolute bottom-5 left-1/2 -translate-x-1/2 z-20 bg-slate-950/80 border border-slate-900/60 backdrop-blur-md rounded-full p-1 flex items-center gap-0.5 shadow-xl w-max min-w-max whitespace-nowrap"
							>
								{#each filters as filter, idx (filter.name)}
									<button
										role="radio"
										aria-checked={selectedFilter === filter.class}
										onclick={() => selectFilter(filter.class, idx)}
										class="px-3 py-1.5 rounded-full text-[11px] font-mono cursor-pointer outline-none focus:outline-none select-none
										{selectedFilter === filter.class
											? 'bg-slate-800 text-cyan-400 font-semibold border-t border-slate-700/50 shadow-sm shadow-black/40'
											: 'text-slate-400 hover:text-slate-200 bg-transparent'}"
									>
										{filter.name}
									</button>
								{/each}
							</div>
						</div>
					</div>
				</div>
			</section>

			<!-- Responsive Design Section -->
			<section
				id="responsive-showcase"
				class="scroll-mt-20 flex flex-col relative z-10 w-full border-t border-slate-900 animate-fade-in"
			>
				<div>
					<!-- Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-12 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-12 dark:text-slate-400/25"
					>
						<span>text-4xl{' '}</span><span>text-slate-100{' '}</span>tracking-tighter{' '}<span
							class="max-sm:hidden">text-balance</span
						>
					</div>

					<div
						class="px-2 max-w-full text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<h2
							class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium sm:text-4xl lg:text-4xl whitespace-pre text-slate-100 font-sans text-start"
						>
							Responsive Design
						</h2>
					</div>

					<!-- Description Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
					>
						<span>text-md{' '}</span><span>text-slate-400{' '}</span>
					</div>

					<div
						class="px-2 max-w-full text-start relative z-35 text-pretty w-full before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<p class="relative z-10 text-slate-400 text-md pt-2 pb-0.5 text-pretty max-w-xl">
							Use container queries to style elements based on the size of their parent container.
							Drag the handle on the right or select a preset to resize the card.
						</p>
					</div>
				</div>

				<ResponsiveShowcase />
			</section>

			<!-- Animation Section -->
			<section
				id="animation"
				class="scroll-mt-20 flex flex-col relative z-10 w-full border-t border-slate-900 animate-fade-in"
			>
				<div>
					<!-- Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-12 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-12 dark:text-slate-400/25"
					>
						<span>text-4xl{' '}</span><span>text-slate-100{' '}</span>tracking-tighter{' '}<span
							class="max-sm:hidden">text-balance</span
						>
					</div>

					<div
						class="px-2 max-w-full text-start relative z-35 before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<h2
							class="relative z-10 text-4xl tracking-tighter text-balance max-lg:font-medium sm:text-4xl lg:text-4xl whitespace-pre text-slate-100 font-sans text-start"
						>
							Animation
						</h2>
					</div>

					<!-- Description Measurement Guide Spacer -->
					<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
					<div
						aria-hidden="true"
						class="px-2 flex h-6 items-end font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-8 dark:text-slate-400/25"
					>
						<span>text-md{' '}</span><span>text-slate-400{' '}</span>
					</div>

					<div
						class="px-2 max-w-full text-start relative z-35 text-pretty w-full before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
					>
						<p class="relative z-10 text-slate-400 text-md pt-2 pb-0.5 text-pretty max-w-xl">
							Design custom cubic-bezier transition curves. Drag the control anchors to define
							acceleration rates (including overshoots and bounces) and preview their behavior.
						</p>
					</div>
				</div>

				<Animation />
			</section>

			<!-- Footer Guide Spacer -->
			<!-- eslint-disable-next-line svelte/no-useless-mustaches -->
			<div
				aria-hidden="true"
				class="flex h-16 items-end px-2 font-mono text-xs/6 whitespace-pre text-gray-200 max-sm:px-4 sm:h-24 dark:text-slate-400/25"
			>
				<span>font-mono{' '}</span><span>text-xs{' '}</span><span>text-center{' '}</span><span
					>text-slate-500{' '}</span
				>
			</div>

			<!-- Footer -->
			<footer
				class="bg-slate-950 py-6 relative z-35 text-slate-500 font-mono text-xs text-center before:absolute before:top-0 before:h-px before:w-[200vw] before:bg-gray-800 before:left-[-100vw] after:absolute after:bottom-0 after:h-px after:w-[200vw] after:bg-gray-800 after:left-[-100vw]"
			>
				<div
					class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-4"
				>
					<div>© 2026 TailwindRuler. Proudly made with svelte.</div>
					<div class="flex items-center gap-6">
						<a
							href="https://tailwindcss.com"
							target="_blank"
							rel="noopener noreferrer"
							class="hover:text-slate-350 transition-colors">tailwindcss.com</a
						>
						<span class="opacity-20">•</span>
						<a
							href="https://svelte.dev"
							target="_blank"
							rel="noopener noreferrer"
							class="hover:text-slate-350 transition-colors">svelte.dev</a
						>
					</div>
				</div>
			</footer>
		</div>
	</div>
</div>

<style>
	.backdrop-blur-sm {
		backdrop-filter: blur(4px) !important;
		-webkit-backdrop-filter: blur(4px) !important;
	}
	.backdrop-brightness-150 {
		backdrop-filter: brightness(1.5) !important;
		-webkit-backdrop-filter: brightness(1.5) !important;
	}
	.backdrop-grayscale {
		backdrop-filter: grayscale(1) !important;
		-webkit-backdrop-filter: grayscale(1) !important;
	}
	.backdrop-contrast-150 {
		backdrop-filter: contrast(1.5) !important;
		-webkit-backdrop-filter: contrast(1.5) !important;
	}
	.backdrop-saturate-200 {
		backdrop-filter: saturate(2) !important;
		-webkit-backdrop-filter: saturate(2) !important;
	}
	.backdrop-sepia {
		backdrop-filter: sepia(1) !important;
		-webkit-backdrop-filter: sepia(1) !important;
	}
</style>
