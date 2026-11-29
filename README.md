# Nitin S N - Developer Portfolio

Personal developer portfolio website showcasing full-stack applications, static code analysis tools, and local RAG projects.

- **Live URL**: [LIVE SITE URL]

## Tech Stack

- **Framework**: React 19, TanStack Start, TanStack Router
- **Build Tool**: Vite 8, Nitro
- **Styling**: Tailwind CSS, CSS Custom Properties
- **Languages**: TypeScript, JavaScript

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm

### Installation

```bash
npm install
```

### Local Development

Start the Vite development server:

```bash
npm run dev
```

The application runs locally at `http://localhost:8080/`.

### Production Build

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Project Structure

```text
nitinsn-portfolio/
├── public/                 # Static assets, favicon, resume, and og-image
├── src/
│   ├── assets/             # Project screenshots and images
│   ├── components/
│   │   ├── portfolio/      # Portfolio sections, visuals, chrome, and lightbox
│   │   └── ui/             # Reusable UI primitives
│   ├── lib/
│   │   ├── portfolio.ts    # Portfolio project data, highlights, links, and skills
│   │   ├── screenshots.ts  # Screenshot metadata and groupings
│   │   └── utils.ts        # Utility functions
│   ├── routes/             # TanStack Start file-based routes
│   │   ├── __root.tsx      # Root layout, HTML head, and global meta tags
│   │   ├── index.tsx       # Home page
│   │   └── projects.$slug.tsx # Dynamic case study page
│   ├── router.tsx          # Router configuration
│   └── styles.css          # Global styling, theme variables, and layout
```

## Editing Content

- **Portfolio Data & Skills**: Content, projects, skills, education, and social links are configured in `src/lib/portfolio.ts`.
- **Project Screenshots**: Screenshot mappings, captions, and screen groups are configured in `src/lib/screenshots.ts`.
- **Resume File**: The downloadable resume is stored at `public/NitinSN_Resume.pdf`.
