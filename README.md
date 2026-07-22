# TailwindRuler 📏

> An interactive visual measurement playground and spacing canvas for Tailwind CSS layouts. Built with Svelte 5 & Tailwind CSS.

## 🚀 Overview

**TailwindRuler** gives developers and designers an interactive, visual environment to inspect, measure, and tweak Tailwind CSS spacing properties—including `margin`, `padding`, `gap`, `border`, `rounded`, `ring`, and dynamic flex layouts—with live pixel (`px`), rem (`rem`), and Tailwind step (`tw`) diagnostics.

---

## ✨ Features

- 📐 **Visual Measurement Canvas**: Interactive visual ruler and overlay guides for inspecting Tailwind padding (`p-*`), margin (`m-*`), gap (`gap-*`), and border geometries.
- 🎛️ **Live Control Panel**: Real-time controls to adjust item counts, container dimensions, flex direction, justify/align parameters, ring offsets, and pseudo-elements.
- 📏 **Multi-Unit Diagnostics**: Switch seamlessly between pixels (`px`), rems (`rem`), and Tailwind spacing steps (`tw`).
- 🎨 **Backdrop & Filter Carousel**: Interactive carousel demonstrating backdrop blur, brightness, contrast, saturation, and filter effects.
- 📱 **Responsive Showcase**: Test layout behavior across custom viewport breakpoints (Mobile, Tablet, Desktop) with real-time responsive visualization.
- ⚡ **Built with Svelte 5**: Powered by Svelte 5 Runes for ultra-responsive reactivity and state management.

---

## 🛠️ Tech Stack

- **Framework**: [Svelte 5](https://svelte.dev/) / [SvelteKit](https://kit.svelte.dev/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Package Manager**: [pnpm](https://pnpm.io/)
- **Deployment**: [Netlify](https://www.netlify.com/) (`@sveltejs/adapter-netlify`)

---

## 🚦 Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- `pnpm`

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/shawn/tailwind-ruler.git
   cd tailwind-ruler
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

### Development

Start the local development server:

```bash
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Production Build

Create a production-ready build:

```bash
pnpm build
```

Preview the production build locally:

```bash
pnpm preview
```

---

## 📄 License

MIT
