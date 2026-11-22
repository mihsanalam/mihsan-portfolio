# Mihsan Alam — Portfolio

[![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://reactjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Personal portfolio website showcasing my experience, skills, and projects as a **Full Stack Engineer**.

**Live site:** [https://www.mihsanalam.com](https://www.mihsanalam.com)

---

## 📸 Preview

<table>
  <tr>
    <td><b>Desktop View</b></td>
    <td><b>Mobile View</b></td>
  </tr>
  <tr>
    <td><img src="https://via.placeholder.com/600x400?text=Desktop+Preview" width="600" alt="Desktop preview of Mihsan Alam portfolio"/></td>
    <td><img src="https://via.placeholder.com/400x600?text=Mobile+Preview" width="400" alt="Mobile preview of Mihsan Alam portfolio"/></td>
  </tr>
</table>

> Replace the placeholder images above with actual screenshots of your deployed site.

---

## 🚀 Tech Stack

| Category | Technology |
|----------|------------|
| **Framework** | [Next.js 14](https://nextjs.org/) (App Router) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) |
| **Animations** | [Framer Motion](https://www.framer.com/motion/) + pure-CSS |
| **Icons** | [Lucide React](https://lucide.dev/) & [React Icons](https://react-icons.github.io/react-icons/) |
| **Theming** | [next-themes](https://github.com/pacocoursey/next-themes) |
| **Galleries** | [react-photo-view](https://www.npmjs.com/package/react-photo-view) |
| **Scroll** | [lenis](https://github.com/studio-freight/lenis) |
| **Animations (GSAP)** | [gsap](https://gsap.com/) & [@gsap/react](https://gsap.com/) |
| **Text Split** | [split-type](https://split-type.io/) |

---

## ✨ Features

- **Pixel-Particle Hero**: Portrait renders to a canvas as a grid of chunky pixels that scatter away from your pointer and settle back. Pixels appear directly on load — the clear photo is never flashed first — and the loop suspends off-screen, when the tab is hidden, or when reduced motion is preferred.
- **Dark / Light Mode**: Smooth theme toggling, dark by default, via `next-themes`.
- **Responsive Layout**: Mobile, tablet, and desktop, with horizontal overflow clipped so the page never slides sideways on narrow screens.
- **Projects Grid**: Portfolio cards opening an interactive detail modal with an image gallery.
- **Experience Tabs**: Company tabs that switch roles with an animated active indicator.
- **Direct Contact**: Contact buttons, social links, and location status.
- **Server-first Paint**: Above-the-fold hero animates with pure CSS, so the page renders from HTML without waiting on the JS bundle.

---

## 🛠️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

```bash
# Clone the repository
git clone https://github.com/mihsanalam/mihsan-portfolio.git

# Navigate to the project directory
cd mihsan-portfolio

# Install dependencies
npm install
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Production Build

```bash
# Create an optimized production build
npm run build

# Serve the production build locally
npm run start
```

### Linting

```bash
npm run lint
```

---

## 📁 Project Structure

```
src/
├── app/                # App Router entry, layout, metadata, global styles
├── components/
│   ├── layout/         # Navbar, Footer, ThemeProvider
│   ├── sections/       # Hero, About, Skills, Projects, Experience, Contact
│   └── ui/             # PixelParticleImage, ProjectCard/Modal, badges, etc.
├── data/               # Content: projects.ts, skills.ts, experience.ts
├── lib/                # Utilities and helpers
└── types/              # Shared TypeScript types
```

---

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

---

## 🤝 Contact

- **Website**: [https://www.mihsanalam.com](https://www.mihsanalam.com)
- **GitHub**: [@mihsanalam](https://github.com/mihsanalam)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

