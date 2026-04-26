# CLAUDE.md

Coding conventions and architectural decisions for the prof-music-owl project.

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
│   ├── ui/                     # shadcn/ui components (do not modify directly)
│   └── [feature]/              # Feature-specific components
├── content/                    # Generated JSON content files (auto-synced, do not edit manually)
│   ├── en/
│   └── zh/
├── lib/
│   ├── content.ts              # Content loading helpers
│   └── utils.ts
├── messages/
│   ├── en.json                 # English UI strings
│   └── zh.json                 # Mandarin UI strings
├── public/
│   └── media/                  # Images and audio (auto-synced from Google Drive)
├── .github/
│   └── workflows/
│       ├── sync-content.yml    # Daily Google Drive sync + validation
│       └── deploy-demo.yml     # GitHub Pages demo deployment
├── docs/
│   └── google-drive-template.md
├── .env.example
└── CLAUDE.md
```

---

## Coding Conventions

### General
- Use TypeScript strictly — no `any` types
- Use named exports, not default exports (except page components which Next.js requires as default)
- Keep components small and focused — one responsibility per file
- Co-locate types with the code that uses them

### Naming
- Files and folders: `kebab-case`
- React components: `PascalCase`
- Functions and variables: `camelCase`
- Content JSON keys: `camelCase`
- i18n message keys: `camelCase` nested (e.g. `nav.musicOwl`)

### Components
- Place shadcn/ui components in `components/ui/` — do not edit them directly
- Place custom components in `components/[feature]/`
- Always type props explicitly with a `Props` interface

### Styling
- Use Tailwind utility classes directly in JSX
- Avoid custom CSS files unless absolutely necessary
- Use `cn()` utility from `lib/utils.ts` for conditional class merging

---

## i18n Conventions

- All routes are under `app/[locale]/` — locale is either `en` or `zh`
- UI strings (navigation, buttons, labels) live in `messages/en.json` and `messages/zh.json`
- Content translations live in `content/en/` and `content/zh/` as separate JSON files
- Use `next-intl` `useTranslations()` hook for UI strings
- Never hardcode display text in components — always use translation keys

---

## Content System

### How content flows
1. Professor writes in Google Drive using structured templates
2. GitHub Action runs daily, downloads and validates docs
3. On validation failure: auto-creates GitHub Issue with error details
4. On validation success: generates JSON files into `content/en/` and `content/zh/`, copies media to `public/media/`
5. Commit triggers Vercel rebuild

### Content files (auto-generated — do not edit manually)
```
content/
├── en/
│   ├── introduction.json
│   ├── education.json
│   ├── experience.json
│   ├── publications.json
│   ├── honors.json
│   ├── courses.json
│   ├── thesis.json
│   ├── service.json
│   └── music-owl/
│       └── YYYYMMDD-post-slug.json
└── zh/
    └── (mirrors en/ structure)
```

### Loading content
- Use helpers in `lib/content.ts` to load JSON files
- Never import content JSON files directly in page components — always go through `lib/content.ts`

---

## Google Drive Document Templates

### Academic sections (e.g. `education_zh.docx`)
```
[SECTION: Education]
[LANG: ZH]

ENTRY
- Institution:
- Degree:
- Year Start:
- Year End:
- Notes: (optional)
```

### 音樂貓頭鷹 post (`YYYYMMDD_post-title_zh.docx`)
```
[POST]
[LANG: ZH]
[DATE: YYYY-MM-DD]
[TITLE: ]
[TAGS: ]

BODY:
(free-form text)

IMAGES: filename1.jpg, filename2.jpg
AUDIO: filename.mp3
VIDEO_URL: https://youtube.com/...
```

### Google Drive folder structure
```
[Website Root]/
├── 簡介 (Introduction)/
│   ├── introduction_zh.docx
│   ├── introduction_en.docx
│   └── images/
├── 學歷 (Education)/
│   ├── education_zh.docx
│   └── education_en.docx
├── 經歷 (Experience)/
├── 著作 (Publications)/
│   └── images/
├── 榮譽 (Honors)/
├── 開設課程 (Courses)/
│   └── images/
├── 論文指導 (Thesis Supervision)/
├── 專業服務 (Professional Service)/
└── 音樂貓頭鷹 (Music Owl)/
    ├── posts/
    ├── images/
    ├── audio/
    └── videos/        # local video files before uploading to YouTube
```

---

## GitHub Actions Workflows

### `sync-content.yml` (daily + manual dispatch)
1. Authenticate with Google Drive API
2. Download all docs and media from Drive
3. Validate each doc against its expected template format
4. On failure: create GitHub Issue with file name, error type, and fix instructions
5. On success: parse docs → generate JSON → copy media → commit to repo

### `deploy-demo.yml`
- Triggered on push to `main`
- Builds static export (`next export`)
- Deploys to GitHub Pages

---

## Environment Variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `GOOGLE_DRIVE_FOLDER_ID` | GitHub Secrets + `.env.local` | Root Drive folder ID |
| `GOOGLE_SERVICE_ACCOUNT_KEY` | GitHub Secrets + `.env.local` | Service account JSON key |
| `NEXT_PUBLIC_SITE_URL` | GitHub Variables + `.env.local` | Production URL |

Never commit `.env.local`. Use `.env.example` as the template.

---

## Branching Strategy

- `main` — production, always deployable
- `dev` — active development base branch
- Feature branches: `feature/[feature-name]`
- Fix branches: `fix/[issue-description]`
- PRs always target `dev`, then `dev` merges to `main` for release

---

## Do Not

- Do not commit `.env.local` or any file containing secrets
- Do not push personal data (professor's name, contact, photo) until demo-ready
- Do not edit files in `components/ui/` directly — re-run shadcn CLI to update
- Do not edit files in `content/` manually — they are auto-generated
- Do not hardcode display text — always use i18n translation keys
- Do not import content JSON directly in page components — use `lib/content.ts`
