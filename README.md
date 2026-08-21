[README.md](https://github.com/user-attachments/files/31297498/README.md)
# Ritesh Yadav — Portfolio Website

A single-page, dark chat-style developer portfolio for Ritesh Yadav (CSE
undergrad, Java & Spring Boot developer) — built from his resume and
20 credentials (10 standalone certifications + a completed 9-course IBM
SkillsBuild learning path with its capstone badge).

## Folder structure
```
ritesh-portfolio/
├── index.html                        → the whole site (HTML + CSS + JS, one file)
├── assets/
│   ├── ritesh.jpg                    → profile photo (from resume)
│   ├── Ritesh_Resume.pdf             → resume, linked from every RESUME button
│   └── certificates/                 → all 20 credential files, linked from
│       ├── Introduction_to_Generative_AI.pdf          the Certifications section
│       ├── Introduction_to_AI.pdf
│       ├── Crash_Course_on_Python.pdf
│       ├── Python_Essentials_1.pdf
│       ├── Google_Cloud_Cybersecurity.png
│       ├── Claude_AI_90min_GUVI_HCL.png
│       ├── YUVA_AI_For_All_TCS.pdf
│       ├── AI_and_Cybersecurity_Awareness_TCS.pdf
│       ├── Generative_AI_Essentials_TCS.pdf
│       ├── Intro_to_Generative_AI_Studio_Simplilearn.pdf
│       ├── Getting_Started_with_AI_IBM.pdf             ┐
│       ├── Intro_to_LLMs_IBM.pdf                       │
│       ├── Mastering_the_Art_of_Prompting_IBM.pdf       │  IBM SkillsBuild
│       ├── Info_Seeking_Behaviors_IBM.pdf                ├─ "Generative AI in
│       ├── Problem_Solving_Intro_IBM.pdf                │   Action" learning
│       ├── Learning_Journey_Overview_GenAI_IBM.pdf      │   path (9 courses)
│       ├── Crafting_Precision_Prompts_IBM.pdf           │
│       ├── Introduction_to_Generative_AI_IBM.pdf        │
│       ├── Coding_Simplified_with_GenAI_IBM.pdf        ┘
│       └── Generative_AI_in_Action_Badge_IBM.pdf      → capstone badge
└── README.md                         → this file
```

## Deploy it (pick one — all free)

**GitHub Pages**
1. Create a new repo, e.g. `ritesh-portfolio`.
2. Upload the contents of this folder (not the folder itself) to the repo root.
3. Repo → Settings → Pages → Source: `main` branch, `/root` → Save.
4. Site goes live at `https://<your-username>.github.io/ritesh-portfolio/`.

**Netlify**
1. Go to app.netlify.com/drop.
2. Drag the whole `ritesh-portfolio` folder onto the page.
3. It deploys instantly with a live URL (free custom subdomain, e.g. `ritesh-yadav.netlify.app`).

**Vercel**
1. `npm i -g vercel` (needs Node.js), then run `vercel` inside this folder and follow the prompts.
   Or use vercel.com's dashboard → "Add New Project" → drag-and-drop the folder.

No build step, no dependencies — it's plain HTML/CSS/JS.

## Before you publish — personalize these
- **LinkedIn** — search `index.html` for `https://www.linkedin.com` (topbar
  icon + Contact button) and replace with Ritesh's real profile URL.
- **GitHub** — no username was available, so there's no GitHub icon link yet;
  add one in the topbar (`<a class="icon-btn" ...>`) once you have it.
- Sidebar "OPEN TO WORK" status pill and quick-action buttons near the top
  of `<body>` are easy to edit or remove.

## Certifications section layout
- The 10 standalone certifications each show as their own card in a grid.
- The IBM SkillsBuild "Generative AI in Action" learning path (9 courses)
  is grouped into one expandable card — click it to see and open every
  individual course certificate, plus the capstone badge — so the section
  stays scannable instead of showing 9 near-identical mini cards.

## Features
- Dark, chat-narrated layout with sidebar nav — matches the reference style.
- Expandable Experience, Education and Certification-path cards.
- Rotating CSS "orbit" visual for the core tech stack (no images/JS libs needed).
- Scroll-reveal animation on every section, staggered load-in on the hero/sidebar.
- Ambient floating particles in the background (Java-orange / Spring-green).
- A small canned-FAQ chat box at the bottom (entirely client-side, no
  server/API needed) that answers questions about projects, stack,
  education, certifications and contact info.
- Fully responsive down to mobile; respects `prefers-reduced-motion`.
