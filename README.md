# Ritesh — Portfolio Website

A single-page, dark chat-style developer portfolio for Ritesh (CSE undergrad,
Java & Spring Boot developer), built from his resume.

## Folder structure
```
ritesh-portfolio/
├── index.html              → the whole site (HTML + CSS + JS, one file)
├── assets/
│   ├── ritesh.jpg           → profile photo (extracted from resume)
│   └── Ritesh_Resume.pdf    → original resume, linked from the RESUME buttons
└── README.md                → this file
```

## How to use it
1. Keep `index.html` and the `assets/` folder together — the image and
   resume link are relative paths (`assets/ritesh.jpg`, `assets/Ritesh_Resume.pdf`).
2. Double-click `index.html` to open it locally in any browser, or host the
   whole folder as-is on:
   - **GitHub Pages** — push the folder to a repo, enable Pages on `main`.
   - **Netlify / Vercel** — drag-and-drop the folder in their dashboard.
   - Any static host — it's plain HTML/CSS/JS, no build step needed.

## What to personalize before publishing
- `index.html` → search for `https://www.linkedin.com` (2 spots) and
  `https://www.linkedin.com` in the topbar/contact — replace with Ritesh's
  real LinkedIn profile URL.
- Add a GitHub profile link if he has one (currently no GitHub icon link
  is wired since no username was in the resume).
- The "OPEN TO WORK" status pill and quick-action buttons in the sidebar
  are easy to toggle/edit near the top of the `<body>`.

## Features
- Dark, chat-narrated layout with a sidebar nav (matches the reference style).
- Expandable Experience & Education cards.
- Rotating "orbit" visual for the tech stack (pure CSS animation).
- Scroll-reveal animations on each section, staggered load-in on the hero/sidebar.
- Ambient floating particles in the background.
- A small canned-FAQ chat box at the bottom (client-side only, no API/server
  needed) that answers questions about projects, stack, education, contact, etc.
- Fully responsive down to mobile; respects `prefers-reduced-motion`.
