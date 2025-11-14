# PRD Update Recommendations

**Version:** 1.0
**Date:** 2025-10-31
**Prepared by:** Winston (Architect)
**For Review by:** John (Product Manager), Team (Anthony, Gabe, Aaron, Zayda)

---

## Executive Summary

This document identifies necessary updates to the existing Product Requirements Document (PRD v1.0) based on the critical shift in deliverable format:

- **Original Assumption:** PDF workshop guide only
- **Actual Deliverables:** Videos + Custom Website + GitHub Repository + Multi-format content

The PRD was written with PDF-first assumptions and needs updates to reflect video production, website development, and multi-format accessibility requirements. This document provides specific recommendations for updating functional requirements, non-functional requirements, technical assumptions, user interface design goals, and epic/story structures.

---

## Table of Contents

1. [Critical Gaps Identified](#1-critical-gaps-identified)
2. [New Functional Requirements](#2-new-functional-requirements)
3. [Existing Requirements to Modify](#3-existing-requirements-to-modify)
4. [Technical Assumptions to Update](#4-technical-assumptions-to-update)
5. [UI Design Goals to Update](#5-ui-design-goals-to-update)
6. [Epic & Story Adjustments](#6-epic--story-adjustments)
7. [Success Metrics to Add](#7-success-metrics-to-add)
8. [Testing Requirements Updates](#8-testing-requirements-updates)
9. [Timeline Implications](#9-timeline-implications)
10. [Priority Matrix](#10-priority-matrix)

---

## 1. Critical Gaps Identified

The current PRD (v1.0) does not address:

### 1.1 Video Production Requirements
- **Gap:** No requirements for video format, length, quality standards, recording tools
- **Impact:** Team lacks clear specifications for video production
- **Reference:** Architecture Section 4 (Video Production Standards)

### 1.2 Website Development Requirements
- **Gap:** No requirements for website structure, navigation, hosting, or technology stack
- **Impact:** No guidance on building the central content delivery platform
- **Reference:** Architecture Section 3 (Website Architecture)

### 1.3 Multi-Format Content Strategy
- **Gap:** No requirements for maintaining consistency between video and written formats
- **Impact:** Risk of content divergence, duplication of effort, inconsistent terminology
- **Reference:** Architecture Section 1.2 (Content Relationship Matrix)

### 1.4 YouTube Channel Management
- **Gap:** No requirements for YouTube channel setup, playlist organization, metadata optimization
- **Impact:** Missed opportunity for discoverability, SEO, and community engagement
- **Reference:** Architecture Section 4.7 (YouTube Channel Structure)

### 1.5 Collaboration Workflow for Video Production
- **Gap:** No requirements for video script review, editing QA, or integration with written content
- **Impact:** Unclear handoffs between video and documentation teams
- **Reference:** Architecture Section 5 (Collaboration Workflow)

### 1.6 Video Accessibility Requirements
- **Gap:** Captions mentioned for PDF, but not for videos (more critical for video content)
- **Impact:** May not meet accessibility standards for hearing-impaired users
- **Reference:** Architecture Section 4.6 (Captioning & Accessibility)

---

## 2. New Functional Requirements

### Category: Video Content Production

**FR-V1: Video Chapter Format**
- The workshop shall provide video content for all 5 chapters, hosted on YouTube and embedded on the website
- Each video shall follow standardized format:
  - Intro (30 seconds): Chapter title, learning goals, time estimate
  - Main content (8-20 minutes): Conceptual explanation, demonstration, key takeaways
  - Outro (30 seconds): Exercise preview, link to docs, next chapter preview
- Video length targets:
  - Chapters 1-2: 10-15 minutes (conceptual)
  - Chapter 3: 15-20 minutes (tool setup)
  - Chapter 4: 20-25 minutes (hands-on coding)
  - Chapter 5: 8-12 minutes (playtesting)
- Technical specifications:
  - Resolution: 1920x1080 (1080p)
  - Frame rate: 30 fps
  - Format: MP4 (H.264 codec, AAC audio)

**FR-V2: Video Production Quality Standards**
- All videos shall meet technical quality requirements:
  - Audio: Clear, no background noise, balanced levels (voice, music, system audio)
  - Visual: 1080p, readable text (zoomed when needed), smooth transitions
  - Editing: Professional intro/outro, B-roll where helpful, background music (low volume)
  - Engagement: Energetic but natural voiceover, encouragement statements, clear demonstrations

**FR-V3: Video Script Documentation**
- Each video shall have an approved script document before recording:
  - Script follows standardized template (intro, sections, demo, outro, editor notes)
  - Script reviewed by at least one team member before recording
  - Script includes timestamps, B-roll notes, caption requirements
  - Script stored in Google Drive `/scripts/final/` after approval

**FR-V4: Video Captions & Accessibility**
- All videos shall have accurate, synchronized captions:
  - Captions cover 100% of spoken content
  - Technical terms, engine names, jargon are spelled correctly
  - Auto-generated captions from YouTube reviewed and corrected for accuracy
  - Visual actions narrated aloud (not just shown silently)

**FR-V5: Video Thumbnails**
- Each video shall have a custom thumbnail following design standards:
  - Resolution: 1280x720 pixels
  - Consistent branding: Chapter number badge, title text (2-5 words), visual element, workshop branding
  - High contrast, readable text (Montserrat Bold font)
  - File size: <2MB (PNG or JPG)

**FR-V6: YouTube Channel Organization**
- Videos shall be organized on YouTube channel:
  - Channel name: "Game Dev Workshop - SLCC" (or similar)
  - Playlist: "Game Dev Workshop: Complete Series" (all 5 chapters in order)
  - Video titles: SEO-optimized format (e.g., "Game Dev Workshop - Ch. 1: Story & Concept Development | Game Design Tutorial")
  - Video descriptions: Include learning goals, timestamps, resource links, website link, next chapter link
  - Tags: Relevant keywords (#gamedev, #tutorial, #godot, #unity, etc.)

### Category: Website Development

**FR-W1: Website Structure**
- The workshop shall have a custom website serving as the central content hub:
  - Homepage: Workshop overview, learning outcomes, chapter cards, "Start Learning" CTA
  - Chapter Pages (5): Video embed, written documentation (toggle/tab), exercises, resources, navigation (prev/next)
  - Resources Page: Templates download section, code samples index, setup guides, community links
  - About Page: Project information, team credits, SLCC context, license info
  - All pages: Consistent header (navigation menu) and footer (quick links, license)

**FR-W2: Video Player Integration**
- Each chapter page shall embed the corresponding YouTube video:
  - Responsive iframe embed (16:9 aspect ratio maintained)
  - Video plays inline without leaving website
  - Captions available (YouTube default)
  - Option to watch on YouTube (link provided)

**FR-W3: Multi-Format Content Toggle**
- Each chapter page shall provide clear access to both learning formats:
  - Video section (primary, above fold)
  - Written documentation section (below video or toggle/tab interface)
  - Students can choose their preferred format or use both
  - Clear labeling: "Watch Video" vs. "Read Documentation"

**FR-W4: Navigation & Discoverability**
- Website navigation shall enable easy chapter-to-chapter progression:
  - Header: Dropdown menu with all 5 chapters (quick access)
  - Chapter pages: Previous/Next buttons (top and bottom of page)
  - Progress indicator: "Chapter X of 5" or progress bar
  - Table of contents (sidebar or collapsible) for in-page navigation
  - Mobile-responsive: Hamburger menu for small screens

**FR-W5: Downloadable Resources Access**
- Website shall provide clear download links for all student resources:
  - Templates: Direct links to GitHub files (.docx and .odt formats)
  - Code samples: Links to GitHub repository directories (view online or download ZIP)
  - Setup guides: Links to Markdown guides or downloadable PDFs
  - File size indicators for downloads (e.g., "game-concept-template.docx (45 KB)")

**FR-W6: Website Accessibility**
- Website shall meet WCAG AA accessibility standards:
  - High-contrast text (minimum 4.5:1 ratio for body, 3:1 for headings)
  - Keyboard navigation (Tab key, Enter to activate links)
  - Screen reader compatibility (proper heading hierarchy, alt text for images)
  - Responsive design (works on desktop, tablet, mobile)
  - Skip to main content link (bypass header navigation)

**FR-W7: Website Hosting & Deployment**
- Website shall be hosted on free, reliable platform:
  - Free tier hosting (Netlify, Vercel, GitHub Pages, or equivalent)
  - HTTPS enabled (SSL certificate)
  - Custom subdomain or free subdomain (e.g., `gamedevworkshop.netlify.app`)
  - Auto-deploy from GitHub repository (CI/CD)
  - Deploy previews for pull requests (test before merging)

### Category: Multi-Format Content Consistency

**FR-M1: Content Relationship Documentation**
- The project shall maintain clear relationships between content formats:
  - Video scripts serve as source material for written documentation
  - Terminology, examples, and learning goals are identical across formats
  - Glossary document defines all technical terms (used consistently in video narration and written docs)
  - Exercises referenced in both video and written formats link to same templates

**FR-M2: Branding & Visual Consistency**
- All content shall follow consistent branding standards:
  - Color palette: Primary (#2C5AA0 blue), Secondary (#E67E22 orange), Warning (#F39C12 yellow), Success (#27AE60 green)
  - Typography: Montserrat (headings), Open Sans (body), Fira Code (code)
  - Iconography: Consistent icons for video (🎥), docs (📄), exercises (✏️), tips (💡), warnings (⚠️)
  - Logo usage: SLCC logo (if permitted) on website header and video outros

**FR-M3: Cross-Format Navigation**
- Students shall be able to easily switch between formats:
  - Video outros mention: "Read the written documentation on the website"
  - Written docs include: "Watch the video version" with embedded player
  - Website chapter pages present both formats in unified interface
  - No duplicate downloads/setup (templates accessible from both formats)

### Category: GitHub Repository

**FR-G1: Repository Structure**
- GitHub repository shall organize content with clear structure:
  - `/docs/chapters/` - Markdown chapter files (written documentation)
  - `/templates/` - Downloadable student templates (.docx, .odt)
  - `/code-samples/` - Example code organized by engine (Godot, Unity, GameMaker)
  - `/assets/` - Images, diagrams, brand assets
  - `/website/` - Website source code (Astro project)
  - `/testing/` - Test plans, surveys, feedback results
  - `README.md` - Repository overview, navigation, links to website and YouTube

**FR-G2: Repository Documentation**
- Repository shall include comprehensive documentation:
  - README.md: Project overview, quick start, links to website and videos
  - CONTRIBUTING.md: Guidelines for contributions (if open to community contributions)
  - LICENSE: Open source license (MIT or Creative Commons)
  - Each code sample directory: README.md explaining code, usage instructions
  - Templates directory: README.md describing each template and usage

**FR-G3: Version Control & Releases**
- Repository shall use structured version control:
  - Branching model: `main` (production), `develop` (integration), `feature/*` (work-in-progress)
  - Commit message standards: Conventional Commits format
  - Pull request workflow: Feature branches → peer review → merge to develop → release to main
  - GitHub Releases: Tagged versions (v1.0-beta, v1.0, v1.1) with changelogs

---

## 3. Existing Requirements to Modify

### FR1: Workshop Structure - MODIFY

**Current (PRD v1.0):**
> The workshop shall consist of exactly 5 chapters with the following titles and time allocations...

**Recommended Change:**
Add clarification that chapters exist in two parallel formats:

> The workshop shall consist of exactly 5 chapters, each delivered in two parallel formats (video and written documentation), with the following titles and time allocations:
> - Chapter 1: Story & Concept Development (1.5 hours for exercises + reading OR video viewing)
> - Chapter 2: Game Mechanics & Design (1.5 hours)
> - Chapter 3: Development Tools & Getting Started (2 hours)
> - Chapter 4: Building Your First Prototype (2.5 hours)
> - Chapter 5: Playtesting & Iteration (0.5 hours)
>
> **Video Format:** 10-25 minute instructional videos (see FR-V1)
> **Written Format:** Markdown documentation with text, images, code snippets (see current FR2)

### FR2: Chapter Components - MODIFY

**Current:**
> Each chapter shall include the following standardized components: Learning goal statement, Instructional content sections, At least one hands-on exercise, Estimated completion time, Resource links, Visual aids...

**Recommended Change:**
Split into two sub-requirements (video and written):

> **FR2a: Video Chapter Components**
> Each video chapter shall include:
> - Opening: Chapter title card, learning goals, time estimate (30s)
> - Main content: Conceptual explanation, demonstration, key takeaways (8-20 min)
> - Closing: Exercise preview, link to written docs, next chapter preview (30s)
> - Professional intro/outro, B-roll, background music, accurate captions
>
> **FR2b: Written Chapter Components**
> Each written documentation chapter shall include:
> - Chapter header: Number, title, learning goals, estimated time, prerequisites
> - Instructional content sections with beginner-friendly language
> - Step-by-step instructions with code snippets (where applicable)
> - Visual aids (screenshots, diagrams, flowcharts)
> - At least one hands-on exercise with clear success criteria
> - Resources section: Further reading, video links, troubleshooting tips
> - Navigation: Previous/Next chapter links, "Back to Home" link

### FR8: Final Deliverable Package - REPLACE

**Current:**
> The final deliverable package shall include:
> - Complete 5-chapter workshop guide in PDF format (target <20MB file size)
> - Separate downloadable templates folder (Word/Google Docs formats)
> - Resource links document (can be appendix in main PDF or separate file)
> - Quick reference sheet summarizing key workflows (1-2 pages)

**Recommended Replacement:**

> **FR8: Final Deliverable Package (Updated)**
> The final deliverable package shall include:
> 1. **Videos:**
>    - 5 video chapters uploaded to YouTube (organized in playlist)
>    - All videos have accurate captions
>    - Consistent thumbnails following design template
> 2. **Website:**
>    - Live website on free hosting platform (Netlify/Vercel/GitHub Pages)
>    - Homepage, 5 chapter pages, resources page, about page
>    - Video embeds and written documentation on chapter pages
>    - Downloadable templates and code samples accessible
> 3. **GitHub Repository:**
>    - Complete repository with organized structure (docs, templates, code-samples, website)
>    - README with project overview and navigation
>    - All Markdown chapters, templates, code samples, assets
>    - Open source license (MIT or CC BY)
> 4. **Supporting Materials:**
>    - Quick reference sheet (PDF, 1-2 pages) available on website
>    - All templates in dual formats (.docx and .odt)
>    - Code samples for Godot, Unity, GameMaker
>    - Tool setup guides (Markdown on website or downloadable PDFs)

### FR11: Consistent Formatting Standards - EXPAND

**Current:**
> All content shall maintain consistent formatting standards: Uniform heading hierarchy, Consistent font family and sizes, Code snippets in monospace, Numbered/bulleted lists, Screenshots with captions...

**Recommended Addition:**
Add branding standards and cross-format consistency:

> **FR11: Consistent Formatting Standards (Expanded)**
> All content (video, written, website) shall maintain consistent formatting and branding:
> - **Typography:** Montserrat (headings), Open Sans (body), Fira Code (code)
> - **Color Palette:** Primary (#2C5AA0 blue), Secondary (#E67E22 orange), Warning (#F39C12), Success (#27AE60)
> - **Iconography:** Video (🎥), Docs (📄), Exercises (✏️), Tips (💡), Warnings (⚠️), Resources (📚)
> - **Heading Hierarchy:** H1 for chapter titles, H2 for sections, H3 for subsections (consistent across written docs and website)
> - **Code Snippets:** Monospace font (Fira Code) with syntax highlighting, language labels for screen readers
> - **Screenshots:** PNG format, compressed for web, captions with red boxes/arrows highlighting UI elements
> - **Terminology:** Glossary document defines all technical terms (used identically in video narration and written docs)
> - **Video Branding:** Consistent intro/outro, thumbnail template, "Game Dev Workshop" branding

---

## 4. Technical Assumptions to Update

### Repository Structure - REPLACE

**Current (PRD v1.0):**
> Repository Structure: Monorepo
> All project files (planning docs, chapter drafts, templates, deliverables) are stored in a single shared Google Drive folder...

**Recommended Replacement:**

> **Repository Structure: Dual-System (Google Drive + GitHub)**
>
> The project uses two complementary systems:
>
> **Google Drive (Drafting & Collaboration):**
> - Video scripts (drafts and final versions)
> - Raw and edited video files
> - Thumbnail source files (PSD, Figma)
> - Diagram source files (Figma, Draw.io)
> - Meeting notes, task tracking exports
> - Templates (editable master copies)
> - **Purpose:** Collaborative editing, large file storage (videos)
>
> **GitHub (Published Content & Version Control):**
> - Written documentation (Markdown chapters)
> - Website source code (Astro project)
> - Templates (published .docx and .odt versions)
> - Code samples (Godot, Unity, GameMaker)
> - Images, diagrams (exported from source files)
> - **Purpose:** Version control, public access, website deployment
>
> **Integration Points:**
> - Scripts drafted in Google Drive → Video recorded → Written docs adapted to Markdown in GitHub
> - Diagrams created in Google Drive → Exported to GitHub `/assets/diagrams/`
> - Templates finalized in Google Drive → Copied to GitHub `/templates/`
> - Website pulls content from GitHub (auto-deploy via Netlify)

### Service Architecture - ADD NEW SECTION

**Current:** N/A (states "This is a document-based product, not software services")

**Recommended Addition:**

> **Service Architecture (Updated for Multi-Format Delivery)**
>
> **Content Delivery Services:**
> 1. **YouTube (Video Hosting):**
>    - Hosts all video content (5 chapters)
>    - Provides CDN, captions, analytics
>    - Free tier (unlimited public videos)
>
> 2. **Netlify (Website Hosting):**
>    - Hosts custom website (Astro static site)
>    - Auto-deploys from GitHub on push to `main` branch
>    - Provides CDN, HTTPS, deploy previews for PRs
>    - Free tier (100GB bandwidth/month, 300 build minutes)
>
> 3. **GitHub (Repository Hosting):**
>    - Stores all source code, documentation, assets
>    - Version control via Git
>    - Public repository (open access to students)
>    - Free tier (unlimited public repos)
>
> **Content Creation Workflow:**
> 1. Planning Phase (Week 1): Define outlines, set up tools
> 2. Drafting Phase (Weeks 2-4): Scripts (Google Drive) → Videos (recorded) → Docs (GitHub Markdown)
> 3. Review Phase (Week 5): Peer reviews, user testing, revisions
> 4. Publishing Phase (Week 6): Videos to YouTube → Website to Netlify → Repository to GitHub
> 5. Maintenance (Post-Launch): Content updates via GitHub PRs, YouTube annotations

### Testing Requirements - EXPAND

**Current:** Manual content testing (peer review, external user testing)

**Recommended Addition:**

> **Testing Requirements (Expanded for Multi-Format Content)**
>
> **Video Testing:**
> - Raw recording QA: Audio clarity, video quality, no major mistakes
> - Edited video peer review: Content accuracy, pacing, audio balance, visual quality
> - Caption accuracy review: All technical terms, engine names spelled correctly
> - Embed testing: Verify YouTube embed works on website (playback, responsiveness)
>
> **Website Testing:**
> - Cross-browser testing: Chrome, Firefox, Safari, Edge (desktop and mobile)
> - Responsive design testing: Desktop (1920x1080), tablet (768px), mobile (375px)
> - Accessibility testing: WAVE checker (0 critical errors), screen reader test (NVDA/VoiceOver)
> - Link functionality: All internal/external links tested (broken link checker)
> - Performance testing: PageSpeed Insights score ≥90 for mobile and desktop
>
> **Content Testing (Existing + Video-Specific):**
> - All existing content testing (peer review, user testing, time validation)
> - Video-specific: User testing includes video viewing experience (clarity, pacing, engagement)
> - Multi-format testing: Testers try both video and written formats, provide feedback on preference

---

## 5. UI Design Goals to Update

### Overall UX Vision - EXPAND

**Current:**
> The workshop guide is a linear, structured learning experience designed for self-paced progression...

**Recommended Expansion:**

> **Overall UX Vision (Multi-Format Learning Experience)**
>
> The workshop is a **multi-format, self-paced learning platform** offering students choice in how they learn:
> - **Video Learners:** Watch instructional videos (10-25 min per chapter) with demonstrations
> - **Reading Learners:** Read written documentation (Markdown chapters) at their own pace
> - **Blended Learners:** Watch videos for demonstrations, reference written docs for details
>
> The UX prioritizes **flexibility and accessibility** through:
> - **Parallel Formats:** Both video and written content cover identical learning goals
> - **Seamless Switching:** Students can switch between formats within same chapter page
> - **Consistent Navigation:** Clear chapter-to-chapter progression across all formats
> - **Unified Resources:** Templates, code samples, exercises accessible from both formats
>
> Visual design is **clean, modern, and student-friendly** with consistent branding across website, videos, and documentation.

### Core Screens and Views - REPLACE

**Current:** Lists PDF-specific views (title page, table of contents, chapter landing pages, etc.)

**Recommended Replacement:**

> **Core Screens and Views (Website-Based)**
>
> 1. **Homepage (`/`):**
>    - Hero section: Workshop title, tagline, "Start Learning" CTA
>    - Workshop overview: What you'll learn, time commitment, prerequisites
>    - Chapter cards (5): Thumbnail, title, description, time estimate, "Start Chapter" button
>    - Learning formats section: Video vs. Written explanation
>    - Tools showcase: Godot, Unity, GameMaker logos + "All Free" badge
>
> 2. **Chapter Pages (`/chapters/chapter-01`, etc.):**
>    - Chapter header: Number, title, learning goals, time estimate
>    - Video section: YouTube embed (responsive, 16:9), video title/description
>    - Written documentation section: Markdown-rendered content, table of contents sidebar
>    - Exercises section: Accordion or cards with instructions, download buttons
>    - Resources section: Links, assets, troubleshooting (collapsible)
>    - Navigation: Previous/Next buttons, progress indicator, "Back to Home"
>
> 3. **Resources Page (`/resources`):**
>    - Templates section: List of templates with download buttons (.docx, .odt)
>    - Code samples section: Organized by engine, "View on GitHub" links, download ZIP option
>    - Setup guides section: Links to Markdown guides or PDFs
>    - External resources: Asset libraries, community links, continued learning
>
> 4. **About Page (`/about`):**
>    - Project information: What is this workshop, who created it, why
>    - Team credits: Anthony, Gabe, Aaron, Zayda with roles
>    - SLCC context: Business 2200 project, SLCC logo (if permitted)
>    - License information: Creative Commons or MIT license details
>    - Feedback/contact: Link to GitHub issues or feedback form
>
> 5. **Navigation Components (All Pages):**
>    - Header: Logo, chapter dropdown menu, resources link, about link
>    - Footer: Quick links (chapters, resources, GitHub, YouTube), license, SLCC info

### Target Device and Platforms - MODIFY

**Current:** Primary: Desktop/laptop (PDF viewing), Secondary: Tablet, Print-friendly

**Recommended Change:**

> **Target Device and Platforms (Website + Video Focus)**
>
> **Primary:** Desktop/laptop (students follow along while using game engine on same device)
> - Video viewing in browser window
> - Written docs in adjacent tab or secondary monitor
> - Responsive design: 1920x1080, 1440x900, 1366x768
>
> **Secondary:** Tablet (students watch videos on tablet while working on desktop)
> - Video-first interface (easier to watch on tablet than read long docs)
> - Website fully responsive for tablet (768px and up)
>
> **Tertiary:** Mobile phone (students review content on-the-go)
> - Website responsive for mobile (375px and up)
> - Video embeds work on mobile (YouTube mobile-optimized)
> - Text readable without zooming
>
> **Not Optimized For:** Print (digital-first experience)
> - However, written documentation could be printed if students prefer (PDF export possible via browser)

---

## 6. Epic & Story Adjustments

### NEW EPIC: Epic 0 - Website & Infrastructure Setup

**Goal:** Establish technical infrastructure before content creation begins.

**New Stories:**
- **Story 0.1:** Set up GitHub repository with folder structure
- **Story 0.2:** Initialize Astro website project and deploy to Netlify
- **Story 0.3:** Set up YouTube channel and create initial branding (channel icon, banner)
- **Story 0.4:** Configure Google Drive folder structure for scripts, videos, diagrams
- **Story 0.5:** Set up Trello board with lists, card templates, team assignments
- **Story 0.6:** Create glossary document for terminology standards
- **Story 0.7:** Design thumbnail template and branding assets (logo, color palette)

**Priority:** Critical (must complete in Week 1 before content creation)

### MODIFY EPIC: Epic 1 - Chapter 1 (Story & Concept Development)

**Current Goal:** Deliver complete Chapter 1 content...

**Updated Goal:** Deliver complete Chapter 1 content in both video and written formats, ensuring consistency across formats and accessibility.

**New Stories to Add:**
- **Story 1.0:** Write video script for Chapter 1 following standardized template
- **Story 1.0.1:** Peer review Chapter 1 video script (review checklist)
- **Story 1.0.2:** Record Chapter 1 video using OBS Studio (raw recording)
- **Story 1.0.3:** Edit Chapter 1 video in DaVinci Resolve (add intro/outro, B-roll, music)
- **Story 1.0.4:** Create Chapter 1 thumbnail using template
- **Story 1.0.5:** Upload Chapter 1 video to YouTube with optimized title, description, tags
- **Story 1.0.6:** Review and correct YouTube auto-generated captions
- **Story 1.9:** Adapt video script to Markdown format for written documentation
- **Story 1.10:** Embed Chapter 1 video on website chapter page
- **Story 1.11:** Verify content consistency between video and written formats (terminology, examples, learning goals)

**Existing Stories (1.1-1.8):** Keep as-is (apply to written documentation format)

### APPLY PATTERN: Epics 2-5 (Chapters 2-5)

**Recommendation:** Apply same pattern as Epic 1 to Epics 2-5:
- Add Stories X.0 (script), X.0.1 (peer review), X.0.2 (record), X.0.3 (edit), X.0.4 (thumbnail), X.0.5 (upload), X.0.6 (captions)
- Add Stories X.9 (adapt to Markdown), X.10 (embed on website), X.11 (verify consistency)

### MODIFY EPIC: Epic 6 - Templates, Resources & Supporting Materials

**Current Goal:** Create all downloadable templates...

**Updated Goal:** Create all downloadable templates, code samples, and supporting materials, and integrate them into website for easy access.

**New Stories to Add:**
- **Story 6.9:** Create code samples for Godot (player movement, collision, UI) with README docs
- **Story 6.10:** Create code samples for Unity (parallel to Godot samples)
- **Story 6.11:** Create code samples for GameMaker (parallel to Godot samples)
- **Story 6.12:** Test all code samples in respective engines (verify they run without errors)
- **Story 6.13:** Build Resources page on website with template download buttons
- **Story 6.14:** Add code sample links to website (GitHub repo directories)
- **Story 6.15:** Create quick reference sheet (PDF, 1-2 pages) and add to website

**Existing Stories (6.1-6.8):** Keep as-is, modify to include website integration

### MODIFY EPIC: Epic 7 - Testing, Review & Finalization

**Current Goal:** Conduct peer reviews, execute external user testing, incorporate feedback, and package final deliverables...

**Updated Goal:** (Same goal, but update stories to include video/website testing)

**New Stories to Add:**
- **Story 7.0.1:** Peer review all video content using video quality checklist
- **Story 7.0.2:** Test all YouTube embeds on website (playback, responsiveness)
- **Story 7.0.3:** Run website accessibility testing (WAVE, screen reader, keyboard navigation)
- **Story 7.0.4:** Run website performance testing (PageSpeed Insights)
- **Story 7.0.5:** Cross-browser testing (Chrome, Firefox, Safari, Edge - desktop and mobile)
- **Story 7.5.1:** User testing includes video viewing experience (clarity, pacing, engagement)
- **Story 7.5.2:** Collect feedback on format preference (video vs. written vs. both)

**Existing Stories:** Modify to include video/website context where relevant

### NEW EPIC: Epic 8 - Post-Launch Monitoring & Iteration

**Goal:** Monitor workshop usage, collect feedback, and make iterative improvements post-launch.

**New Stories:**
- **Story 8.1:** Set up Google Analytics on website (track page views, chapter completion, bounce rate)
- **Story 8.2:** Monitor YouTube analytics (views, watch time, engagement, drop-off points)
- **Story 8.3:** Create feedback form on website (embedded Google Form or Netlify form)
- **Story 8.4:** Review feedback monthly and prioritize improvements
- **Story 8.5:** Update content based on feedback (fix errors, add clarifications, update for engine changes)
- **Story 8.6:** Publish content updates via GitHub releases (version increments)

**Priority:** Post-launch (Week 6+), ongoing maintenance

---

## 7. Success Metrics to Add

### Video-Specific Metrics

**New Metrics to Track:**

| Metric | Target | Measurement | Success Criteria |
|--------|--------|-------------|------------------|
| **Video Completion Rate** | ≥70% | YouTube Analytics (average view duration) | Pass if ≥70% of viewers watch to end |
| **Video Engagement** | ≥80% likes | YouTube likes/(likes+dislikes) ratio | Pass if positive sentiment |
| **Caption Accuracy** | 100% | Manual review of all captions | Pass if no technical term errors |
| **Video Load Time** | <3 seconds | Website performance testing | Pass if YouTube embed loads quickly |
| **Thumbnail Click-Through Rate** | ≥5% | YouTube Analytics (impressions vs. clicks) | Pass if thumbnails are compelling |

### Website-Specific Metrics

**New Metrics to Track:**

| Metric | Target | Measurement | Success Criteria |
|--------|--------|-------------|------------------|
| **Website Performance** | PageSpeed ≥90 | PageSpeed Insights (mobile & desktop) | Pass if ≥90 for both |
| **Accessibility** | 0 critical errors | WAVE accessibility checker | Pass if 0 errors |
| **Mobile Responsiveness** | 100% functional | Manual testing on 3 screen sizes | Pass if all pages work on mobile |
| **Chapter Page Views** | ≥100 views per chapter | Google Analytics (first 30 days) | Success if students are accessing |
| **Download Rate** | ≥50% of visitors | Track template downloads vs. page views | Success if students use templates |

### Multi-Format Metrics

**New Metrics to Track:**

| Metric | Target | Measurement | Success Criteria |
|--------|--------|-------------|------------------|
| **Format Preference** | Data collection | User survey: "Which format did you prefer?" | Informational (no pass/fail) |
| **Format Switching** | ≥30% use both | User survey: "Did you use both video and written?" | Success if 30%+ use both (validates multi-format) |
| **Content Consistency** | 100% | Peer review: Terminology, examples identical | Pass if no inconsistencies |
| **Cross-Format Navigation** | 100% links work | Manual testing of all cross-format links | Pass if all links functional |

---

## 8. Testing Requirements Updates

### Video Testing Protocol

**Add to Testing Requirements:**

**Video Quality Testing (Peer Review):**
1. **Technical Quality:**
   - [ ] Audio is clear (no hum, echo, background noise)
   - [ ] Video is 1080p, not blurry or pixelated
   - [ ] Screen recordings are readable (text not too small)
   - [ ] Transitions are smooth (no jarring cuts)
   - [ ] Audio levels are balanced (voice, music, system sounds)

2. **Content Quality:**
   - [ ] Content matches approved script
   - [ ] All learning goals are addressed
   - [ ] Demonstrations are clear and easy to follow
   - [ ] Pacing is appropriate (not too fast or slow)
   - [ ] Length is within target range (±2 minutes acceptable)

3. **Engagement:**
   - [ ] Opening hook is engaging (first 10 seconds)
   - [ ] Voiceover is energetic but natural (not monotone)
   - [ ] Includes encouragement and reassurance
   - [ ] Key takeaways are summarized at end

4. **Accessibility:**
   - [ ] Captions are accurate (technical terms spelled correctly)
   - [ ] Actions are narrated aloud (not just shown silently)
   - [ ] High contrast for on-screen text

**Video User Testing:**
- Testers watch videos and provide feedback:
  - "Was the video clear and easy to follow?" (Yes/No + explanation)
  - "Was the pacing too fast, too slow, or just right?"
  - "Did you watch the full video or skip sections?" (track drop-off points)
  - "Would you prefer longer videos with more detail, or shorter videos with links to written docs?"

### Website Testing Protocol

**Add to Testing Requirements:**

**Website Functionality Testing:**
1. **Cross-Browser Testing:**
   - Test on Chrome, Firefox, Safari, Edge (desktop)
   - Test on Chrome Mobile, Safari Mobile (iOS/Android)
   - Verify: Layout consistent, video embeds work, navigation functional

2. **Responsive Design Testing:**
   - Test on 3 screen sizes:
     - Desktop: 1920x1080
     - Tablet: 768x1024 (iPad portrait)
     - Mobile: 375x667 (iPhone SE)
   - Verify: Text readable, buttons clickable, video embeds responsive

3. **Accessibility Testing:**
   - Run WAVE accessibility checker (aim for 0 critical errors)
   - Test keyboard navigation (Tab through all links, Enter to activate)
   - Test with screen reader (NVDA on Windows or VoiceOver on macOS)
   - Verify: Headings logical, alt text descriptive, skip link present

4. **Performance Testing:**
   - Run PageSpeed Insights for homepage and Chapter 1 page
   - Verify: Mobile score ≥90, Desktop score ≥90
   - If below target: Optimize images, minify CSS/JS, lazy-load videos

5. **Link Testing:**
   - Use broken link checker tool (e.g., Dead Link Checker browser extension)
   - Manually test all download links (templates, code samples)
   - Verify: All links resolve correctly, downloads work

**Website User Testing:**
- Testers use website and provide feedback:
  - "Was the website easy to navigate?" (Yes/No + explanation)
  - "Were you able to find templates and code samples easily?"
  - "Did the video embeds work on your device?"
  - "Was the website readable on mobile?"
  - "Any bugs or broken links?"

---

## 9. Timeline Implications

### Updated 6-Week Timeline

**Original Timeline:** Focused on PDF content creation (Weeks 2-6: Writing, review, testing, finalization)

**Updated Timeline (Accommodates Video + Website + Docs):**

**Week 1: Planning & Infrastructure Setup** (NEW)
- Set up GitHub repo, Astro website, YouTube channel
- Configure Google Drive, Trello board
- Design branding assets (logo, thumbnail template, color palette)
- **NEW EFFORT:** +10 hours (infrastructure setup)

**Week 2: Content Creation - Chapters 1-2**
- **Video:** Write scripts (Ch. 1-2), peer review, record Ch. 1
- **Written:** Draft Markdown docs (Ch. 1-2) adapted from scripts
- **Templates:** Create game concept, GDD templates
- **NEW EFFORT:** +15 hours (video production vs. writing alone)

**Week 3: Content Creation - Chapters 3-4**
- **Video:** Write scripts (Ch. 3-4), edit Ch. 1, record Ch. 2-3
- **Written:** Draft Markdown docs (Ch. 3-4)
- **Website:** Build chapter pages, embed Ch. 1 video
- **Code Samples:** Create Godot/Unity/GameMaker samples
- **NEW EFFORT:** +20 hours (video editing + website dev + code samples)

**Week 4: Content Creation - Chapter 5 & Website Development**
- **Video:** Write script (Ch. 5), edit Ch. 2-3, record Ch. 4-5
- **Written:** Draft Markdown docs (Ch. 5)
- **Website:** Complete all chapter pages, resources page, homepage
- **Templates:** Finalize all templates (both formats)
- **NEW EFFORT:** +15 hours (website completion + final videos)

**Week 5: Testing & Revisions**
- **Internal:** Peer review all videos, docs, website
- **External:** User testing (2-3 testers) - videos + website + docs
- **Editing:** Edit Ch. 4-5 videos, upload all to YouTube
- **Revisions:** Incorporate tester feedback
- **NEW EFFORT:** +10 hours (video/website testing vs. docs alone)

**Week 6: Finalization & Presentation**
- Final QA: All checklists (video, website, docs, accessibility)
- Deploy website to production
- Publish all videos, embed on website
- Presentation prep and delivery
- **SAME EFFORT:** Finalization workload similar to original plan

**Total New Effort:** ~70 additional hours across team (distributed over 4 members = ~17.5 hours/person)

**Mitigation Strategies:**
1. **Parallelization:** Video production (Gabe) + Markdown docs (Aaron) + Website dev (Aaron) happen simultaneously
2. **Adaptation:** Written docs adapted from video scripts (not written from scratch)
3. **Tool Efficiency:** Use OBS Studio (simple recording), DaVinci Resolve (powerful free editing), Astro (fast static site generation)
4. **Scope Management:** Stick to MVP (no advanced website features, basic editing for videos)

**Feasibility Assessment:**
- **Tight but Achievable:** Requires consistent effort (10-15 hours/week per person)
- **Critical Dependencies:** Week 1 setup must complete on time (foundation for rest of project)
- **Risk:** If video production takes longer than expected, may need to simplify editing or reduce video length targets

---

## 10. Priority Matrix

### Requirement Priority Levels

| Priority | Definition | Action |
|----------|------------|--------|
| **P0 (Critical)** | Must have for MVP to function | Implement immediately (Week 1-2) |
| **P1 (High)** | Core functionality, MVP incomplete without | Implement in main timeline (Week 2-5) |
| **P2 (Medium)** | Important but not blocking | Implement if time allows (Week 5-6) |
| **P3 (Low/Future)** | Nice-to-have, defer to post-launch | Defer to Phase 2 |

### Prioritized Requirements

**P0 (Critical - Must Have):**
- [ ] FR-V1: Video Chapter Format (basic videos without excessive polish)
- [ ] FR-W1: Website Structure (basic homepage, chapter pages, resources page)
- [ ] FR-W2: Video Player Integration (YouTube embeds on chapter pages)
- [ ] FR-G1: Repository Structure (organized GitHub repo)
- [ ] FR-M1: Content Relationship Documentation (consistency between formats)
- [ ] Infrastructure Setup (GitHub, Astro website, YouTube channel)

**P1 (High - Core Functionality):**
- [ ] FR-V2: Video Production Quality Standards (professional videos)
- [ ] FR-V3: Video Script Documentation (approved scripts before recording)
- [ ] FR-V4: Video Captions & Accessibility (accurate captions)
- [ ] FR-W3: Multi-Format Content Toggle (easy access to video and written formats)
- [ ] FR-W4: Navigation & Discoverability (chapter-to-chapter navigation)
- [ ] FR-W5: Downloadable Resources Access (template/code sample downloads)
- [ ] FR-W6: Website Accessibility (WCAG AA compliance)
- [ ] FR-M2: Branding & Visual Consistency (consistent colors, fonts, icons)
- [ ] FR-G2: Repository Documentation (README, CONTRIBUTING, LICENSE)
- [ ] All video/website testing protocols

**P2 (Medium - Important Enhancement):**
- [ ] FR-V5: Video Thumbnails (custom thumbnails, may use simpler design if time-constrained)
- [ ] FR-V6: YouTube Channel Organization (playlists, optimized descriptions)
- [ ] FR-W7: Website Hosting & Deployment (auto-deploy, can be manual if needed)
- [ ] FR-M3: Cross-Format Navigation (links between video and written, nice-to-have)
- [ ] FR-G3: Version Control & Releases (structured Git workflow, may simplify for MVP)
- [ ] Quick reference sheet (1-2 pages, can be text-only if time-constrained)

**P3 (Low - Future Enhancement):**
- [ ] Video transcripts (text version of video narration)
- [ ] Google Analytics setup (track usage post-launch)
- [ ] Feedback form on website (can collect feedback via survey tools initially)
- [ ] Advanced YouTube optimization (SEO, end screens with annotations)
- [ ] Printable PDF version of workshop (compiled Markdown)
- [ ] Post-Launch Monitoring & Iteration (Epic 8 - ongoing)

---

## Recommendations for PRD Update Process

### 1. Immediate Actions (This Week)

**John (PM) Should:**
1. Review this recommendations document with team (Anthony, Gabe, Aaron, Zayda)
2. Prioritize which requirements to incorporate (use Priority Matrix)
3. Update PRD v1.0 to v2.0 with new/modified requirements
4. Redistribute updated PRD to team and agents (UX Expert, Dev Agent)

**Team Should:**
1. Review priority matrix and confirm feasibility within 6-week timeline
2. Identify any additional requirements or concerns
3. Assign ownership for new epics/stories (Epic 0, Epic 8, updated Epics 1-7)
4. Agree on effort estimates for video production, website dev, docs

### 2. PRD v2.0 Structure Recommendation

**Suggested Sections to Add:**
1. **Section: Video Production Requirements** (FR-V1 through FR-V6)
2. **Section: Website Development Requirements** (FR-W1 through FR-W7)
3. **Section: Multi-Format Content Requirements** (FR-M1 through FR-M3)
4. **Section: GitHub Repository Requirements** (FR-G1 through FR-G3)
5. **Updated Section: Technical Assumptions** (dual-system: Google Drive + GitHub)
6. **Updated Section: UI Design Goals** (multi-format learning experience)
7. **Updated Section: Epic List** (add Epic 0, modify Epics 1-7, add Epic 8)
8. **Updated Section: Success Metrics** (video, website, multi-format metrics)

**Sections to Modify:**
- FR1 (Workshop Structure): Add multi-format clarification
- FR2 (Chapter Components): Split into FR2a (video) and FR2b (written)
- FR8 (Deliverables): Replace with new deliverable package (videos, website, GitHub)
- FR11 (Formatting Standards): Expand with branding standards

### 3. Timeline Adjustment Recommendations

**Option 1: Maintain 6-Week Timeline (Tight Schedule)**
- Pros: Meets original deadline
- Cons: Requires consistent 10-15 hours/week per person, risk of burnout
- Mitigation: Aggressive parallelization, simplified video editing, stick to MVP scope

**Option 2: Extend to 7-Week Timeline (Recommended)**
- Pros: More realistic, reduces risk, allows for buffer
- Cons: Pushes Business 2200 presentation back 1 week (verify if acceptable)
- Adjustment: Add 1 week between Week 4 and 5 for video production catch-up

**Option 3: Reduce Scope (If Timeline Must Stay 6 Weeks)**
- Reduce video length targets (8-12 min instead of 10-25 min)
- Simplify website (basic HTML/CSS instead of Astro, or use template)
- Fewer code samples (Godot only, not Unity/GameMaker)
- Defer accessibility testing to post-launch

**Recommendation:** Discuss with team and instructor. If 6 weeks is firm, go with **Option 1** but implement **Option 3** mitigation (reduce scope slightly).

### 4. Next Steps After PRD Update

1. **UX Expert (Sally):** Update front-end specification to include:
   - Website page layouts (homepage, chapter pages, resources page)
   - Video player design (embed styling, controls)
   - Thumbnail design mockups
   - Responsive design breakpoints

2. **Architect (Winston - this agent):** Architecture document is complete, ready for implementation

3. **Dev Agent (Bill - if activated):** Use updated PRD v2.0 and architecture to:
   - Implement Astro website
   - Set up CI/CD (Netlify auto-deploy)
   - Build chapter page components (video embed + Markdown rendering)

4. **Team (Week 1 Kickoff):**
   - Set up GitHub repo (use architecture Section 2.1 structure)
   - Initialize Astro project (use architecture Section 7.1 tech stack)
   - Create YouTube channel (use architecture Section 4.7 guidance)
   - Set up Google Drive folders (use architecture Section 8 asset management)
   - Create Trello board (use architecture Section 5.3 structure)

---

## Summary of Changes Needed

**Quantified Impact:**
- **New Functional Requirements:** 20+ (video production, website development, multi-format, GitHub)
- **Modified Existing Requirements:** 5 (FR1, FR2, FR8, FR11, NFR5)
- **New Epics/Stories:** 2 new epics (Epic 0, Epic 8), 50+ new stories across Epics 1-7
- **New Success Metrics:** 10+ (video, website, multi-format)
- **New Testing Requirements:** 4 categories (video testing, website testing, accessibility, performance)

**Estimated PRD Update Effort:**
- **PM Time:** 8-12 hours (rewrite sections, incorporate new requirements, review with team)
- **Team Review:** 2-3 hours (read updated PRD, provide feedback, approve)

**Critical Success Factors:**
1. **Team Buy-In:** All members understand multi-format deliverable and commit to timeline
2. **Early Infrastructure:** Week 1 setup (GitHub, website, YouTube) must complete on time
3. **Parallelization:** Video production, written docs, website dev happen simultaneously
4. **Scope Discipline:** Stick to MVP, defer Phase 2 features to post-launch

---

## Appendix: Quick Reference - Key New Requirements

**Video Production:**
- 5 videos (10-25 min each), 1080p, YouTube hosted, accurate captions
- Scripts peer-reviewed before recording
- Custom thumbnails (1280x720), consistent branding

**Website:**
- Custom website (Astro static site), Netlify hosting
- Homepage, 5 chapter pages, resources page, about page
- YouTube embeds, Markdown docs, downloadable templates/code
- WCAG AA accessible, responsive design, PageSpeed ≥90

**Multi-Format Content:**
- Video and written formats cover identical learning goals
- Consistent terminology (glossary document)
- Consistent branding (colors, fonts, icons)
- Students can choose format or use both

**GitHub Repository:**
- Organized structure: docs, templates, code-samples, website, assets
- README, CONTRIBUTING, LICENSE files
- Version control: main, develop, feature/* branches
- GitHub Releases for versioned milestones

**Testing:**
- Video testing: Technical quality, content accuracy, captions
- Website testing: Cross-browser, responsive, accessibility, performance
- Multi-format testing: Consistency, navigation, user preference

**Timeline:**
- Week 1: Infrastructure setup (NEW)
- Weeks 2-4: Video production + docs + website (INTENSIFIED)
- Week 5: Testing + revisions (EXPANDED)
- Week 6: Finalization + presentation (SAME)

---

**Document Status:** ✅ RECOMMENDATIONS COMPLETE - Ready for PM review and PRD update
**Next Steps:** John (PM) incorporates recommendations into PRD v2.0, team reviews and approves
**Prepared by:** Winston, Architect
**Date:** 2025-10-31

---

**END OF PRD UPDATE RECOMMENDATIONS**
