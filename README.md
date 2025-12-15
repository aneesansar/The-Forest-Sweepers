# The Forest Sweepers Website

A static, multi-page website for **The Forest Sweepers** (a fictional/environmental initiative) focused on showcasing the organization, projects, ways to support, and a media gallery.

This repository contains plain **HTML + CSS + JavaScript** (no build step, no framework). You can run it locally by opening `index.html` or by serving the folder with a simple local web server.

## Table of Contents

- [Preview](#preview)
- [Pages](#pages)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Run Locally](#run-locally)
  - [Option A: Open the HTML file](#option-a-open-the-html-file)
  - [Option B: VS Code Live Server (recommended)](#option-b-vs-code-live-server-recommended)
  - [Option C: Python HTTP server](#option-c-python-http-server)
- [Customization](#customization)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## Preview

- **Homepage:** `index.html`
- **Navigation:** The top navbar links to the main pages and collapses into a sidebar on small screens.

## Pages

The site is organized as multiple standalone HTML pages:

- `index.html` — Home
- `Current-Projects.html` — Current projects overview
- `FutureProjects.html` — Future projects
- `About.html` — About the organization
- `Team.html` — Team page
- `Partners.html` — Partners page
- `OpenPositions.html` — Careers / open roles
- `TakeAction.html` — How to take action / get involved
- `Donate.html` — Support / donate
- `Merchandise.html` — Merchandise
- `Gallery.html` — Gallery (includes images and video)
- `Faqs.html` — Frequently asked questions
- `Terms-conditions.html` — Terms and conditions
- `Contact-Us.html` — Contact details

## Tech Stack

- **HTML5** for structure
- **CSS3** via `Styleshort.css` for layout, typography, responsiveness, and components
- **Vanilla JavaScript** via `script.js` for:
  - Sidebar open/close (mobile navigation)
  - Modal image gallery behavior
- **External libraries (CDN):**
  - Google Fonts
  - Font Awesome (icons)

## Project Structure

At the repository root:

- `*.html` — individual pages
- `Styleshort.css` — shared stylesheet used across the site
- `script.js` — shared JavaScript helpers

Assets:

- `Images/` — images used throughout the site (logo, headers, gallery, etc.)

Notes:

- `Gallery.html` references a `Videos/` folder (for example `./Videos/Drone_1.mov`). If it doesn’t exist in your checkout, add it or update the path/type accordingly.

## Run Locally

### Option A: Open the HTML file

You can open the site by double-clicking `index.html`.

- This works for most static pages.
- Some browsers may restrict certain features when using the `file://` protocol. If anything behaves oddly, use a local server (Option B/C).

### Option B: VS Code Live Server (recommended)

1. Open this folder in VS Code
2. Install the **Live Server** extension
3. Right-click `index.html`
4. Click **Open with Live Server**

This gives you hot reload and avoids `file://` limitations.

### Option C: Python HTTP server

If you have Python installed:

```bash
python -m http.server 8000
```

Then open:

- `http://localhost:8000/index.html`

## Customization

Common edits you might want to make:

- **Branding / logo:** replace `Images/LogoForestSweepers.svg` and update `<img>` references if needed.
- **Hero/header image:** update `Images/header.jpg` (used on the homepage).
- **Colors & typography:** adjust theme classes in `Styleshort.css` (notably the green/black/light-grey utility classes).
- **Navigation links:** update the navbar section in each `*.html` file (the navigation is duplicated across pages).

## Deployment

Because this is a static site, you can deploy it almost anywhere:

- **GitHub Pages**
  - Push to GitHub
  - Go to **Settings → Pages**
  - Select the branch (commonly `main`) and set the folder to `/ (root)`
  - Set `index.html` as the entry point

- **Netlify / Vercel / Cloudflare Pages**
  - Build command: *(none)*
  - Output directory: `/` (the repository root)

## Contributing

If you’d like to improve the website:

- Create a feature branch
- Keep changes small and focused (one improvement per PR if possible)
- Ensure all links and asset paths work when served from the repository root

## License

No license file is included yet.

- If you want this to be open-source, add a `LICENSE` file (for example MIT) and update this section accordingly.
