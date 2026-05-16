# Zachary Djerdjouri — Developer Portfolio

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

---

## Deploying to GitHub Pages

```bash
npm install --save-dev gh-pages
```

Add to `package.json`:
```json
"homepage": "https://Zachdj27.github.io/portfolio",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

Then run:
```bash
npm run deploy
```

---

## Customising Content

| What to change | File to edit |
|---|---|
| Your bio text & skills list | `src/components/About.js` |
| Work experience cards | `src/components/HowIWork.js` |
| Case study titles & descriptions | `src/components/CaseStudies.js` |
| Nav links | `src/components/Navbar.js` |
| Hero tagline | `src/components/Hero.js` |
| Colours / fonts / spacing | `src/styles/global.css` |
| Particle speed & density | `src/components/ParticleBackground.js` |

### Adding a real photo
In `src/components/About.js`, replace the `<div>` avatar block with:
```jsx
<img
  src={require('../assets/photo.jpg')}
  alt="Zachary"
  style={{ width: 88, height: 88, borderRadius: '50%', objectFit: 'cover', marginBottom: '1.5rem' }}
/>
```
Place your photo at `src/assets/photo.jpg`.

### Linking case studies (when ready)
In `src/components/CaseStudies.js`, change each `<div className="dark-card ...">` to an `<a href="/case-study-1">` tag and remove the `Coming Soon` badge.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | React 18 |
| CSS Framework | Bootstrap 5.3 |
| Fonts | Syne (display) + DM Sans (body) via Google Fonts |
| Background | HTML5 Canvas — custom particle network |
| Styling | CSS custom properties (variables) + Bootstrap utilities |
| Build tool | Create React App (react-scripts) |
