# Game Development Workshop - Architecture Document

**Version:** 2.0
**Status:** Active
**Last Updated:** 2025-10-31
**Architect:** Winston
**Project Team:** Anthony (Lead), Gabe, Aaron, Zayda
**Course:** Business 2200, SLCC

---

## Executive Summary

This architecture document defines the comprehensive technical and organizational structure for the Game Development Workshop project. Based on updated project requirements, the deliverable has evolved from a single PDF workshop guide to a **multi-format educational platform** consisting of:

1. **Video Content:** Instructional videos for each chapter (hosted on custom website + YouTube)
2. **Custom Website:** Central hub hosting video content, written documentation, and downloadable resources
3. **GitHub Repository:** Written documentation, templates, code samples, and version-controlled content
4. **Multi-format accessibility:** Students can learn via video OR written documentation

This architecture enables a 4-person team (Anthony, Gabe, Aaron, Zayda) to work efficiently across video production, web development, and documentation writing in parallel without conflicts, within a 6-week development cycle.

---

## Table of Contents

1. [Content Architecture](#1-content-architecture)
2. [Repository Structure](#2-repository-structure)
3. [Website Architecture](#3-website-architecture)
4. [Video Production Standards](#4-video-production-standards)
5. [Collaboration Workflow](#5-collaboration-workflow)
6. [Quality Standards](#6-quality-standards)
7. [Technical Stack Recommendations](#7-technical-stack-recommendations)
8. [Asset Management](#8-asset-management)
9. [Testing & Validation Strategy](#9-testing--validation-strategy)
10. [Timeline & Milestones](#10-timeline--milestones)

---

## 1. Content Architecture

### 1.1 Content Hierarchy

The workshop content follows a modular, multi-format structure:

```
Workshop (5 Chapters)
├── Chapter 1: Story & Concept Development
│   ├── Video Content (main instructional)
│   ├── Written Documentation (parallel format)
│   ├── Exercises (downloadable templates)
│   └── Supplementary Resources
├── Chapter 2: Game Mechanics & Design
│   ├── Video Content
│   ├── Written Documentation
│   ├── Exercises
│   └── Supplementary Resources
├── Chapter 3: Development Tools & Getting Started
│   ├── Video Content
│   ├── Written Documentation
│   ├── Setup Guides (step-by-step)
│   └── Troubleshooting Resources
├── Chapter 4: Building Your First Prototype
│   ├── Video Content (hands-on coding)
│   ├── Written Documentation
│   ├── Code Samples (GitHub repository)
│   └── Asset Resources
└── Chapter 5: Playtesting & Iteration
    ├── Video Content
    ├── Written Documentation
    ├── Testing Templates
    └── Next Steps Resources
```

### 1.2 Content Relationship Matrix

Each chapter exists in three parallel formats with clear relationships:

| Format | Purpose | Creation Tool | Location | Dependency |
|--------|---------|---------------|----------|------------|
| **Video Script** | Source document for video production | Google Docs | Drive `/scripts/` | Created first |
| **Video Recording** | Primary instructional content | OBS Studio/ScreenFlow | Drive `/videos/raw/` | After script approval |
| **Edited Video** | Published video content | DaVinci Resolve | YouTube + Website embed | After recording |
| **Written Docs** | Parallel text-based learning | Markdown | GitHub `/docs/chapters/` | Adapted from script |
| **Exercises** | Hands-on practice materials | Word/Google Docs | GitHub `/templates/` | Referenced in both formats |
| **Code Samples** | Example implementations | VS Code | GitHub `/code-samples/` | Created during Ch. 4 |

### 1.3 Content Consistency Standards

To maintain consistency across formats, all content must follow:

#### Terminology Standards
- Maintain a **glossary document** (`/docs/resources/glossary.md`) defining all technical terms
- Use identical terminology in video narration, written docs, and exercises
- Define engine-specific terms (e.g., "GameObject" vs "Node") in context

#### Visual Style Standards
- **Color Palette:**
  - Primary: `#2C5AA0` (Blue - headings, CTAs)
  - Secondary: `#E67E22` (Orange - tips, highlights)
  - Warning: `#F39C12` (Yellow - cautions)
  - Success: `#27AE60` (Green - completions)
  - Neutral: `#34495E` (Dark Gray - body text)

- **Typography:**
  - Headings: **Montserrat** (bold, sans-serif)
  - Body: **Open Sans** (regular, sans-serif)
  - Code: **Fira Code** (monospace with ligatures)

- **Iconography:**
  - Video content: 🎥
  - Written docs: 📄
  - Exercises: ✏️
  - Tips: 💡
  - Warnings: ⚠️
  - Resources: 📚
  - Code samples: 💻

#### Branding Elements
- **Logo:** SLCC logo on website header (if permitted)
- **Workshop Identity:** "Game Dev Workshop" with subtitle "From Concept to Prototype in 8 Hours"
- **Consistent Headers:** Chapter number + title format across all materials

### 1.4 Content Structure for Each Chapter

Every chapter follows this standardized structure:

#### Video Format (10-20 minutes per chapter)
1. **Opening (30s):**
   - Chapter title card with number
   - Brief overview of learning goals
   - Time estimate

2. **Main Content (8-18 minutes):**
   - Conceptual explanation (2-5 min)
   - Demonstration/walkthrough (4-10 min)
   - Key takeaways summary (1-2 min)

3. **Closing (30s):**
   - Preview of exercise
   - Link to written documentation
   - Next chapter preview

#### Written Documentation Format
1. **Chapter Header:**
   - Chapter number and title
   - Learning goals (1-2 sentences)
   - Estimated time
   - Prerequisites

2. **Content Sections:**
   - Introduction/context
   - Conceptual explanation with diagrams
   - Step-by-step instructions
   - Code snippets (where applicable)
   - Visual aids (screenshots, flowcharts)

3. **Exercises Section:**
   - Clear instructions
   - Success criteria
   - Downloadable templates (linked)
   - Estimated completion time

4. **Resources Section:**
   - Further reading links
   - Video tutorial links
   - Community resources
   - Troubleshooting tips

5. **Navigation:**
   - "Previous Chapter" link
   - "Next Chapter" link
   - "Back to Home" link

#### Exercise Format
All exercises follow this template:

```markdown
## Exercise [X.Y]: [Exercise Name]

**Objective:** [Clear statement of what student will create/learn]

**Time Estimate:** [X minutes]

**Prerequisites:**
- Completed Chapter X sections 1-Y
- [Any required software/setup]

**Instructions:**
1. [Step-by-step numbered list]
2. [Each step is actionable and specific]
3. [Include screenshots where helpful]

**Success Criteria:**
- [ ] [Specific, testable outcome 1]
- [ ] [Specific, testable outcome 2]
- [ ] [Specific, testable outcome 3]

**Common Issues & Solutions:**
- **Issue:** [Problem students might encounter]
  - **Solution:** [How to fix it]

**Next Steps:**
[What to do after completing exercise]
```

### 1.5 Asset Management Strategy

All project assets are organized by type and lifecycle stage:

#### Asset Categories
1. **Video Assets:**
   - Raw recordings (`.mp4`, `.mov`)
   - B-roll footage
   - Screen captures
   - Project files (DaVinci Resolve `.drp`)

2. **Image Assets:**
   - Screenshots (`.png` - lossless)
   - Diagrams (`.svg` or `.png`)
   - Thumbnail templates (`.psd` or `.fig`)
   - Icons (`.svg` preferred)

3. **Document Assets:**
   - Video scripts (`.docx` or Google Docs)
   - Markdown files (`.md`)
   - Templates (`.docx`, Google Docs)
   - PDF exports (`.pdf`)

4. **Code Assets:**
   - Code samples (`.gd`, `.cs`, `.gml`)
   - Project files (Godot/Unity/GameMaker)
   - Configuration files (`.json`, `.cfg`)

#### Storage Locations

| Asset Type | Development Stage | Storage Location | Access |
|------------|-------------------|------------------|--------|
| Video Scripts | Drafting | Google Drive `/scripts/drafts/` | Team editing |
| Video Scripts | Approved | Google Drive `/scripts/final/` | Read-only |
| Raw Recordings | Production | Google Drive `/videos/raw/` | Video team |
| Edited Videos | Post-production | Google Drive `/videos/edited/` | Team review |
| Published Videos | Live | YouTube + Website embed | Public |
| Written Docs | Development | GitHub branch | Version controlled |
| Written Docs | Published | GitHub `main` branch + Website | Public |
| Templates | Development | Google Drive `/templates/drafts/` | Team editing |
| Templates | Published | GitHub `/templates/` | Public download |
| Code Samples | Development | GitHub branch `/code-samples/` | Version controlled |
| Images | All | GitHub `/assets/images/` | Version controlled |
| Diagrams (source) | All | Google Drive `/diagrams/` | Editable (Figma/Draw.io) |
| Diagrams (export) | Published | GitHub `/assets/diagrams/` | Static images |

### 1.6 Content Version Control

**Google Drive Versioning:**
- Use native Google Drive version history for scripts and templates
- Major milestones tagged with version numbers in filename: `chapter-1-script-v1.0.docx`
- Archive old versions in `/archive/` subfolder after major revisions

**GitHub Versioning:**
- All Markdown docs, code, and static assets in Git
- Branch strategy: `main` (production), `develop` (integration), `feature/*` (work-in-progress)
- Semantic versioning for releases: `v1.0.0` (launch), `v1.1.0` (content updates)
- Tag major milestones: `v1.0-beta` (testing phase), `v1.0-release` (public launch)

---

## 2. Repository Structure

### 2.1 GitHub Repository Organization

The repository follows a clear, modular structure separating content types:

```
/gameDevWorkshop/
├── .github/
│   ├── workflows/                    # CI/CD for website deployment
│   ├── ISSUE_TEMPLATE/              # Bug reports, feature requests
│   └── PULL_REQUEST_TEMPLATE.md     # PR guidelines
│
├── docs/
│   ├── planning/                    # Project planning documents
│   │   ├── project-brief.md
│   │   ├── architecture.md (this document)
│   │   └── prd-update-recommendations.md
│   │
│   ├── chapters/                    # Written chapter content
│   │   ├── README.md                # Chapter index with links
│   │   ├── chapter-01-story-concept.md
│   │   ├── chapter-02-mechanics-design.md
│   │   ├── chapter-03-tools-setup.md
│   │   ├── chapter-04-prototype.md
│   │   └── chapter-05-playtesting.md
│   │
│   ├── exercises/                   # Exercise instructions (separate for reusability)
│   │   ├── exercise-1.1-brainstorming.md
│   │   ├── exercise-1.2-concept-doc.md
│   │   ├── exercise-2.1-mechanics-design.md
│   │   └── ...
│   │
│   ├── resources/                   # Supplementary documentation
│   │   ├── glossary.md              # Technical term definitions
│   │   ├── tool-comparison-chart.md
│   │   ├── asset-sources.md
│   │   ├── community-links.md
│   │   ├── troubleshooting-faq.md
│   │   └── continued-learning.md
│   │
│   └── guides/                      # Setup and reference guides
│       ├── godot-setup-guide.md
│       ├── unity-setup-guide.md
│       ├── gamemaker-setup-guide.md
│       └── git-basics-guide.md
│
├── templates/                       # Downloadable student templates
│   ├── README.md                    # Template descriptions
│   ├── game-concept-template.docx
│   ├── game-concept-template.odt    # LibreOffice format
│   ├── gdd-template.docx
│   ├── gdd-template.odt
│   ├── playtesting-questionnaire.docx
│   ├── playtesting-questionnaire.odt
│   ├── feedback-worksheet.docx
│   └── feedback-worksheet.odt
│
├── code-samples/                    # Example implementations
│   ├── README.md                    # Code sample index
│   ├── godot/
│   │   ├── player-movement/
│   │   │   ├── player.gd
│   │   │   └── README.md
│   │   ├── basic-collision/
│   │   └── simple-ui/
│   ├── unity/
│   │   ├── player-movement/
│   │   │   ├── PlayerController.cs
│   │   │   └── README.md
│   │   ├── basic-collision/
│   │   └── simple-ui/
│   └── gamemaker/
│       ├── player-movement/
│       ├── basic-collision/
│       └── simple-ui/
│
├── website/                         # Website source code
│   ├── public/                      # Static assets served directly
│   │   ├── images/
│   │   ├── videos/ (thumbnails only, not actual videos)
│   │   └── downloads/               # Symlink or copy of /templates/
│   │
│   ├── src/
│   │   ├── pages/                   # Page components
│   │   │   ├── index.astro          # Homepage
│   │   │   ├── chapters/
│   │   │   │   ├── index.astro      # Chapter list
│   │   │   │   ├── [slug].astro     # Dynamic chapter pages
│   │   │   ├── resources.astro
│   │   │   └── about.astro
│   │   │
│   │   ├── components/              # Reusable UI components
│   │   │   ├── Header.astro
│   │   │   ├── Footer.astro
│   │   │   ├── VideoPlayer.astro    # YouTube embed component
│   │   │   ├── ChapterNav.astro
│   │   │   └── DownloadButton.astro
│   │   │
│   │   ├── layouts/
│   │   │   ├── BaseLayout.astro     # Common page structure
│   │   │   └── ChapterLayout.astro  # Chapter page structure
│   │   │
│   │   └── styles/
│   │       ├── global.css           # Global styles
│   │       └── variables.css        # CSS custom properties
│   │
│   ├── astro.config.mjs             # Astro configuration
│   ├── package.json
│   └── README.md
│
├── assets/                          # Media assets for documentation/website
│   ├── images/
│   │   ├── screenshots/
│   │   │   ├── godot/
│   │   │   ├── unity/
│   │   │   └── gamemaker/
│   │   ├── diagrams/
│   │   └── icons/
│   │
│   ├── diagrams/ (exported from Figma/Draw.io)
│   │   ├── gameplay-loop-diagram.svg
│   │   ├── project-structure.svg
│   │   └── ...
│   │
│   └── brand/
│       ├── logo.svg
│       ├── logo.png
│       └── thumbnail-template.psd
│
├── testing/                         # Testing materials and data
│   ├── test-plans/
│   │   ├── user-testing-protocol.md
│   │   ├── video-quality-checklist.md
│   │   └── website-testing-checklist.md
│   │
│   ├── surveys/
│   │   ├── pre-workshop-survey.md
│   │   └── post-workshop-survey.md
│   │
│   └── results/
│       ├── tester-1-feedback.md
│       ├── tester-2-feedback.md
│       └── testing-summary.md
│
├── .gitignore                       # Git ignore rules
├── README.md                        # Repository overview and navigation
├── LICENSE                          # Open source license (MIT or CC BY)
└── CONTRIBUTING.md                  # Contribution guidelines
```

### 2.2 File Naming Conventions

Consistent naming ensures clarity and prevents conflicts:

#### Chapter Files
- **Format:** `chapter-[XX]-[short-slug].md`
- **Examples:**
  - `chapter-01-story-concept.md`
  - `chapter-02-mechanics-design.md`
  - `chapter-03-tools-setup.md`

#### Exercise Files
- **Format:** `exercise-[X.Y]-[short-slug].md`
- **Examples:**
  - `exercise-1.1-brainstorming.md`
  - `exercise-1.2-concept-doc.md`
  - `exercise-4.3-implement-mechanic.md`

#### Video Files
- **Raw Recordings:** `chapter-[XX]-[slug]-raw-YYYYMMDD.mp4`
  - Example: `chapter-01-story-concept-raw-20251105.mp4`
- **Edited Videos:** `chapter-[XX]-[slug]-final-v[N].mp4`
  - Example: `chapter-01-story-concept-final-v1.mp4`
- **YouTube Naming:** `Game Dev Workshop - Ch. [X]: [Full Title]`
  - Example: `Game Dev Workshop - Ch. 1: Story & Concept Development`

#### Image Files
- **Screenshots:** `[context]-[description]-[YYMMDD].png`
  - Example: `godot-interface-project-setup-251105.png`
- **Diagrams:** `[topic]-diagram.svg` (or `.png` if raster)
  - Example: `gameplay-loop-diagram.svg`
- **Thumbnails:** `chapter-[XX]-thumbnail.png` (1280x720, YouTube standard)

#### Code Sample Files
- Follow engine/language conventions:
  - **Godot:** `player_controller.gd` (snake_case)
  - **Unity:** `PlayerController.cs` (PascalCase)
  - **GameMaker:** `obj_player_step.gml` (obj_ prefix + snake_case)

### 2.3 Version Control Strategy

#### Branching Model

```
main (production)
  ├── develop (integration branch)
  │   ├── feature/chapter-1-content
  │   ├── feature/chapter-2-content
  │   ├── feature/website-navigation
  │   ├── feature/code-samples-godot
  │   └── bugfix/chapter-3-typos
  └── release/v1.0 (pre-release testing)
```

**Branch Types:**
- `main`: Production-ready content (what students see)
- `develop`: Integration branch for completed features
- `feature/*`: New content, chapters, or features
- `bugfix/*`: Fixes for errors in published content
- `release/*`: Release candidates for testing before merging to main

#### Commit Message Standards

Follow [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types:**
- `docs`: Documentation changes (chapters, guides, README)
- `feat`: New features (website components, templates)
- `fix`: Bug fixes (typos, broken links, code errors)
- `style`: Formatting, CSS changes (no content change)
- `refactor`: Reorganizing content without changing meaning
- `test`: Adding or updating tests
- `chore`: Maintenance (dependencies, config)

**Examples:**
```bash
docs(chapter-1): add brainstorming techniques section

feat(website): implement chapter navigation component

fix(template): correct GDD template formatting issue

style(docs): apply consistent heading hierarchy across chapters
```

#### Pull Request Workflow

1. **Create Feature Branch:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/chapter-1-content
   ```

2. **Make Changes, Commit Regularly:**
   ```bash
   git add docs/chapters/chapter-01-story-concept.md
   git commit -m "docs(chapter-1): draft introduction section"
   ```

3. **Push and Create PR:**
   ```bash
   git push origin feature/chapter-1-content
   # Create PR on GitHub: feature/chapter-1-content → develop
   ```

4. **Peer Review:**
   - At least one team member reviews PR
   - Check content accuracy, formatting, links
   - Approve or request changes

5. **Merge to Develop:**
   - After approval, merge PR (delete branch)
   - Changes now in `develop` for integration testing

6. **Release to Main:**
   - When ready for students, create `release/v1.0` from `develop`
   - Final QA testing on release branch
   - Merge to `main` and tag: `git tag v1.0.0`

#### GitHub Releases

Use GitHub Releases for versioned milestones:
- **v0.1-alpha:** Initial draft content for internal review
- **v0.5-beta:** Complete draft for user testing
- **v1.0:** Public launch (students can access)
- **v1.1:** Content updates based on feedback

Each release includes:
- Tag: `v1.0.0`
- Title: "Game Dev Workshop v1.0 - Public Launch"
- Description: Changelog of new content, fixes
- Assets: ZIP of templates, code samples (for offline use)

---

## 3. Website Architecture

### 3.1 Site Structure

The website serves as the central hub for all workshop content:

```
Homepage (/)
├── Navigation Header
│   ├── Home
│   ├── Chapters (dropdown)
│   │   ├── Ch. 1: Story & Concept
│   │   ├── Ch. 2: Game Mechanics
│   │   ├── Ch. 3: Development Tools
│   │   ├── Ch. 4: Building Prototype
│   │   └── Ch. 5: Playtesting
│   ├── Resources
│   ├── Downloads
│   └── About
│
├── Hero Section
│   ├── Workshop Title & Tagline
│   ├── Brief Description
│   └── "Start Learning" CTA → Chapter 1
│
├── Workshop Overview
│   ├── What You'll Learn (5 key outcomes)
│   ├── Time Commitment (8 hours total)
│   └── Prerequisites (none!)
│
├── Chapter Cards (5 cards)
│   ├── Chapter Number & Title
│   ├── Brief Description
│   ├── Video Thumbnail (linked)
│   ├── Estimated Time
│   └── "Start Chapter" Button
│
├── Learning Formats Section
│   ├── Video Learning (icon + description)
│   ├── Written Documentation (icon + description)
│   └── Choose Your Path messaging
│
├── Tools & Technologies
│   ├── Godot, Unity, GameMaker logos
│   ├── "All Free & Open Source" badge
│   └── Link to tool comparison guide
│
├── Testimonials (if available post-launch)
│
└── Footer
    ├── Quick Links (Chapters, Resources, GitHub)
    ├── SLCC Information
    ├── License (CC BY)
    └── Contact/Feedback
```

### 3.2 Chapter Page Structure

Each chapter page follows this consistent layout:

```
/chapters/chapter-01-story-concept

├── Chapter Header
│   ├── Chapter Number Badge
│   ├── Chapter Title (H1)
│   ├── Learning Goals (brief list)
│   ├── Estimated Time
│   └── Prerequisites
│
├── Video Section (primary content)
│   ├── YouTube Embed (responsive)
│   ├── Video Title & Description
│   ├── Playback Controls (YouTube standard)
│   └── Captions Available indicator
│
├── Written Documentation Section
│   ├── "Prefer Reading?" Toggle/Tab
│   ├── Full Markdown-rendered content
│   ├── Table of contents (sidebar or collapsible)
│   └── Code snippets (syntax highlighted)
│
├── Exercises Section
│   ├── Exercise List (accordion or cards)
│   ├── Each Exercise:
│   │   ├── Title & Objective
│   │   ├── Instructions
│   │   ├── Download Template Button
│   │   └── Success Criteria Checklist
│
├── Resources Section
│   ├── Further Reading Links
│   ├── Downloadable Assets
│   ├── Community Resources
│   └── Troubleshooting Tips (collapsible)
│
└── Chapter Navigation
    ├── ← Previous Chapter
    ├── Chapter Progress (1 of 5)
    └── Next Chapter →
```

### 3.3 Video Player Integration

**Recommended Approach: YouTube Embed**

**Rationale:**
- Free unlimited hosting and bandwidth
- Reliable global CDN
- Built-in player controls, captions, quality adjustment
- Mobile-friendly responsive player
- Analytics (views, watch time, engagement)
- Community features (comments, playlists)
- No server/storage costs

**Implementation:**

```html
<!-- Responsive YouTube Embed (Astro Component) -->
<div class="video-container">
  <iframe
    width="100%"
    height="auto"
    src="https://www.youtube.com/embed/{VIDEO_ID}?rel=0"
    title="Chapter 1: Story & Concept Development"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen
  ></iframe>
</div>

<style>
  .video-container {
    position: relative;
    padding-bottom: 56.25%; /* 16:9 aspect ratio */
    height: 0;
    overflow: hidden;
    max-width: 100%;
  }

  .video-container iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
</style>
```

**Fallback Option: Self-Hosted (if YouTube unavailable)**

If YouTube is blocked or unsuitable:
- Use HTML5 `<video>` element
- Host videos on free tier hosting (Cloudflare R2, Bunny CDN free tier)
- Requires bandwidth consideration (1GB video × 100 views = 100GB bandwidth)

### 3.4 Navigation Design

**Primary Navigation (Header):**
- Fixed/sticky header for persistent access
- Dropdown menu for chapters (quick access to any chapter)
- Highlight current chapter in navigation
- Mobile: Hamburger menu for smaller screens

**Chapter-to-Chapter Navigation:**
- Previous/Next buttons at top and bottom of each chapter
- Progress indicator: "Chapter X of 5" or progress bar
- "Back to All Chapters" link

**In-Page Navigation:**
- Sticky sidebar Table of Contents (desktop)
- "Jump to Section" links
- "Back to Top" button for long pages

### 3.5 Downloadable Resources Section

**Resources Page (`/resources`):**

Organized sections:
1. **Templates:**
   - Game Concept Document Template (.docx, .odt)
   - GDD Template (.docx, .odt)
   - Playtesting Questionnaire (.docx, .odt)
   - Feedback Worksheet (.docx, .odt)
   - Each with download button + file size indicator

2. **Code Samples:**
   - Organized by engine (Godot, Unity, GameMaker)
   - Each sample with description and "View on GitHub" link
   - Download as ZIP option

3. **Setup Guides:**
   - Engine comparison chart (PDF)
   - Installation guides (Godot, Unity, GameMaker) - PDFs or web pages
   - Troubleshooting FAQ (web page)

4. **External Resources:**
   - Curated links to asset libraries (OpenGameArt, Freesound, itch.io)
   - Community links (Discord servers, Reddit, game jams)
   - Continued learning pathways

**Download Implementation:**
- Templates stored in `/website/public/downloads/` (served statically)
- Direct download links (no authentication required)
- Track downloads using simple analytics (Google Analytics events)

### 3.6 Technology Recommendations for Website

**Recommended: Astro Static Site Generator**

**Rationale:**
- **Fast & Lightweight:** Static HTML output, minimal JavaScript
- **Markdown Support:** Write content in Markdown, render to HTML
- **Component-Based:** Reusable UI components (Header, Footer, VideoPlayer)
- **SEO-Friendly:** Server-rendered HTML, excellent for search engines
- **Easy Deployment:** Works perfectly with free hosting (GitHub Pages, Netlify, Vercel)
- **Learning Curve:** Simple for beginners, no complex framework knowledge needed
- **Free & Open Source:** No costs, active community

**Tech Stack:**
- **Framework:** Astro 4.x
- **Styling:** Vanilla CSS with CSS custom properties (no preprocessor needed)
- **Content:** Markdown files (stored in `/docs/chapters/` in repo)
- **Icons:** Heroicons or Lucide (open source icon sets)
- **Fonts:** Google Fonts (Montserrat, Open Sans, Fira Code)
- **Analytics:** Google Analytics 4 (optional, privacy-respecting configuration)

**Alternative Options (if Astro doesn't fit):**

| Framework | Pros | Cons | Best For |
|-----------|------|------|----------|
| **Jekyll** | GitHub Pages native, Ruby-based | Slower build, older tech | Minimal static sites |
| **Hugo** | Fastest build times, Go-based | Less flexible templating | Large content sites |
| **11ty** | Flexible, JavaScript-based | More setup required | Custom workflows |
| **Gatsby** | React-based, GraphQL data layer | Heavier, longer build | Complex React sites |
| **Docusaurus** | Docs-focused, React | Opinionated structure | Documentation sites |

**Recommendation:** **Astro** for balance of simplicity, performance, and features.

### 3.7 Hosting Recommendations

**Recommended: Netlify (Free Tier)**

**Features:**
- **Free Tier:** Generous limits (100GB bandwidth/month, 300 build minutes)
- **Automatic Deployments:** Connect GitHub repo, auto-deploy on push to `main`
- **CDN:** Global content delivery network (fast worldwide)
- **HTTPS:** Free SSL certificate (custom domain or Netlify subdomain)
- **Form Handling:** Built-in form submissions (contact/feedback forms)
- **Build Previews:** Deploy previews for PRs (test before merging)
- **Custom Domain Support:** Free (bring your own domain or use `*.netlify.app`)

**Setup Process:**
1. Connect GitHub repository to Netlify
2. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `website/dist`
3. Deploy on push to `main` branch
4. Optional: Add custom domain

**Alternative Free Hosting Options:**

| Platform | Pros | Cons | Best For |
|----------|------|------|----------|
| **Vercel** | Excellent performance, Next.js optimized | 100GB bandwidth limit | Frameworks like Astro, Next.js |
| **GitHub Pages** | Native GitHub integration, simple | Jekyll preferred, no server-side | Jekyll/static HTML sites |
| **Cloudflare Pages** | Unlimited bandwidth, fast CDN | Newer platform, fewer features | High-traffic sites |
| **Render** | Full-stack hosting, databases | Static site on free tier limited | Full-stack apps |

**Recommendation:** **Netlify** for best balance of features, ease of use, and generous free tier.

### 3.8 Domain Name Strategy

**Options:**

1. **Free Subdomain (Recommended for MVP):**
   - **Netlify:** `gamedevworkshop.netlify.app`
   - **Vercel:** `gamedevworkshop.vercel.app`
   - **Pros:** Free, immediate, no configuration
   - **Cons:** Less professional, platform-dependent

2. **SLCC Subdomain (If Available):**
   - Example: `gamedev.slcc.edu` or `workshop.slcc.edu`
   - **Pros:** Official SLCC branding, credibility
   - **Cons:** Requires SLCC IT approval, slower setup
   - **Action:** Contact SLCC IT to inquire about subdomain availability

3. **Custom Domain (Future Enhancement):**
   - Example: `slccgamedev.com` or `gamedevworkshop.org`
   - **Cost:** ~$10-15/year (.com/.org domains)
   - **Pros:** Professional, memorable, full control
   - **Cons:** Annual cost, DNS configuration required

**Recommendation for 6-Week Timeline:** Start with **Netlify free subdomain** for immediate deployment. If project continues post-class, pursue SLCC subdomain or custom domain.

---

## 4. Video Production Standards

### 4.1 Video Format Specifications

**Recording Settings:**
- **Resolution:** 1920x1080 (1080p Full HD)
- **Frame Rate:** 30 fps (standard for instructional content)
- **Aspect Ratio:** 16:9 (YouTube/web standard)
- **Audio:**
  - Sample Rate: 48kHz
  - Bit Rate: 192kbps or higher
  - Format: AAC (YouTube standard)
- **File Format:** MP4 (H.264 codec for broad compatibility)

**Length Targets per Chapter:**
- **Chapter 1-2:** 10-15 minutes (conceptual content)
- **Chapter 3:** 15-20 minutes (tool setup demonstrations)
- **Chapter 4:** 20-25 minutes (hands-on coding walkthrough)
- **Chapter 5:** 8-12 minutes (playtesting overview)
- **Total:** ~70-90 minutes of video content

**Rationale for Length:**
- Attention span research: 10-15 min optimal for online learning
- Allows for focused, digestible content
- Students can pause/resume without losing context
- Easier to re-watch specific sections

### 4.2 Recording Tools Recommendations

**Primary Recommendation: OBS Studio (Free & Open Source)**

**Features:**
- Screen + webcam recording
- Scene switching (screen, webcam, screen+webcam)
- Audio mixing (mic + system audio)
- Cross-platform (Windows, macOS, Linux)
- No watermarks, no time limits
- Active community, extensive tutorials

**Setup Guide:**
1. Download OBS Studio: https://obsproject.com/
2. Configure scenes:
   - Scene 1: Full screen capture (for demonstrations)
   - Scene 2: Webcam + screen (for introductions)
   - Scene 3: Webcam only (for direct-to-camera segments)
3. Audio settings:
   - Mic input: Built-in or external mic
   - System audio: Capture game engine sounds
4. Recording settings:
   - Output: MP4, 1920x1080, 30fps
   - Encoder: x264 (CPU) or NVENC (NVIDIA GPU)

**Alternative Options:**

| Tool | Platform | Pros | Cons | Best For |
|------|----------|------|------|----------|
| **ScreenFlow** | macOS | Professional editing, built-in editor | $169 (paid) | macOS users willing to invest |
| **Camtasia** | Win/Mac | Screen recording + editing | $299 (paid) | All-in-one solution |
| **QuickTime** | macOS | Simple, built-in | Limited features, no editing | Quick screen recordings |
| **Loom** | Web/App | Easy sharing, cloud storage | 5-min limit (free tier) | Short tutorial clips |
| **ShareX** | Windows | Free, lightweight | Basic features only | Windows screen capture |

**Recommendation:** **OBS Studio** for zero cost and professional features.

**Microphone Recommendations:**

| Type | Budget | Recommendation | Price |
|------|--------|----------------|-------|
| **Built-in Laptop Mic** | $0 | OK for testing, not final | Free |
| **USB Microphone** | $50-100 | Blue Yeti Nano, Fifine K669 | Good quality |
| **Gaming Headset Mic** | $30-80 | HyperX Cloud II, use if available | Decent quality |
| **Lavalier Mic** | $20-50 | BOYA BY-M1 (smartphone/computer) | Portable, good audio |

**Minimum Requirement:** Quiet recording environment, USB mic or quality built-in mic (test audio levels first).

### 4.3 Editing Tools Recommendations

**Primary Recommendation: DaVinci Resolve (Free Version)**

**Features:**
- Professional-grade editing (used in Hollywood)
- Free version has 99% of features
- Color correction, audio editing, effects
- Cross-platform (Windows, macOS, Linux)
- Export to YouTube optimized settings
- Learning resources: extensive tutorials available

**Editing Workflow:**
1. Import raw recording (MP4 from OBS)
2. Cut out mistakes, long pauses, "um"s
3. Add intro/outro title cards
4. Insert B-roll (screenshots, diagrams) where helpful
5. Add background music (low volume, royalty-free)
6. Color correct if needed (match lighting across clips)
7. Export for YouTube (1080p, H.264, AAC audio)

**Alternative Free Options:**

| Tool | Platform | Pros | Cons | Best For |
|------|----------|------|------|----------|
| **Shotcut** | Win/Mac/Linux | Simple interface, open source | Less powerful than DaVinci | Basic editing |
| **OpenShot** | Win/Mac/Linux | Beginner-friendly, drag-and-drop | Can be buggy, slower | Quick edits |
| **iMovie** | macOS | Built-in, simple, intuitive | macOS only, limited features | macOS beginners |
| **CapCut** | Win/Mac/Mobile | Mobile-first, templates, effects | Desktop version limited | Social media content |

**Recommendation:** **DaVinci Resolve** for professional quality at zero cost.

### 4.4 Video Script Format

Every video follows this scripted structure to ensure consistency:

```markdown
# Video Script: Chapter [X] - [Title]

**Duration Target:** [X minutes]
**Recorded by:** [Team Member Name]
**Script Version:** v[X]
**Date:** YYYY-MM-DD

---

## INTRO (0:00 - 0:30)

**[ON SCREEN: Title card with chapter number and title]**

**[VOICEOVER - Energetic but calm tone]**
"Welcome to Chapter [X] of the Game Dev Workshop: [Chapter Title].
In this chapter, you'll learn [learning goal 1], [learning goal 2], and [learning goal 3].
This chapter will take about [X minutes], so let's get started!"

**[TRANSITION: Fade to main content]**

---

## SECTION 1: [Topic Name] (0:30 - 3:00)

**[ON SCREEN: Screen recording of [relevant content]]**

**[VOICEOVER - Conversational, explanatory]**
"[Content here - what you'll say to explain the concept. Include pauses where you'll demonstrate something on screen.]

[Example: "Let's start by understanding what a core gameplay loop is. As you can see on screen, I have examples from three popular games..."]

**[ON SCREEN: Show examples/diagrams as mentioned]**

[Continue scripting each point...]

**[TRANSITION: Brief pause, new section begins]**

---

## SECTION 2: [Topic Name] (3:00 - 6:00)

[Continue pattern above...]

---

## DEMONSTRATION: [Hands-on Example] (6:00 - 10:00)

**[ON SCREEN: Switch to demo environment - game engine or tool]**

**[VOICEOVER - Step-by-step, slower pace]**
"Now let's see this in action. I'm going to walk you through [specific task].

First, [step 1 - describe what you're clicking/typing].
[Pause while demonstrating]

Next, [step 2 - describe next action].
[Pause while demonstrating]

Notice how [point out important detail]..."

[Continue step-by-step demo]

---

## KEY TAKEAWAYS (10:00 - 10:30)

**[ON SCREEN: Bullet points appear on screen]**

**[VOICEOVER - Clear, emphasizing each point]**
"To recap, in this chapter you learned:
1. [Key takeaway 1]
2. [Key takeaway 2]
3. [Key takeaway 3]"

---

## OUTRO (10:30 - 11:00)

**[ON SCREEN: Return to webcam or outro card]**

**[VOICEOVER - Encouraging, forward-looking]**
"Great work completing Chapter [X]! Now it's time to put this into practice with the exercise.

You can download the [template name] from the link in the description or on the website.

When you're ready, move on to Chapter [X+1]: [Next Chapter Title], where we'll explore [brief preview of next chapter].

If you found this helpful, give it a thumbs up, and feel free to leave questions in the comments.

See you in the next chapter!"

**[ON SCREEN: End card with links to next chapter, website, resources]**

---

## NOTES FOR EDITOR

- Add intro music (3 seconds, fade in/out)
- Insert diagram at timestamp 2:15 (gameplay-loop-diagram.png)
- Add captions for key terms: "Core Gameplay Loop", "Mechanics"
- B-roll: Show example games mentioned (screenshots from timestamp 1:30-2:00)
- Outro music (5 seconds, fade out)
- End screen: Links to next chapter, website, GitHub repo (last 10 seconds)

---

## RESOURCES MENTIONED IN VIDEO

- [Link to template]
- [Link to example game]
- [Link to further reading]

(Include these in YouTube description)
```

### 4.5 Thumbnail Design Standards

**Specifications:**
- **Resolution:** 1280x720 pixels (YouTube standard)
- **Aspect Ratio:** 16:9
- **File Format:** PNG or JPG (< 2MB file size)
- **Safe Zone:** Keep text/important elements within inner 1280x620 region (avoid edges)

**Design Template Elements:**
1. **Background:**
   - Consistent branded background color or gradient
   - Or: Screenshot from video with 40% opacity overlay

2. **Chapter Number Badge:**
   - Large, prominent chapter number (top-left corner)
   - Circular or rounded square badge
   - Brand color (#2C5AA0)

3. **Title Text:**
   - Chapter title (short version, 2-5 words max)
   - Large, bold, high-contrast font (Montserrat Bold)
   - Text color: White with dark outline or shadow

4. **Visual Element:**
   - Icon, screenshot, or graphic representing chapter topic
   - Example: Lightbulb for ideation, gears for mechanics, laptop for tools

5. **Branding:**
   - "Game Dev Workshop" small text (bottom-right)
   - SLCC logo (if permitted, small, bottom-left)

**Examples:**
- **Chapter 1 Thumbnail:**
  - Badge: "1"
  - Title: "Story & Concept"
  - Visual: Lightbulb icon + notepad graphic
  - Background: Blue gradient

- **Chapter 4 Thumbnail:**
  - Badge: "4"
  - Title: "Build Your Prototype"
  - Visual: Screenshot of game engine interface
  - Background: Green gradient

**Tool Recommendation:** Canva (free tier) or Photoshop/GIMP
- Create master template, duplicate for each chapter
- Change chapter number, title, and visual element
- Export as PNG

### 4.6 Captioning & Accessibility Requirements

**Captions (Subtitles):**
- **Required:** All videos must have accurate captions for accessibility
- **Method 1 (Automatic + Review):**
  - Upload video to YouTube
  - YouTube auto-generates captions (70-80% accurate)
  - Manually review and edit captions for accuracy
  - Correct technical terms, game engine names, etc.
- **Method 2 (Manual):**
  - Use Rev.com ($1.25/min) or Otter.ai (free tier with limits)
  - Upload SRT caption file to YouTube
- **Best Practice:** Review auto-captions for 100% accuracy before publishing

**Audio Descriptions (Future Enhancement):**
- Not required for MVP, but consider for future versions
- Describe on-screen actions for visually impaired users
- Example: "On screen, the instructor clicks the 'New Project' button in the top-left menu"

**Visual Accessibility:**
- Use high-contrast colors in demos (avoid red text on blue background)
- Zoom in on small UI elements when demonstrating
- Highlight mouse cursor or use cursor effects (OBS plugin)
- Speak aloud what you're clicking/typing (narrate actions)

**Language:**
- MVP: English captions only
- Future: Consider community-contributed translations (Spanish, etc.)

### 4.7 YouTube Channel Structure and Playlists

**Channel Name:** "Game Dev Workshop - SLCC" (or similar)

**Channel Organization:**

**Playlists:**
1. **Main Workshop Playlist** (Public)
   - All 5 chapters in order
   - Title: "Game Dev Workshop: From Concept to Prototype"
   - Description: Full workshop content, watch in sequence

2. **By Topic Playlists** (Optional, for discoverability)
   - "Game Design Fundamentals" (Ch. 1-2)
   - "Getting Started with Game Engines" (Ch. 3)
   - "Building Your First Game" (Ch. 4-5)

3. **Engine-Specific Playlists** (If creating engine-specific versions)
   - "Workshop with Godot"
   - "Workshop with Unity"

**Video Titles (SEO-Optimized):**
- Format: `Game Dev Workshop - Ch. [X]: [Full Title] | [Topic Keywords]`
- Examples:
  - `Game Dev Workshop - Ch. 1: Story & Concept Development | Game Design Tutorial`
  - `Game Dev Workshop - Ch. 3: Development Tools & Getting Started | Godot Unity GameMaker`
  - `Game Dev Workshop - Ch. 4: Building Your First Prototype | Beginner Game Development`

**Video Descriptions (Template):**
```
Welcome to Chapter [X] of the Game Dev Workshop!

In this chapter, you'll learn:
- [Learning goal 1]
- [Learning goal 2]
- [Learning goal 3]

🌐 Workshop Website: [URL]
📚 Written Documentation: [URL to chapter page]
💾 Download Templates: [URL to templates]
💻 Code Samples (GitHub): [URL]

⏱ Timestamps:
0:00 - Introduction
0:30 - [Section 1 Title]
3:00 - [Section 2 Title]
6:00 - Demonstration
10:00 - Key Takeaways
10:30 - Outro

🔗 Resources Mentioned:
- [Resource 1 with link]
- [Resource 2 with link]

📌 Next Chapter: [Link to Chapter X+1]

---

This workshop is part of a 5-chapter series designed to help beginners create their first game prototype in ~8 hours using free, open-source tools.

Created by SLCC students for Business 2200.

🎓 About SLCC: [Link to SLCC website]

---

#gamedev #gamedevelopment #tutorial #gamedesign #indiedev #godot #unity #gamemaker #slcc
```

**Channel Branding:**
- **Channel Icon:** Logo or "GDW" text on branded background
- **Channel Banner:** Workshop title, "5-Chapter Series | Free Resources | Beginner-Friendly"
- **About Section:** Mission statement, link to website and GitHub

---

## 5. Collaboration Workflow

### 5.1 Team Structure & Responsibilities

**Team Members:** Anthony (Lead), Gabe, Aaron, Zayda

**Flexible Role Distribution** (tasks can be swapped based on availability):

| Team Member | Primary Focus Areas | Secondary Support |
|-------------|---------------------|-------------------|
| **Anthony (Lead)** | Project coordination, chapter content oversight, final QA | Video recording, website testing |
| **Gabe** | Video production (recording, editing), YouTube management | Chapter content writing |
| **Aaron** | Written documentation (Markdown chapters), GitHub management | Code samples, website development |
| **Zayda** | Template creation, resource curation, testing coordination | Video editing, documentation review |

**Note:** This distribution is a starting point. Team should discuss and adjust based on individual strengths and interests during Week 1 kickoff.

### 5.2 Google Drive for Drafting Content

**Google Drive Structure:**

```
/Game Dev Workshop (Shared Folder)
├── /Scripts (Video Scripts)
│   ├── /Drafts
│   │   ├── chapter-1-script-draft.docx
│   │   ├── chapter-2-script-draft.docx
│   │   └── ...
│   └── /Final
│       ├── chapter-1-script-final-v1.0.docx
│       └── ...
│
├── /Videos
│   ├── /Raw Recordings
│   │   ├── chapter-1-story-concept-raw.mp4
│   │   └── ...
│   ├── /Edited
│   │   ├── chapter-1-story-concept-edited-v1.mp4
│   │   └── ...
│   └── /Thumbnails
│       ├── chapter-1-thumbnail.png
│       └── ...
│
├── /Templates (Editable Student Templates)
│   ├── /Drafts
│   │   ├── game-concept-template-draft.docx
│   │   └── ...
│   └── /Final
│       ├── game-concept-template-v1.0.docx
│       ├── game-concept-template-v1.0.odt
│       └── ...
│
├── /Written Docs (Markdown Drafts)
│   ├── chapter-1-story-concept-draft.md
│   ├── chapter-2-mechanics-design-draft.md
│   └── ... (Before moving to GitHub)
│
├── /Diagrams
│   ├── /Source Files
│   │   ├── gameplay-loop-diagram.fig (Figma)
│   │   ├── project-structure.drawio
│   │   └── ...
│   └── /Exports
│       ├── gameplay-loop-diagram.svg
│       ├── gameplay-loop-diagram.png
│       └── ...
│
├── /Meeting Notes
│   ├── week-1-kickoff-notes.docx
│   ├── week-2-progress-checkin.docx
│   └── ...
│
├── /Testing
│   ├── /Surveys
│   │   ├── pre-workshop-survey.docx
│   │   ├── post-workshop-survey.docx
│   │   └── ...
│   ├── /Feedback
│   │   ├── tester-1-feedback-notes.docx
│   │   └── ...
│   └── testing-protocol.docx
│
└── /Project Management
    ├── task-tracker.xlsx (or link to Trello board)
    ├── timeline-gantt-chart.xlsx
    └── team-availability-calendar.xlsx
```

**Google Drive Usage Guidelines:**

1. **Naming Conventions:**
   - Use descriptive names: `chapter-1-script-draft.docx`, not `script.docx`
   - Include version numbers for finals: `v1.0`, `v1.1`, etc.
   - Date-stamp major revisions: `chapter-1-script-draft-20251105.docx`

2. **Permissions:**
   - All team members: **Editor** access to shared folder
   - External testers: **Viewer** or **Commenter** access to specific files only

3. **Version Control:**
   - Use Google Drive native version history (File → Version history)
   - Major revisions: Create duplicate with new version number (don't overwrite v1.0 with v2.0)
   - Archive old versions to `/Archive/` subfolder after finalization

4. **Comments & Suggestions:**
   - Use Google Docs "Suggesting" mode for peer review (not direct editing)
   - Tag team members with `@Name` for attention
   - Resolve comments after addressing feedback

5. **Transition to GitHub:**
   - Once Markdown docs are finalized in Google Drive, migrate to GitHub
   - Keep Drive version as archive/reference
   - Future updates happen in GitHub, not Drive

### 5.3 Trello for Task Tracking

**Trello Board Structure:**

**Board Name:** "Game Dev Workshop - SLCC"

**Lists (Columns):**

1. **Backlog** (All tasks not yet started)
2. **This Week** (Current sprint tasks)
3. **In Progress** (Actively being worked on)
4. **Review/QA** (Completed, awaiting peer review)
5. **Blocked** (Cannot proceed due to dependency or issue)
6. **Done** (Completed and approved)

**Card Structure:**

Each task is a Trello card with:
- **Title:** Concise task name (e.g., "Write Chapter 1 Script")
- **Description:** Details, acceptance criteria, links to related files
- **Assigned To:** Team member responsible
- **Due Date:** Deadline for completion
- **Labels:**
  - `Video Production` (red)
  - `Written Content` (blue)
  - `Website Dev` (green)
  - `Templates` (yellow)
  - `Testing` (purple)
  - `Priority: High` (orange)
- **Checklist:** Sub-tasks within the card
- **Attachments:** Links to Google Drive files, GitHub PRs, etc.

**Example Card: "Write & Record Chapter 1 Video"**

```
Title: Write & Record Chapter 1 Video

Description:
Create video script for Chapter 1 (Story & Concept Development) and record raw footage.

Acceptance Criteria:
- Script covers all learning goals from PRD
- Script reviewed by at least one team member
- Raw recording is 10-15 minutes
- Audio is clear (no background noise)
- Screen recording is 1080p

Related Files:
- Script Draft: [Link to Google Doc]
- PRD Section: [Link to GitHub]

Checklist:
☐ Write script draft (Gabe)
☐ Peer review script (Aaron or Zayda)
☐ Revise based on feedback
☐ Set up OBS recording environment
☐ Record Chapter 1 video
☐ Upload raw recording to Google Drive
☐ Move card to Review/QA

Assigned To: Gabe
Due Date: Week 2 - November 10
Labels: Video Production, Priority: High
```

**Weekly Workflow:**

1. **Monday (Week Start):**
   - Team reviews "Backlog"
   - Move priority tasks to "This Week" column
   - Assign tasks to team members
   - Set realistic goals for the week

2. **Throughout Week:**
   - Team members work on "This Week" tasks
   - Update card status: move to "In Progress" when starting
   - Move to "Review/QA" when completed
   - If blocked, move to "Blocked" and comment with issue

3. **Friday (Week End):**
   - Team reviews "Review/QA" cards
   - Peer review completed work
   - Approve and move to "Done" or request revisions
   - Discuss "Blocked" items and unblock if possible
   - Plan next week

4. **Ongoing:**
   - Check Trello daily for updates
   - Comment on cards with progress notes
   - Ask questions or tag teammates for help

**Trello Alternatives (If Preferred):**
- **Notion:** More robust, database-style task tracking
- **Asana:** Professional project management tool (free tier)
- **GitHub Projects:** Built into GitHub, integrates with issues/PRs
- **Google Sheets:** Simple checklist/task tracker (low-tech option)

**Recommendation:** **Trello** for simplicity and visual Kanban workflow.

### 5.4 Review Process for Video Scripts Before Recording

**Script Review Workflow:**

1. **Script Drafting (Writer - e.g., Gabe):**
   - Write script in Google Doc (use template format from Section 4.4)
   - Follow standardized structure (Intro → Sections → Demo → Outro)
   - Include notes for editor (timestamps, diagrams, B-roll)
   - Mark as "Draft" in filename and add "Needs Review" comment at top

2. **Peer Review Request (Writer):**
   - Share Google Doc link in team chat/Trello card
   - Tag reviewer: `@Aaron - Please review Chapter 1 script`
   - Provide context: "Focus on clarity and timing"

3. **Peer Review (Reviewer - e.g., Aaron):**
   - Read script while timing (estimate if spoken aloud matches target duration)
   - Check against checklist:
     - [ ] Covers all learning goals from PRD
     - [ ] Follows standardized structure
     - [ ] Uses beginner-friendly language (no unexplained jargon)
     - [ ] Includes clear demonstrations/examples
     - [ ] Pacing is appropriate (not too fast/slow)
     - [ ] Includes engagement elements (questions, encouragement)
     - [ ] Notes for editor are clear
   - Use "Suggesting" mode for edits
   - Add comments for questions or major changes
   - Approve (✅) or Request Revisions (🔄)

4. **Script Revision (Writer):**
   - Address reviewer feedback
   - Resolve comments (mark as "Done" when fixed)
   - If major changes, request second review
   - If minor changes, proceed to recording

5. **Final Approval (Writer + Reviewer):**
   - Move script to `/Scripts/Final/` in Google Drive
   - Update Trello card: "Script Approved ✅"
   - Writer proceeds to recording phase

**Review Turnaround Time:**
- Target: 24-48 hours for peer review
- If urgent, communicate in team chat for expedited review

### 5.5 QA Process for Videos and Written Content

**Video QA Workflow:**

1. **Raw Recording QA (Self-QA by Recorder):**
   - Watch entire raw recording
   - Check technical quality:
     - [ ] Audio is clear (no hum, echo, background noise)
     - [ ] Video is 1080p, not blurry
     - [ ] Screen recording is readable (text not too small)
     - [ ] No major mistakes requiring re-recording
   - If issues: Re-record problematic sections
   - If acceptable: Upload to Google Drive `/Videos/Raw Recordings/`

2. **Editing Phase (Editor - may be same person as recorder):**
   - Import raw recording into DaVinci Resolve
   - Edit according to script notes:
     - Cut out long pauses, mistakes, "um"s
     - Add intro/outro title cards
     - Insert B-roll (screenshots, diagrams) as specified
     - Add background music (low volume, royalty-free)
   - Export edited video to `/Videos/Edited/`
   - Create Trello card: "Chapter X Video - Ready for QA"

3. **Peer Review of Edited Video (Reviewer):**
   - Watch full edited video
   - Check quality checklist:
     - [ ] Content is accurate and matches script
     - [ ] Pacing is good (not too fast/slow)
     - [ ] Audio levels are balanced (voice, music, system sounds)
     - [ ] Visual quality is clear (1080p, readable text)
     - [ ] Transitions are smooth (no jarring cuts)
     - [ ] Intro/outro are professional
     - [ ] Length is within target range (±2 minutes acceptable)
     - [ ] Engagement is maintained (not boring)
   - Provide feedback in Trello card comments
   - Approve (✅) or Request Edits (🔄)

4. **Final QA Before Publishing (Lead - Anthony):**
   - Final watch-through of approved video
   - Verify accessibility:
     - [ ] Captions are accurate (if pre-generated)
     - [ ] No issues that would confuse students
   - Approve for YouTube upload
   - Update Trello: "Chapter X Video - Approved for Upload 🚀"

5. **YouTube Upload & Post-Publication QA:**
   - Upload to YouTube with optimized title, description, tags
   - Review auto-generated captions, edit for accuracy
   - Create thumbnail using template
   - Add video to playlist
   - Test embed on website (verify playback)
   - Mark Trello card as "Done"

**Written Content QA Workflow:**

1. **Markdown Drafting (Writer - e.g., Aaron):**
   - Write chapter in Markdown (Google Drive or local editor)
   - Follow chapter structure template
   - Include all sections: intro, content, exercises, resources, navigation
   - Self-review for grammar/spelling (use Grammarly or built-in checker)

2. **Peer Review (Reviewer - e.g., Zayda):**
   - Read Markdown in rendered preview (GitHub preview or Markdown viewer)
   - Check quality checklist:
     - [ ] Content is accurate and matches PRD requirements
     - [ ] Beginner-friendly language (no unexplained jargon)
     - [ ] Heading hierarchy is correct (H1 → H2 → H3)
     - [ ] Code snippets are formatted correctly
     - [ ] Links are functional (test all external links)
     - [ ] Images are referenced and display correctly
     - [ ] Exercises have clear instructions and success criteria
     - [ ] Navigation links (Previous/Next Chapter) are correct
   - Use GitHub PR review or Google Doc comments for feedback
   - Approve or Request Changes

3. **Revision & Final Approval:**
   - Writer addresses feedback
   - Re-review if major changes
   - Merge to GitHub `develop` branch
   - Update website (auto-deploy if CI/CD configured)

4. **Accessibility QA (Final Check):**
   - Run Markdown through accessibility checker (if available)
   - Verify:
     - [ ] Alt text for all images
     - [ ] Heading structure is logical (no skipped levels)
     - [ ] Links have descriptive text (not "click here")
     - [ ] Code snippets have language labels for screen readers

### 5.6 Integration Points Between Team Members' Work

**Workflow Integration:**

```
Video Script (Gabe) → Peer Review (Aaron) → Video Recording (Gabe)
                              ↓
                    Written Docs (Aaron) ← Adapted from Script
                              ↓
                       GitHub PR (Aaron) → Review (Zayda) → Merge to develop
                              ↓
                      Website Update (Auto-deploy)
                              ↓
            YouTube Upload (Gabe) → Embed on Website (Aaron)
                              ↓
                        Testing (Zayda) → Feedback Loop → Revisions
```

**Key Handoff Points:**

1. **Script → Written Docs:**
   - **Who:** Gabe (script writer) hands off to Aaron (doc writer)
   - **What:** Share finalized script Google Doc link
   - **When:** After script is approved, before video recording
   - **Why:** Aaron can start adapting script to Markdown format while Gabe records
   - **Communication:** Trello comment: "@Aaron - Chapter 1 script finalized, ready for Markdown adaptation"

2. **Diagrams → Docs/Video:**
   - **Who:** Zayda (creates diagrams) hands off to Aaron (docs) and Gabe (video)
   - **What:** Export diagrams to `/Diagrams/Exports/` in Drive + push to GitHub `/assets/diagrams/`
   - **When:** Before docs are finalized or video is edited
   - **Communication:** Trello comment: "Gameplay loop diagram ready - [link to SVG]"

3. **Templates → Docs/Video:**
   - **Who:** Zayda (template creator) hands off to Aaron (docs) and Gabe (video)
   - **What:** Finalized templates in Google Drive `/Templates/Final/` + GitHub `/templates/`
   - **When:** Before exercises are written (docs) or mentioned in video
   - **Communication:** "Game concept template v1.0 ready for download - [link]"

4. **Edited Video → Website:**
   - **Who:** Gabe (video editor) hands off to Aaron (website maintainer)
   - **What:** YouTube video URL for embedding
   - **When:** After video is uploaded to YouTube and set to Public or Unlisted
   - **Communication:** "Chapter 1 video live on YouTube - [URL] - please embed on website"

5. **Written Docs → Website:**
   - **Who:** Aaron (doc writer) commits to GitHub → Website auto-deploys
   - **What:** Markdown files in `/docs/chapters/` render on website
   - **When:** After peer review and merge to `main` branch
   - **Communication:** Trello update: "Chapter 1 docs merged to main, live on website"

6. **Testing Feedback → All:**
   - **Who:** Zayda (testing coordinator) compiles feedback → All team members
   - **What:** Summary of tester feedback with prioritized improvements
   - **When:** After external user testing (Week 5-6)
   - **Communication:** "User testing results - [link to summary doc] - action items for each chapter"

**Avoiding Conflicts:**

- **Clear Task Ownership:** One person responsible per task (no two people editing same file simultaneously)
- **Communication:** Over-communicate handoffs in Trello and team chat
- **Version Control:** Use Git branches for parallel work, merge via PRs after review
- **Sync Meetings:** Weekly check-ins to ensure everyone is aligned

---

## 6. Quality Standards

### 6.1 Written Content Checklist

Before marking any written document (chapter, guide, template) as complete, verify:

**Content Accuracy & Completeness:**
- [ ] All learning goals from PRD are addressed
- [ ] Content matches approved script (if parallel to video)
- [ ] All exercises have clear instructions and success criteria
- [ ] All technical information is accurate (tested/verified)
- [ ] No placeholder text (e.g., "TODO", "INSERT LINK HERE")

**Clarity & Readability:**
- [ ] Beginner-friendly language (jargon defined in glossary)
- [ ] Sentences are concise and active voice
- [ ] Paragraphs are short (3-5 sentences max)
- [ ] Complex concepts are broken down with examples
- [ ] Tone is encouraging and supportive

**Formatting & Structure:**
- [ ] Heading hierarchy is correct (H1 → H2 → H3, no skipped levels)
- [ ] Lists are formatted consistently (numbered for steps, bulleted for items)
- [ ] Code snippets use proper Markdown syntax with language labels
- [ ] Links use descriptive text (not "click here")
- [ ] Images are referenced and display correctly
- [ ] Navigation links (Previous/Next) are functional

**Grammar & Spelling:**
- [ ] No spelling errors (run through Grammarly or spellcheck)
- [ ] Punctuation is correct
- [ ] Capitalization follows style guide (sentence case for headings)
- [ ] Consistent terminology (use glossary terms)

**Accessibility:**
- [ ] Alt text for all images (descriptive, not "image1.png")
- [ ] Links are descriptive ("Godot installation guide" not "here")
- [ ] Heading structure is logical for screen readers
- [ ] No color-only indicators (use icons + text)

**Testing:**
- [ ] All external links are functional (tested within 7 days of publication)
- [ ] All downloadable assets are accessible (templates, code samples)
- [ ] Instructions tested by at least one other person (peer review)

### 6.2 Video Quality Checklist

Before publishing any video, verify:

**Technical Quality:**
- [ ] Resolution is 1920x1080 (1080p Full HD)
- [ ] Video is clear, not blurry or pixelated
- [ ] Audio is clear (no hum, echo, background noise)
- [ ] Audio levels are balanced (voice, music, system sounds)
- [ ] No distracting visual glitches or artifacts

**Content Quality:**
- [ ] Content matches approved script
- [ ] All learning goals are addressed
- [ ] Demonstrations are clear and easy to follow
- [ ] Pacing is appropriate (not too fast or slow)
- [ ] Length is within target range (±2 minutes acceptable)

**Production Quality:**
- [ ] Intro/outro title cards are professional
- [ ] Transitions are smooth (no jarring cuts)
- [ ] Background music is subtle (not overpowering voice)
- [ ] B-roll/diagrams are inserted where helpful
- [ ] Screen text is readable (zoomed in if needed)
- [ ] Mouse cursor is visible and easy to follow

**Engagement:**
- [ ] Opening hook is engaging (first 10 seconds)
- [ ] Voiceover is energetic but natural (not monotone)
- [ ] Includes encouragement and reassurance
- [ ] Key takeaways are summarized at end
- [ ] Next steps are clear (exercise, next chapter)

**Accessibility:**
- [ ] Captions are accurate (auto-generated reviewed and corrected)
- [ ] Actions are narrated (not just shown silently)
- [ ] High contrast for on-screen text
- [ ] Visual elements have verbal descriptions

**Metadata & Publishing:**
- [ ] Title follows SEO format with keywords
- [ ] Description includes timestamps, links, and resources
- [ ] Thumbnail is professional and consistent with template
- [ ] Video is added to correct playlist
- [ ] Tags are relevant and descriptive
- [ ] End screen includes links to next chapter and website

### 6.3 Accessibility Checklist

All content (written, video, website) must meet these accessibility standards:

**Visual Accessibility:**
- [ ] **High Contrast Text:** Minimum 4.5:1 contrast ratio for body text, 3:1 for headings
- [ ] **Readable Font Size:** Minimum 16px for body text (website), 11pt for PDF
- [ ] **No Color-Only Indicators:** Use icons + text (e.g., "⚠️ Warning" not just yellow highlighting)
- [ ] **Alt Text for Images:** All images have descriptive alt text
- [ ] **Zoom-Friendly:** Content remains usable at 200% zoom (website)

**Auditory Accessibility:**
- [ ] **Captions for Videos:** All videos have accurate, synchronized captions
- [ ] **Transcript Available:** Video transcripts available on website (optional for MVP)
- [ ] **No Audio-Only Information:** Visual confirmation of audio cues (e.g., "As you can hear, the character jumped" → show jump on screen)

**Navigation Accessibility:**
- [ ] **Heading Structure:** Logical hierarchy (H1 → H2 → H3, no skipped levels)
- [ ] **Keyboard Navigation:** Website is fully navigable without mouse (Tab key, Enter)
- [ ] **Skip Links:** "Skip to main content" link on website
- [ ] **Clear Focus Indicators:** Visible outline when tabbing through links/buttons

**Content Accessibility:**
- [ ] **Plain Language:** Clear, concise, beginner-friendly (avoid jargon)
- [ ] **Defined Terminology:** Technical terms defined in glossary or on first use
- [ ] **Descriptive Links:** Links describe destination ("Godot setup guide" not "click here")
- [ ] **Consistent Layout:** Predictable structure across chapters/pages

**Testing:**
- [ ] **Screen Reader Test:** Test with NVDA (Windows) or VoiceOver (macOS)
- [ ] **Color Contrast Check:** Use WebAIM Contrast Checker or browser extension
- [ ] **Keyboard Navigation Test:** Navigate website using only keyboard
- [ ] **Mobile Test:** Verify content works on mobile devices (responsive design)

**Tools for Accessibility Testing:**
- **WAVE (Web Accessibility Evaluation Tool):** Browser extension for website testing
- **axe DevTools:** Browser extension for automated accessibility checks
- **WebAIM Contrast Checker:** https://webaim.org/resources/contrastchecker/
- **Screen Readers:** NVDA (free, Windows), VoiceOver (built-in, macOS)

### 6.4 Testing Validation Criteria

All content must pass these testing criteria before public release:

**Peer Review (Internal):**
- [ ] At least one team member (not author) has reviewed content
- [ ] All peer review feedback has been addressed
- [ ] Content meets all quality checklist items above

**Technical Validation:**
- [ ] All installation instructions tested on fresh computer/VM
- [ ] All code samples compile/run without errors
- [ ] All downloadable templates open correctly (tested in Word and LibreOffice)
- [ ] All external links are functional (tested within 7 days)

**User Testing (External):**
- [ ] Minimum 2 external testers from target audience (SLCC students, beginner-level)
- [ ] Pre-workshop survey completed (baseline skill assessment)
- [ ] Testers complete all 5 chapters and exercises
- [ ] Post-workshop survey completed (satisfaction, feedback)
- [ ] 80%+ of testers achieve success criteria:
  - Successfully install chosen game engine
  - Complete all exercises
  - Produce working prototype (Chapter 4)
  - Report "satisfied" or "very satisfied" overall

**Time Validation:**
- [ ] At least one team member completes each chapter while timing
- [ ] Average completion times within ±20% of estimates
- [ ] If times exceed estimates, adjust time targets or reduce content

**Accessibility Validation:**
- [ ] Website passes WAVE accessibility checker (0 errors)
- [ ] Content tested with screen reader (key sections readable)
- [ ] Video captions reviewed for 100% accuracy

**Quality Thresholds:**

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Peer Review Score** | ≥4/5 average | Quality checklist rating (1-5 scale) |
| **User Satisfaction** | ≥80% "satisfied" or "very satisfied" | Post-workshop survey |
| **Completion Rate** | 100% of testers complete all chapters | Tracking survey/feedback |
| **Prototype Success** | 100% of testers produce working prototype | Verification in Chapter 4 |
| **Time Accuracy** | ±20% of estimates | Tester-reported times |
| **Link Functionality** | 100% of links work | Manual testing |
| **Accessibility Errors** | 0 critical errors | WAVE checker |

**What to Do If Testing Fails:**

1. **Below Threshold:**
   - Analyze feedback to identify root causes
   - Prioritize critical issues (blockers, confusion, errors)
   - Revise content to address top 3 issues
   - Re-test with same or new testers

2. **Time Overruns:**
   - Option 1: Reduce content (simplify, remove non-essential)
   - Option 2: Increase time estimates (realistic expectations)
   - Option 3: Split long chapters into sub-sections

3. **Technical Issues:**
   - Update instructions with clarifications
   - Add troubleshooting section for common issues
   - Verify on multiple platforms (Windows, macOS, Linux if possible)

---

## 7. Technical Stack Recommendations

### 7.1 Website Technology Stack

**Recommended Stack: Astro + Markdown + Netlify**

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **Framework** | Astro 4.x | Fast static site generator, Markdown support, component-based, minimal JS |
| **Content Format** | Markdown (.md) | Easy to write, version-controlled, portable, rendered to HTML |
| **Styling** | Vanilla CSS | Simple, no build step for CSS, CSS custom properties for theming |
| **Hosting** | Netlify | Free tier, auto-deploy from GitHub, CDN, HTTPS, build previews |
| **Video Hosting** | YouTube | Free unlimited hosting, reliable CDN, captions, playlists, analytics |
| **Version Control** | Git + GitHub | Industry standard, free, built-in collaboration tools |
| **CI/CD** | Netlify Auto-Deploy | Deploys on push to `main` branch, no manual deployment |

**Why Astro?**
- **Performance:** Generates static HTML, minimal JavaScript (fast load times)
- **Developer Experience:** Simple syntax, clear documentation, active community
- **Markdown-First:** Natively supports Markdown content with frontmatter
- **Flexibility:** Can add React/Vue/Svelte components if needed (future enhancement)
- **SEO-Friendly:** Server-rendered HTML, excellent for search engines
- **Free & Open Source:** No costs, no vendor lock-in

**Astro Project Structure:**

```javascript
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://gamedevworkshop.netlify.app',
  markdown: {
    shikiConfig: {
      theme: 'github-dark', // Syntax highlighting theme for code
    },
  },
});
```

**Example Page Component:**

```astro
---
// src/pages/chapters/[slug].astro
import BaseLayout from '../../layouts/BaseLayout.astro';
import ChapterNav from '../../components/ChapterNav.astro';
import VideoPlayer from '../../components/VideoPlayer.astro';

// Fetch chapter content from Markdown
const { slug } = Astro.params;
const chapters = await Astro.glob('../../content/chapters/*.md');
const chapter = chapters.find(c => c.file.endsWith(`${slug}.md`));
---

<BaseLayout title={chapter.frontmatter.title}>
  <article>
    <header>
      <h1>{chapter.frontmatter.title}</h1>
      <p>{chapter.frontmatter.description}</p>
    </header>

    <!-- Video Section -->
    <VideoPlayer videoId={chapter.frontmatter.youtubeId} />

    <!-- Written Content -->
    <section class="content">
      <chapter.Content />
    </section>

    <!-- Navigation -->
    <ChapterNav prev={chapter.frontmatter.prevChapter} next={chapter.frontmatter.nextChapter} />
  </article>
</BaseLayout>
```

### 7.2 Video Hosting Strategy

**Primary Strategy: YouTube Embed**

**Rationale:**
- **Free & Unlimited:** No storage or bandwidth costs
- **Reliable:** Global CDN, 99.9% uptime
- **Features:** Player controls, quality adjustment, captions, playback speed
- **Analytics:** Views, watch time, demographics (valuable for feedback)
- **Accessibility:** Built-in caption support, keyboard navigation
- **Community:** Comments, likes, playlists (optional engagement)
- **Mobile-Optimized:** Responsive player, works on all devices

**YouTube Channel Setup:**
1. Create channel: "Game Dev Workshop - SLCC"
2. Upload videos with optimized titles, descriptions, tags
3. Create playlist: "Game Dev Workshop: Complete Series"
4. Set videos to Public (or Unlisted if you prefer less discoverability)
5. Enable captions, review auto-generated for accuracy
6. Design consistent thumbnails (1280x720)

**Embedding on Website:**
- Use responsive iframe embed (see Section 3.3)
- Parameters: `?rel=0` (hide related videos from other channels), `?modestbranding=1` (minimal YouTube logo)
- Fallback: Link to watch on YouTube if embed fails

**Backup Strategy (If Needed):**
- Store all edited videos in Google Drive `/Videos/Edited/` (backup only)
- Download YouTube videos periodically (backup in case of account issues)
- Future: Consider Vimeo (more professional, $7/mo for 5GB storage) if YouTube is unsuitable

**Self-Hosting Not Recommended for MVP:**
- **Cost:** Bandwidth costs for video streaming (1GB video × 100 views = 100GB bandwidth)
- **Complexity:** Requires video hosting service or cloud storage (AWS S3 + CloudFront)
- **Maintenance:** Need to manage video encoding, adaptive bitrate, player compatibility
- **Use Case:** Only if YouTube is blocked or unavailable for students

### 7.3 Development Tools

| Purpose | Tool | Free? | Platform | Notes |
|---------|------|-------|----------|-------|
| **Code Editor** | Visual Studio Code | Yes | Win/Mac/Linux | Markdown preview, Git integration |
| **Video Recording** | OBS Studio | Yes | Win/Mac/Linux | Screen + webcam recording |
| **Video Editing** | DaVinci Resolve | Yes (Free ver.) | Win/Mac/Linux | Professional editing features |
| **Image Editing** | GIMP | Yes | Win/Mac/Linux | Photoshop alternative |
| **Vector Graphics** | Inkscape | Yes | Win/Mac/Linux | Illustrator alternative |
| **Diagramming** | Draw.io (diagrams.net) | Yes | Web/Desktop | Flowcharts, diagrams |
| **Design/Mockups** | Figma | Yes (Free tier) | Web | UI design, thumbnails |
| **Markdown Editor** | Typora or VS Code | Yes | Win/Mac/Linux | WYSIWYG or live preview |
| **Git GUI** | GitHub Desktop | Yes | Win/Mac | Simplified Git interface |
| **Screen Recording** | OBS Studio | Yes | Win/Mac/Linux | Same as video recording |
| **Audio Recording** | Audacity | Yes | Win/Mac/Linux | If recording voiceover separately |
| **PDF Creation** | Pandoc or LibreOffice | Yes | Win/Mac/Linux | Convert Markdown to PDF if needed |

**Team Setup Recommendations:**
- **Everyone:** VS Code (consistent editor), GitHub Desktop (easy Git)
- **Video Team:** OBS Studio (recording), DaVinci Resolve (editing), Figma (thumbnails)
- **Content Team:** VS Code (Markdown), Draw.io (diagrams)
- **All:** Google Drive Desktop app (sync files locally)

### 7.4 Deployment & CI/CD

**Automated Deployment Workflow (Netlify):**

```
1. Developer commits changes to GitHub repository
   ├── Branch: feature/chapter-1-content
   └── Commit: "docs: add Chapter 1 introduction"

2. Developer creates Pull Request (PR)
   ├── PR: feature/chapter-1-content → develop
   └── Netlify automatically creates Deploy Preview

3. Netlify Build Preview
   ├── Build command: npm run build (in /website directory)
   ├── Publish directory: website/dist
   └── Preview URL: https://deploy-preview-123--gamedevworkshop.netlify.app

4. Team reviews PR and Deploy Preview
   ├── Check content on preview URL
   └── Approve PR if looks good

5. PR merged to develop branch
   └── Netlify deploys develop branch to staging URL (optional)

6. When ready for production
   ├── Merge develop → main
   └── Netlify deploys main branch to production URL
       └── Live: https://gamedevworkshop.netlify.app
```

**Netlify Configuration (`netlify.toml`):**

```toml
[build]
  base = "website/"
  command = "npm run build"
  publish = "dist/"

[build.environment]
  NODE_VERSION = "20"

[[redirects]]
  from = "/docs/*"
  to = "https://github.com/your-username/gameDevWorkshop/tree/main/docs/:splat"
  status = 301

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
```

**Benefits:**
- **Zero Configuration:** Connect GitHub repo, auto-deploy on push
- **Deploy Previews:** Test changes before merging (see live preview of PR)
- **Rollback Capability:** Revert to previous deployment with one click
- **Custom Domain:** Add custom domain or use free `.netlify.app` subdomain
- **HTTPS:** Automatic SSL certificate (secure website)

**Alternative CI/CD (GitHub Actions):**

If using GitHub Pages instead of Netlify:

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
        working-directory: ./website
      - run: npm run build
        working-directory: ./website
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./website/dist
```

**Recommendation:** **Netlify** for simplicity and deploy previews.

---

## 8. Asset Management

### 8.1 Asset Lifecycle

All assets (images, diagrams, videos, templates) follow this lifecycle:

```
1. Creation (Drafting)
   ├── Created in appropriate tool (Figma, Google Docs, OBS)
   ├── Saved in Google Drive with "draft" naming
   └── Work-in-progress, not ready for publication

2. Review (QA)
   ├── Peer review for quality, accuracy
   ├── Feedback provided, revisions made
   └── Approved or sent back to Creation

3. Finalization
   ├── Export to final format (PNG, MP4, DOCX, ODT)
   ├── Saved in Google Drive "/Final" folders
   └── Ready for publication

4. Publication
   ├── Images/Diagrams → GitHub /assets/
   ├── Videos → YouTube + website embed
   ├── Templates → GitHub /templates/ + website download links
   └── Documents → GitHub /docs/

5. Maintenance (Post-Launch)
   ├── Track issues or needed updates
   ├── Revise if feedback indicates errors
   ├── Version increment (v1.1, v1.2)
   └── Re-publish updated assets
```

### 8.2 Image Assets Management

**Types of Image Assets:**
1. **Screenshots:** Game engine interfaces, tool setups
2. **Diagrams:** Flowcharts, concept maps, workflows
3. **Icons:** UI icons for website, badges, logos
4. **Thumbnails:** YouTube video thumbnails
5. **Branding:** Logo, banner, social media graphics

**Storage & Organization:**

**Google Drive (Editable Source Files):**
```
/Assets
├── /Diagrams
│   ├── /Source (Figma, Draw.io files)
│   │   ├── gameplay-loop-diagram.fig
│   │   ├── project-structure.drawio
│   │   └── ...
│   └── /Exports (PNG, SVG for publication)
│       ├── gameplay-loop-diagram.svg
│       ├── gameplay-loop-diagram.png
│       └── ...
│
├── /Screenshots
│   ├── /Godot
│   │   ├── godot-interface-overview.png
│   │   ├── godot-scene-hierarchy.png
│   │   └── ...
│   ├── /Unity
│   └── /GameMaker
│
├── /Thumbnails
│   ├── /Source (PSD, Figma)
│   │   └── thumbnail-template.psd
│   └── /Final
│       ├── chapter-1-thumbnail.png
│       └── ...
│
└── /Branding
    ├── logo.svg
    ├── logo.png
    └── banner-1920x1080.png
```

**GitHub (Published Assets):**
```
/assets
├── /images
│   ├── /screenshots
│   │   ├── godot-interface-overview.png
│   │   └── ...
│   ├── /diagrams
│   │   ├── gameplay-loop-diagram.svg
│   │   └── ...
│   └── /icons
│       └── ...
│
└── /brand
    ├── logo.svg
    └── logo.png
```

**Optimization:**
- **Screenshots:** Compress PNG files (use TinyPNG or ImageOptim) to reduce file size
- **Diagrams:** Use SVG (vector) when possible for scalability
- **Thumbnails:** 1280x720, optimized for web (<500KB)
- **Alt Text:** Write descriptive alt text for all images in Markdown/HTML

**Naming Conventions:**
- `[context]-[description]-[date].png`
- Examples:
  - `godot-interface-project-setup-20251105.png`
  - `diagram-gameplay-loop.svg`
  - `chapter-1-thumbnail.png`

### 8.3 Video Assets Management

**Storage Strategy:**

**Google Drive (Working Files):**
- **Raw Recordings:** Full-quality recordings (large files, 1-5GB each)
  - Location: `/Videos/Raw Recordings/`
  - Retention: Keep until project complete (backup), then archive or delete
- **Edited Videos:** Final edited videos before YouTube upload
  - Location: `/Videos/Edited/`
  - Retention: Permanent backup in case YouTube issues
- **Project Files:** DaVinci Resolve project files (`.drp`)
  - Location: `/Videos/Project Files/`
  - Retention: Keep for future edits or revisions

**YouTube (Published Videos):**
- **Primary Hosting:** All final videos
- **Playlist:** "Game Dev Workshop: Complete Series"
- **Download Backup:** Periodically download YouTube videos (backup in case of account issues)
- **Retention:** Permanent

**File Naming:**
- Raw: `chapter-[XX]-[slug]-raw-YYYYMMDD.mp4`
- Edited: `chapter-[XX]-[slug]-final-v[N].mp4`
- Examples:
  - `chapter-01-story-concept-raw-20251105.mp4`
  - `chapter-01-story-concept-final-v1.mp4`

**Backup Strategy:**
- Google Drive: Primary backup (edited videos)
- External Hard Drive: Offline backup (optional, for team lead)
- YouTube: Live public hosting

### 8.4 Template Assets Management

**Template Formats:**
- **Microsoft Word (.docx):** Most widely used
- **LibreOffice (.odt):** Open-source alternative
- Both formats provided for all templates (accessibility)

**Storage Strategy:**

**Google Drive (Editable Master Copies):**
```
/Templates
├── /Drafts (Work-in-progress)
│   ├── game-concept-template-draft.docx
│   └── ...
└── /Final (Published versions)
    ├── game-concept-template-v1.0.docx
    ├── game-concept-template-v1.0.odt
    └── ...
```

**GitHub (Published for Download):**
```
/templates
├── README.md (Template descriptions)
├── game-concept-template.docx
├── game-concept-template.odt
├── gdd-template.docx
├── gdd-template.odt
├── playtesting-questionnaire.docx
├── playtesting-questionnaire.odt
├── feedback-worksheet.docx
└── feedback-worksheet.odt
```

**Website (Download Links):**
- Direct links to GitHub `/templates/` files
- Example: `https://github.com/your-username/gameDevWorkshop/raw/main/templates/game-concept-template.docx`
- Download button on Resources page with file size indicator

**Version Control:**
- Templates are versioned in Git (track changes)
- Major updates: Increment version number (v1.1, v2.0)
- Changelog in README.md listing template updates

**Testing:**
- Test all templates in Microsoft Word AND LibreOffice
- Verify formatting is preserved across both applications
- Test downloadability (ensure links work, no 404 errors)

### 8.5 Code Sample Assets Management

**Storage & Organization:**

**GitHub (Primary Storage):**
```
/code-samples
├── README.md (Index of all code samples)
├── /godot
│   ├── /player-movement
│   │   ├── player.gd
│   │   ├── README.md (Explanation of code)
│   │   └── project.godot (If full project)
│   ├── /basic-collision
│   │   └── ...
│   └── /simple-ui
│       └── ...
├── /unity
│   ├── /player-movement
│   │   ├── PlayerController.cs
│   │   ├── README.md
│   │   └── ...
│   └── ...
└── /gamemaker
    └── ...
```

**Code Sample Structure:**

Each code sample includes:
1. **Source Code:** Actual script files (`.gd`, `.cs`, `.gml`)
2. **README.md:** Explanation of what code does, how to use it, where to integrate
3. **Comments:** Inline comments in code explaining logic
4. **Full Project (Optional):** Minimal Godot/Unity/GameMaker project for testing

**Example README:**

```markdown
# Player Movement (Godot)

## Overview
This script implements basic 2D player movement using arrow keys or WASD.

## Features
- 8-directional movement
- Configurable speed
- Smooth acceleration/deceleration

## How to Use
1. Create a CharacterBody2D node in your Godot scene
2. Attach this script to the CharacterBody2D
3. Adjust `speed` variable in Inspector (default: 200)
4. Run scene and test with arrow keys

## Code Explanation
See inline comments in `player.gd` for detailed explanation of each section.

## Related Chapter
Chapter 4: Building Your First Prototype - Section 4.2 (Creating Player Movement)
```

**Version Control:**
- All code samples are version-controlled in Git
- Test before committing (ensure code runs without errors)
- Tag major updates (e.g., `v1.0-code-samples`)

**Licensing:**
- All code samples licensed under MIT License (permissive, allows student use)
- Include LICENSE file in `/code-samples/` directory

---

## 9. Testing & Validation Strategy

### 9.1 Testing Phases

**Phase 1: Internal Testing (Weeks 2-4)**
- **Who:** Team members
- **What:** Self-review, peer review, internal QA
- **Goal:** Catch errors, improve clarity, validate technical accuracy

**Phase 2: Alpha Testing (Week 5)**
- **Who:** 1-2 trusted testers (friends, classmates)
- **What:** Complete chapters 1-3, provide detailed feedback
- **Goal:** Identify major issues before external testing

**Phase 3: Beta Testing (Week 5-6)**
- **Who:** 2-3 external testers from target audience (SLCC students)
- **What:** Complete all 5 chapters, exercises, prototype
- **Goal:** Validate user experience, time estimates, success metrics

**Phase 4: Post-Launch Monitoring (Week 6+)**
- **Who:** Students using workshop publicly
- **What:** Collect feedback via surveys, comments, analytics
- **Goal:** Continuous improvement, content updates

### 9.2 Internal Testing Protocol

**Self-Review (Author):**
1. Complete quality checklist (Section 6.1 or 6.2)
2. Read content aloud (catches awkward phrasing)
3. Test all links, downloads, code samples
4. Time yourself completing exercises
5. Fix obvious errors before peer review

**Peer Review (Teammate):**
1. Review assigned content using checklist
2. Provide feedback in Google Doc comments or GitHub PR
3. Rate quality on 1-5 scale (use for tracking improvement)
4. Approve or request revisions

**Technical Validation:**
1. Test all installation instructions on fresh computer/VM
2. Run all code samples (verify no errors)
3. Test all downloads (templates, assets)
4. Verify all links work (use broken link checker tool)

### 9.3 External User Testing Protocol

**Recruitment:**
- Post to SLCC class groups, Discord, social media
- Target: Beginner-level game dev experience (little to no prior knowledge)
- Incentive: Portfolio credit, pizza gift card, or extra credit (if instructor approves)
- Goal: 2-3 testers minimum

**Pre-Testing:**
1. **Pre-Workshop Survey:** Assess skill level, expectations, prior experience
2. **Informed Consent:** Explain testing purpose, time commitment, confidentiality
3. **Provide Materials:** Share website link, GitHub repo link, templates

**During Testing:**
1. **Self-Paced:** Testers complete workshop independently over 5-7 days
2. **Track Progress:** Testers log start/end times for each chapter
3. **Document Issues:** Testers note confusion, errors, blockers in feedback form
4. **Minimal Interference:** Avoid helping unless critical blocker (want authentic experience)

**Feedback Collection:**
1. **During Workshop:** Testers complete brief feedback form after each chapter
   - What was clear?
   - What was confusing?
   - Any errors or broken links?
   - Time taken vs. estimate
2. **Post-Workshop Survey:** Comprehensive feedback after completing all chapters
   - Overall satisfaction (1-5 scale)
   - Did you achieve learning goals? (Yes/No + explanation)
   - Would you recommend to a friend? (Yes/No)
   - Most valuable chapter? Least valuable?
   - Suggestions for improvement (open-ended)

**Analysis:**
1. Compile all feedback into summary document
2. Identify common issues (mentioned by 2+ testers)
3. Prioritize fixes: Critical (blockers) → High (major confusion) → Medium (minor issues) → Low (nice-to-haves)
4. Assign fixes to team members, set deadline (before Week 6 finalization)

### 9.4 Success Metrics

**Quantitative Metrics:**

| Metric | Target | Measurement | Pass/Fail |
|--------|--------|-------------|-----------|
| **Completion Rate** | 100% | % of testers who complete all 5 chapters | Pass if ≥80% |
| **Prototype Success** | 100% | % of testers who produce working prototype | Pass if 100% |
| **Time Accuracy** | ±20% | Average time vs. estimates per chapter | Pass if within range |
| **User Satisfaction** | ≥4/5 average | Post-workshop survey rating (1-5 scale) | Pass if ≥4/5 |
| **Tool Setup Success** | 100% | % of testers who successfully install engine | Pass if 100% |
| **Link Functionality** | 100% | % of links that work | Pass if ≥95% |

**Qualitative Metrics:**
- **Clarity:** Do testers understand instructions without external help?
- **Engagement:** Do testers feel motivated to complete workshop?
- **Confidence:** Do testers feel confident to continue learning independently?
- **Value:** Do testers feel workshop was worth their time?

**Data Collection:**
- Pre/post-workshop surveys (Google Forms)
- Per-chapter feedback forms (embedded in website or Google Forms)
- Time tracking (testers self-report start/end times)
- Prototype verification (testers submit screenshot or video of working prototype)

**Reporting:**
- Create testing summary document with all metrics
- Include quotes from testers (qualitative feedback)
- Visualize data (charts showing satisfaction, time accuracy, completion rate)
- Present findings to team and Business 2200 class

### 9.5 Iteration & Improvement Process

**Post-Testing Revisions (Week 6):**
1. **Immediate Fixes (Critical):**
   - Broken links, incorrect instructions, major errors
   - Fix within 24-48 hours of identification

2. **High-Priority Improvements:**
   - Sections identified as confusing by multiple testers
   - Time estimate adjustments
   - Missing clarifications or examples
   - Fix before final launch

3. **Medium-Priority Enhancements:**
   - Minor wording improvements
   - Additional resources or examples
   - Fix if time allows before deadline

4. **Low-Priority (Post-Launch):**
   - Nice-to-have features (e.g., video transcripts)
   - Advanced content (Phase 2 features)
   - Defer to post-class updates

**Continuous Improvement (Post-Launch):**
- Monitor YouTube comments, website feedback forms
- Track analytics (video views, chapter completion, bounce rate)
- Collect ongoing feedback from students using workshop
- Schedule periodic content reviews (every 6 months)
- Update for engine version changes (e.g., Godot 5.0 release)

---

## 10. Timeline & Milestones

### 10.1 6-Week Development Cycle

**Week 1: Planning & Setup (Nov 4-10, 2025)**
- Team kickoff meeting: Review PRD, architecture, assign roles
- Set up collaboration tools: Google Drive, Trello, GitHub repo
- Create website skeleton (Astro project, deploy to Netlify)
- Finalize chapter outlines and script templates
- **Milestone:** Project infrastructure ready, team aligned

**Week 2: Content Creation - Chapters 1-2 (Nov 11-17)**
- Write scripts for Chapters 1-2 (Gabe)
- Record Chapter 1 video (Gabe)
- Draft Markdown docs for Chapters 1-2 (Aaron)
- Create templates: Game Concept, GDD (Zayda)
- Design thumbnail template and Chapter 1 thumbnail (Zayda)
- **Milestone:** Chapters 1-2 content drafted, video recorded

**Week 3: Content Creation - Chapters 3-4 (Nov 18-24)**
- Write scripts for Chapters 3-4 (Gabe)
- Edit Chapter 1 video, record Chapter 2-3 videos (Gabe)
- Draft Markdown docs for Chapters 3-4 (Aaron)
- Create tool setup guides (Aaron)
- Create code samples for Chapter 4 (Aaron + Gabe)
- Create templates: Playtesting forms (Zayda)
- **Milestone:** Chapters 3-4 content drafted, Chapters 1-2 videos published

**Week 4: Content Creation - Chapter 5 & Website Development (Nov 25-Dec 1)**
- Write script for Chapter 5 (Gabe)
- Edit Chapters 2-3 videos, record Chapters 4-5 videos (Gabe)
- Draft Markdown docs for Chapter 5 (Aaron)
- Finalize all templates and resources (Zayda)
- Build out website pages (homepage, chapter pages, resources) (Aaron)
- **Milestone:** All content drafted, website structure complete

**Week 5: Testing & Revisions (Dec 2-8)**
- Internal peer review of all chapters (All team)
- Recruit external testers (Zayda)
- Alpha testing with 1-2 trusted testers (All team support)
- Beta testing with 2-3 external SLCC students (Zayda coordinates)
- Edit final videos (Chapters 4-5) and upload to YouTube (Gabe)
- Incorporate tester feedback into content revisions (All team)
- **Milestone:** All content tested, major revisions complete

**Week 6: Finalization & Presentation (Dec 9-15)**
- Final QA: Run through all checklists (All team)
- Publish all videos to YouTube, embed on website (Gabe + Aaron)
- Deploy final website to production (Aaron)
- Create presentation slides and demo materials (All team)
- Rehearse Business 2200 presentation (All team)
- Submit deliverables to instructor (Anthony)
- Present to Business 2200 class (All team)
- **Milestone:** Workshop publicly launched, presentation complete

### 10.2 Critical Path

**Dependencies (Must Complete in Order):**
1. Week 1: Planning → Week 2: Content creation
2. Video script approval → Video recording
3. Video recording → Video editing
4. Markdown docs finalized → Website deployment
5. Chapter 1-3 complete → External testing begins
6. Testing feedback → Final revisions
7. Final revisions → Launch

**Parallelizable Work (Can Happen Simultaneously):**
- Video script writing (Gabe) + Markdown docs (Aaron) + Templates (Zayda)
- Video editing (Gabe) + Website development (Aaron)
- Chapter 1 video production + Chapter 2 content drafting
- Chapters 1-3 testing + Chapters 4-5 finalization

**Potential Bottlenecks:**
1. **Video Production:** Longest lead time (recording + editing)
   - **Mitigation:** Start early (Week 2), parallelize (edit Ch.1 while recording Ch.2)
2. **Testing Recruitment:** May be hard to find testers during Thanksgiving
   - **Mitigation:** Recruit early (Week 4), offer incentives, use class connections
3. **Technical Issues:** Installation guides may have unforeseen platform issues
   - **Mitigation:** Test on multiple computers early (Week 3), build troubleshooting FAQ

### 10.3 Deliverables Checklist

**By Week 6 Deadline, Must Have:**
- [ ] **5 Video Chapters:** Uploaded to YouTube, embedded on website, captions accurate
- [ ] **5 Written Chapters:** Published on website (Markdown rendered), all sections complete
- [ ] **4 Templates:** Downloadable (.docx + .odt), tested in Word and LibreOffice
- [ ] **Code Samples:** Godot, Unity, GameMaker examples in GitHub, tested and working
- [ ] **Website:** Live on Netlify (or equivalent), all pages functional, responsive
- [ ] **GitHub Repository:** Complete with README, organized structure, license
- [ ] **Testing Summary:** User testing results documented, metrics reported
- [ ] **Presentation:** Slides and demo materials ready for Business 2200 class
- [ ] **All Quality Checks:** Passed all checklists (content, video, accessibility)

**Optional (Nice-to-Have):**
- [ ] Video transcripts (text version of video narration)
- [ ] Printable PDF version of workshop (compiled Markdown)
- [ ] Custom domain (instead of Netlify subdomain)
- [ ] Google Analytics setup (track usage)
- [ ] Feedback form on website (collect ongoing student feedback)

---

## Appendix A: Key Architectural Decisions

**Decision 1: Static Site Generator (Astro) vs. CMS (WordPress)**
- **Decision:** Use Astro static site generator
- **Rationale:**
  - Performance: Static HTML is faster than database-driven CMS
  - Simplicity: No server, database, or security updates needed
  - Version Control: Content in Git, not database (easier collaboration)
  - Cost: Free hosting (Netlify), no server/database costs
  - Developer Experience: Markdown-based content, familiar to developers
- **Trade-off:** Less dynamic features (no user accounts, commenting), but not needed for MVP

**Decision 2: YouTube Hosting vs. Self-Hosted Videos**
- **Decision:** Use YouTube for video hosting
- **Rationale:**
  - Cost: Free unlimited storage and bandwidth
  - Reliability: Global CDN, 99.9% uptime
  - Features: Captions, quality adjustment, playlists, analytics
  - Accessibility: Built-in caption support, keyboard navigation
  - No Maintenance: No need to manage video encoding, streaming, player compatibility
- **Trade-off:** Dependent on YouTube platform, ads if not careful (use educational account or Unlisted videos to minimize)

**Decision 3: Markdown vs. WYSIWYG Editor for Content**
- **Decision:** Use Markdown for written documentation
- **Rationale:**
  - Portability: Plain text, works with any tool, not locked into proprietary format
  - Version Control: Git-friendly (text diffs show changes clearly)
  - Simplicity: Easy to learn, no complex formatting
  - Consistency: Forced structure (headings, lists) ensures uniformity
  - Integration: Astro natively supports Markdown rendering
- **Trade-off:** Requires learning Markdown syntax (minimal learning curve), less visual editing experience

**Decision 4: Monorepo vs. Separate Repos for Website/Docs**
- **Decision:** Use monorepo (single repository for all content)
- **Rationale:**
  - Simplicity: One place for everything (easier for team)
  - Consistency: Version website and docs together (no sync issues)
  - Deployment: Website pulls content directly from repo (no cross-repo dependencies)
- **Trade-off:** Larger repository size (not an issue for this scale), less modular (harder to split later, but unlikely need)

**Decision 5: Free vs. Paid Tools**
- **Decision:** Use exclusively free/open-source tools
- **Rationale:**
  - Budget Constraint: $0 budget for project
  - Student Accessibility: Students can use same tools without cost barriers
  - Philosophical Alignment: Workshop promotes free game engines, tools should match
- **Trade-off:** Some paid tools (e.g., Camtasia, ScreenFlow) are more user-friendly, but free alternatives (OBS, DaVinci Resolve) are sufficiently capable

---

## Appendix B: Risk Register

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| **Video production takes longer than expected** | High | High | Start early (Week 2), parallelize editing, simplify content if needed |
| **External testers don't sign up** | Medium | High | Recruit early (Week 4), offer incentives, leverage SLCC clubs/classes |
| **Engine updates break screenshots/instructions** | Medium | Medium | Note engine versions in content, focus on concepts over specific UI, update post-launch |
| **Team member unavailable due to other coursework** | Medium | High | Flexible role distribution, cross-train on tasks, communicate availability early |
| **Technical issues (computer access, software compatibility)** | Medium | Medium | Test on multiple platforms, create troubleshooting FAQ, provide alternatives (web-based tools) |
| **YouTube videos removed or restricted** | Low | High | Backup all videos on Google Drive, have self-hosting plan as backup |
| **Website hosting issues (Netlify downtime)** | Low | Medium | Use reliable host (Netlify has 99.9% uptime), have backup deployment plan (Vercel) |
| **Testing feedback reveals major content issues** | Medium | High | Build buffer time (Week 5), prioritize critical fixes, defer low-priority improvements |
| **Time estimates are inaccurate (too long/short)** | High | Medium | Validate timing during peer review (Week 3-4), adjust estimates based on data |
| **Scope creep (adding too many features)** | Medium | Medium | Strict adherence to PRD, defer Phase 2 ideas to post-launch, remind team of MVP focus |

**Risk Response Plan:**
- **High Likelihood + High Impact:** Monitor closely, implement mitigation proactively
- **Medium Likelihood + High Impact:** Have contingency plan ready, check weekly
- **Low Likelihood:** Accept risk, respond if occurs

---

## Appendix C: Resource Links

**Project Management:**
- Trello: https://trello.com/
- Google Drive: https://drive.google.com/
- GitHub: https://github.com/

**Web Development:**
- Astro Documentation: https://docs.astro.build/
- Netlify: https://www.netlify.com/
- Markdown Guide: https://www.markdownguide.org/

**Video Production:**
- OBS Studio: https://obsproject.com/
- DaVinci Resolve: https://www.blackmagicdesign.com/products/davinciresolve
- YouTube Creator Academy: https://creatoracademy.youtube.com/

**Design Tools:**
- Figma: https://www.figma.com/
- GIMP: https://www.gimp.org/
- Draw.io: https://www.diagrams.net/

**Accessibility:**
- WAVE Accessibility Checker: https://wave.webaim.org/
- WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/
- Web Content Accessibility Guidelines (WCAG): https://www.w3.org/WAI/WCAG21/quickref/

**Learning Resources:**
- Astro Tutorial: https://docs.astro.build/en/tutorial/0-introduction/
- Markdown Tutorial: https://www.markdowntutorial.com/
- Git & GitHub Tutorial: https://docs.github.com/en/get-started/quickstart

---

## Document Status

**Status:** ✅ ARCHITECTURE COMPLETE - Ready for team review and implementation
**Next Steps:**
1. Team reviews architecture document
2. Anthony schedules Week 1 kickoff meeting
3. Create PRD update recommendations document (next task)
4. Begin implementation (set up GitHub repo, Google Drive, Trello board)

**Prepared by:** Winston, Architect
**Based on:** Project Brief v1.0 (Mary), PRD v1.0 (John)
**Review Date:** Week 1 kickoff meeting (November 4-10, 2025)

---

**END OF ARCHITECTURE DOCUMENT**
