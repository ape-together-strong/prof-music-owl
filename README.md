# prof-music-owl

Personal website of a music education professor — music educator, researcher, and owl enthusiast.

Live site: [www.example.com](https://www.example.com)

---

## Overview

A bilingual (English / 繁體中文) academic portfolio website featuring:

- 簡介 Introduction
- 學歷 Education
- 經歷 Experience
- 著作 Publications
- 榮譽 Honors
- 開設課程 Courses
- 論文指導 Thesis Supervision
- 專業服務 Professional Service
- 音樂貓頭鷹 Music Owl — life, collections, and media

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Package Manager | npm |
| Styling | Tailwind CSS + shadcn/ui |
| Content Source | Google Drive |
| Media | Repo + Vercel (`public/media/`) |
| i18n | next-intl |
| Hosting | Vercel (production) + GitHub Pages (demo) |
| Automation | GitHub Actions |
| Notifications | GitHub Issues (on parse failure) |
| Analytics | Vercel Analytics |
| Code Quality | ESLint + Prettier |

> Media migration path: repo → Cloudinary when volume requires it.

---

## Content Workflow

```
Professor writes in Google Drive (structured templates)
        ↓
GitHub Action runs daily
        ↓
Downloads and validates docs from Google Drive
        ↓  (if validation fails)
Auto-creates GitHub Issue with error details
        ↓  (if validation passes)
Generates JSON content files + copies media to public/media/
        ↓
Commits to repo → triggers Vercel rebuild
        ↓
Site updates at production domain (~2 min)
```

Media workflow:
- Images & audio → stored in Google Drive → synced to `public/media/` via GitHub Action
- Videos → uploaded to YouTube → YouTube URL stored in content file

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- A Vercel account
- Google Drive API credentials

### Local Development

```bash
# Clone the repo
git clone https://github.com/ape-together-strong/prof-music-owl.git
cd prof-music-owl

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Fill in your Google Drive API credentials in .env.local

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Environment Variables

See `.env.example` for all required variables. Never commit `.env.local`.

---

## Project Structure

```
prof-music-owl/
├── app/
│   └── [locale]/               # All pages wrapped in locale segment
│       ├── page.tsx             # Home / 簡介
│       ├── education/
│       ├── experience/
│       ├── publications/
│       ├── honors/
│       ├── courses/
│       ├── thesis/
│       ├── service/
│       └── music-owl/
├── components/
│   ├── ui/                     # shadcn/ui components
│   └── [feature]/              # Feature-specific components
├── content/                    # Generated JSON content files (auto-synced)
│   ├── en/
│   └── zh/
├── lib/                        # Utilities and content helpers
├── messages/                   # i18n UI strings
│   ├── en.json
│   └── zh.json
├── public/
│   └── media/                  # Images and audio (auto-synced from Google Drive)
├── .github/
│   └── workflows/              # GitHub Actions (sync, validate, deploy)
├── docs/
│   └── google-drive-template.md
├── .env.example
└── CLAUDE.md
```

---

## Google Drive Folder Structure

```
[Website Root]/
├── 簡介 (Introduction)/
├── 學歷 (Education)/
├── 經歷 (Experience)/
├── 著作 (Publications)/
├── 榮譽 (Honors)/
├── 開設課程 (Courses)/
├── 論文指導 (Thesis Supervision)/
├── 專業服務 (Professional Service)/
└── 音樂貓頭鷹 (Music Owl)/
    ├── posts/
    ├── images/
    ├── audio/
    └── videos/
```

See `docs/google-drive-template.md` for document formatting guidelines.

---

## Contributing

This is a private project. Access is limited to the professor and webmaster.
