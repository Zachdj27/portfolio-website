# Dev Portfolio

A personal developer portfolio built with **React.js** and **Bootstrap 5**, featuring an interactive particle network background, gradient name text, and a dark blue-black aesthetic.

---

## Project Structure

```
zachary-portfolio/
├── public/
│   └── index.html              # HTML entry point (Google Fonts loaded here)
├── src/
│   ├── components/
│   │   ├── ParticleBackground.js  # Canvas particle network (interactive background)
│   │   ├── Navbar.js              # Fixed top nav with active-section highlight
│   │   ├── Hero.js                # Full-viewport landing section
│   │   ├── About.js               # Bio, skills tags, and info card
│   │   ├── HowIWork.js            # Workflow, uOttawa UI course, experience cards
│   │   ├── CaseStudies.js         # 4 case study cards (Coming Soon)
│   │   ├── Contact.js             # Contact CTA section
│   │   └── Footer.js              # Footer with links
│   ├── styles/
│   │   └── global.css             # Design tokens (CSS variables) + global styles
│   ├── App.js                     # Root component — wires all sections together
│   └── index.js                   # React DOM entry point, Bootstrap import
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites
- **Node.js** v16+ installed ([nodejs.org](https://nodejs.org))
- **npm** (comes with Node)

### 1. Install dependencies

```bash
cd zachary-portfolio
npm install
```

### 2. Start the development server

```bash
npm start
```

The site opens automatically at [http://localhost:3000](http://localhost:3000).
Hot-reload is enabled. Any file change updates instantly in the browser.

### 3. Build for production

```bash
npm run build
```

This creates an optimised static bundle in the `build/` folder, ready to deploy to GitHub Pages, Vercel, Netlify, etc.


## Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | React 18 |
| CSS Framework | Bootstrap 5.3 |
| Fonts | Syne (display) + DM Sans (body) via Google Fonts |
| Background | HTML5 Canvas — custom particle network |
| Styling | CSS custom properties (variables) + Bootstrap utilities |
| Build tool | Create React App (react-scripts) |
