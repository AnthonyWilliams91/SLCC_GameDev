# PRD v2.0 - Scope & Timeline Update

**Version:** 2.0
**Date:** 2025-10-31
**Status:** APPROVED BY ANTHONY (PROJECT LEAD)
**Supersedes:** PRD v1.0 (2025-10-27)

---

## Executive Summary of Changes

### Scope Decision: **OPTION A - 3 CHAPTER MVP** ✅

**Chapters Included:**
1. **Chapter 1:** Story & Concept Development (1.5 hours)
2. **Chapter 2:** Game Mechanics & Design (1.5 hours)
3. **Chapter 3:** Development Tools & Getting Started (2 hours)

**Total Workshop Time:** 5 hours (originally 8 hours)

**Chapters Deferred to Phase 2:**
- Chapter 4: Building Your First Prototype
- Chapter 5: Playtesting & Iteration

**Rationale:** Chapters 1-3 provide complete learning foundation. Students will have concept, mechanics design, and tools setup. They can build prototypes independently using resources linked in Chapter 3.

---

## Timeline Update: **4 WEEKS** (Nov 4 - Nov 29)

**Original Timeline:** 6 weeks
**New Timeline:** 4 weeks (aggressive but achievable)

**Team Capacity:**
- 4 people × 10 hours/week × 4 weeks = **160 person-hours**
- With 3-chapter scope: ~12-15 stories × 12 hours avg = **144-180 hours** (TIGHT BUT FEASIBLE)

**Milestone Deadlines:**
- **Week 1 (Nov 4-10):** Infrastructure setup, Chapter 1 content production
- **Week 2 (Nov 11-17):** Chapter 2 content production, Website development
- **Week 3 (Nov 18-24):** Chapter 3 content production, Integration, Testing begins
- **Week 4 (Nov 25-29):** Final QA, User testing feedback incorporation, Presentation prep

**Note:** Week 4 includes Thanksgiving (Nov 28) - plan accordingly for reduced availability.

---

## Tech Stack Update: **Next.js + Vercel + Supabase**

**Architect's Original Recommendation:** Astro + Netlify
**Anthony's Decision:** React + Next.js + Vercel + Supabase ✅

**Rationale:** Anthony has experience with Next.js stack, will lead both web and video production.

### Updated Technology Stack

#### Frontend & Website
- **Framework:** Next.js 14 (App Router) + React 18
- **Styling:** Tailwind CSS (rapid development, responsive)
- **Deployment:** Vercel (free tier, auto-deploy from GitHub)
- **Video Hosting:** YouTube embeds (free, reliable, accessible)

#### Backend & Database
- **Database:** Supabase (PostgreSQL, free tier)
- **Purpose:** User progress tracking (optional), comments/feedback, analytics
- **Authentication:** Supabase Auth (optional - if user accounts desired)

#### Development Tools
- **Version Control:** Git + GitHub (public repository)
- **Package Manager:** npm or pnpm
- **Code Editor:** VS Code
- **Video Production:** OBS Studio (recording), DaVinci Resolve (editing)
- **Collaboration:** Google Drive (drafts), Trello (tasks), Discord (comms)

#### Hosting & Domain
- **Hosting:** Vercel free tier (unlimited bandwidth, auto HTTPS)
- **Domain:** vercel.app subdomain (free) or custom domain (optional, ~$12/year)
- **CDN:** Vercel Edge Network (automatic, global)

---

## Updated Team Roles

**Anthony (Project Lead):**
- Web development (Next.js, React, Tailwind, Supabase integration)
- Video production (recording, editing, YouTube management)
- Overall coordination and final decisions

**Gabe, Aaron, Zayda (Content Team):**
- Written documentation (Markdown, Google Docs)
- Downloadable templates (game concept doc, GDD, etc.)
- Testing coordination (peer review, external user testing)
- Visual assets (diagrams, screenshots, examples)

**Role Flexibility:** Team can swap tasks as needed based on capacity and progress.

---

## Updated Epic Structure (3 Chapters)

### **Epic 0: Project Setup & Infrastructure** (Week 1: Days 1-3)

**Goal:** Set up GitHub, Next.js website, YouTube channel, Google Drive, Trello board, branding

**Stories:**
- 0.1: GitHub repository setup with folder structure
- 0.2: Next.js + Tailwind project initialization on Vercel
- 0.3: Supabase project setup and database schema (if needed)
- 0.4: YouTube channel creation, branding, and playlist structure
- 0.5: Google Drive folder organization and Trello board setup
- 0.6: Branding assets (logo, color palette, video thumbnail template)

**Estimated Effort:** ~20-25 hours (Anthony leads web/YT setup, team handles Drive/Trello/branding)

---

### **Epic 1: Chapter 1 - Story & Concept Development** (Week 1: Days 4-7)

**Goal:** Complete Chapter 1 in multi-format (video + written + website integration)

**Stories:**
- 1.1: Introduction to Game Concepts and Genres
- 1.2: Brainstorming Techniques for Game Ideas
- 1.3: Defining Core Gameplay Loop
- 1.4: Basic Story Structure for Games
- 1.5: Character Development Basics + World-Building Essentials (COMBINED)
- 1.6: Main Exercise - Create One-Page Game Concept Document
- 1.7: Chapter 1 Resources and Next Steps

**Estimated Effort:** ~45-50 hours (7 stories × 7 hours avg with streamlining)

**Deliverables:**
- 7 videos (6-10 min each) uploaded to YouTube with captions
- 7 written sections in Markdown on GitHub
- Chapter 1 page on website with video embeds and written content
- Game concept document template downloadable

---

### **Epic 2: Chapter 2 - Game Mechanics & Design** (Week 2)

**Goal:** Complete Chapter 2 in multi-format (video + written + website integration)

**Stories:**
- 2.1: Core Mechanics vs. Secondary Mechanics
- 2.2: Player Agency and Decision-Making
- 2.3: Challenge, Progression, and Balancing (COMBINED from 3 original stories)
- 2.4: Feedback Loops and Player Rewards
- 2.5: Introduction to Game Design Documents (GDD)
- 2.6: Main Exercise - Design 3 Core Mechanics
- 2.7: Chapter 2 Resources and Next Steps

**Estimated Effort:** ~45-50 hours (7 stories × 7 hours avg)

**Deliverables:**
- 7 videos uploaded to YouTube with captions
- 7 written sections in Markdown on GitHub
- Chapter 2 page on website with video embeds and written content
- Simplified GDD template downloadable

---

### **Epic 3: Chapter 3 - Development Tools & Getting Started** (Week 3)

**Goal:** Complete Chapter 3 in multi-format (video + written + website integration)

**Stories:**
- 3.1: Overview of Game Engines (Godot + Unity comparison)
- 3.2: Installation and Setup Guide (Godot focus, Unity optional)
- 3.3: Interface Tour and Basic Navigation
- 3.4: Understanding Assets (Sprites, Sounds, Scripts)
- 3.5: Version Control Basics (Git/GitHub) - Optional for beginners
- 3.6: Main Exercise - Install Engine and Create First Project
- 3.7: Troubleshooting FAQ and Next Steps

**Estimated Effort:** ~45-50 hours (7 stories × 7 hours avg)

**Deliverables:**
- 7 videos uploaded to YouTube with captions
- 7 written sections in Markdown on GitHub
- Chapter 3 page on website with video embeds and written content
- Tool comparison chart and troubleshooting FAQ

---

### **Epic 4: Templates & Resources** (Ongoing, Week 1-3)

**Goal:** Create all downloadable templates and resource compilations

**Stories:**
- 4.1: Game Concept Document Template (Week 1)
- 4.2: Simplified GDD Template (Week 2)
- 4.3: Free Asset Resource List (Week 3)
- 4.4: Quick Reference Sheet (Week 3)

**Estimated Effort:** ~15-20 hours (templates created alongside chapter work)

---

### **Epic 5: Testing, QA & Finalization** (Week 3-4)

**Goal:** Peer review, user testing, feedback incorporation, final QA

**Stories:**
- 5.1: Peer Review of All Chapters (Week 3)
- 5.2: Recruit External Testers (Week 3)
- 5.3: Conduct User Testing (Week 3-4)
- 5.4: Analyze Feedback and Incorporate Changes (Week 4)
- 5.5: Final Website QA (responsiveness, accessibility, links) (Week 4)
- 5.6: Final Video QA (captions, thumbnails, descriptions) (Week 4)
- 5.7: Prepare Business 2200 Presentation (Week 4)

**Estimated Effort:** ~25-30 hours (quality and polish)

---

## Updated Requirements Summary

### Core Functional Requirements (3-Chapter Scope)

**FR1:** Workshop consists of 3 chapters (Story & Concept, Game Mechanics, Development Tools) totaling ~5 hours

**FR2:** Each chapter delivered in two formats:
- **Video:** 6-10 minute instructional videos on YouTube with captions
- **Written:** Markdown documentation on GitHub, also displayed on website

**FR3:** Website (Next.js + Vercel) includes:
- Homepage with workshop overview
- 3 chapter pages with video embeds and written content
- Resources page with downloadable templates and asset links
- Mobile-responsive, accessible (WCAG AA), fast loading

**FR4:** Downloadable templates provided:
- Game concept document template
- Simplified GDD template
- Quick reference sheet

**FR5:** GitHub repository (public) contains:
- All written documentation in Markdown
- Website source code (Next.js)
- Templates in downloadable formats
- README with setup instructions

**FR6:** YouTube channel includes:
- Organized playlists for each chapter
- Professional thumbnails and descriptions
- Accurate captions (auto-generated + manual corrections)
- Links to website and GitHub in video descriptions

**FR7:** User testing conducted with minimum 2 SLCC students:
- Both video and written formats tested
- Feedback documented and incorporated
- Testing completed by end of Week 3

**FR8:** Peer review completed for all content:
- Each chapter reviewed by at least one team member
- Quality checklist used for consistency
- Feedback incorporated before user testing

### Technical Requirements (Updated for Next.js Stack)

**NFR1 (Accessibility):**
- Videos: Accurate captions, clear audio, visual clarity
- Written docs: Proper heading structure, readable fonts, high contrast
- Website: WCAG AA compliance, keyboard navigation, screen reader compatible

**NFR2 (Performance):**
- Website loads in <3 seconds on standard broadband
- Mobile-responsive (works on phones, tablets, desktops)
- Optimized images and video embeds

**NFR3 (Version Control):**
- All code and content in GitHub with clear commit messages
- Main branch protected, feature branches for development
- GitHub Releases used for milestones (v0.1 Chapter 1, v0.2 Chapter 2, v1.0 Final)

**NFR4 (Free/Accessible Tools):**
- All student-facing tools are free (Godot primary, Unity optional)
- All development tools are free (Next.js, Vercel, Supabase free tiers)
- No paid dependencies or subscriptions

**NFR5 (Quality Standards):**
- Videos: 1080p resolution, clear audio (-16 LUFS target), professional editing
- Written docs: Grammar-checked, consistent formatting, beginner-friendly language
- Code: Clean, commented, follows Next.js best practices

---

## Capacity & Timeline Validation

### Total Estimated Effort by Epic

| Epic | Stories | Hours | Team Split |
|------|---------|-------|------------|
| Epic 0: Infrastructure | 6 | 20-25h | Anthony (web/YT) + Team (Drive/Trello/branding) |
| Epic 1: Chapter 1 | 7 | 45-50h | Anthony (video 25h) + Team (docs 20-25h) |
| Epic 2: Chapter 2 | 7 | 45-50h | Anthony (video 25h) + Team (docs 20-25h) |
| Epic 3: Chapter 3 | 7 | 45-50h | Anthony (video 25h) + Team (docs 20-25h) |
| Epic 4: Templates | 4 | 15-20h | Team (templates) |
| Epic 5: Testing/QA | 7 | 25-30h | Whole team (testing, QA, presentation) |
| **TOTAL** | **38** | **195-225h** | **Team capacity: 160h** |

### ⚠️ CAPACITY ALERT: Still Over by ~35-65 Hours

**Mitigation Strategies:**

1. **Streamline Video Production (Saves 20-30h):**
   - Record 2-3 videos per session (batch recording)
   - Simplify editing (clean cuts, minimal effects)
   - Use auto-captions with quick manual review (not full transcript correction)

2. **Parallelize Work (Saves 10-15h):**
   - Team writes docs while Anthony records videos
   - Website integration happens as content is ready (rolling deployment)
   - Templates created alongside chapters (not separate phase)

3. **Reduce Story Depth (Saves 10-15h):**
   - Combine Stories 1.5 (Character + World-Building) already done ✅
   - Combine Stories 2.3 (Challenge + Progression + Balancing) already done ✅
   - Simplify Story 3.5 (Git basics optional, not required) ✅

**With Mitigations:** ~160-180 hours → FEASIBLE for 4-week timeline with disciplined execution

---

## Week-by-Week Breakdown

### **Week 1 (Nov 4-10): Infrastructure + Chapter 1** [Target: 40 hours]

**Anthony (25h):**
- Days 1-2: GitHub repo, Next.js + Vercel setup, Supabase config (8h)
- Day 3: YouTube channel, branding, video recording setup (5h)
- Days 4-7: Record Chapter 1 videos (6-7 videos × 1.5h = 12h)

**Team (15h):**
- Days 1-3: Google Drive folders, Trello board, branding assets (6h)
- Days 4-7: Write Chapter 1 docs in parallel with Anthony's recording (9h)

**Deliverables:**
- ✅ Infrastructure operational (website live, YouTube ready, GitHub organized)
- ✅ Chapter 1 complete (videos uploaded, docs written, integrated on website)

---

### **Week 2 (Nov 11-17): Chapter 2 + Website Polish** [Target: 40 hours]

**Anthony (25h):**
- Days 1-4: Record Chapter 2 videos (6-7 videos × 1.5h = 12h)
- Days 5-7: Edit backlog videos, improve website UX (13h)

**Team (15h):**
- Days 1-4: Write Chapter 2 docs in parallel (9h)
- Days 5-7: Create GDD template, peer review Chapter 1-2 (6h)

**Deliverables:**
- ✅ Chapter 2 complete (videos, docs, website)
- ✅ GDD template available
- ✅ Chapters 1-2 peer-reviewed and polished

---

### **Week 3 (Nov 18-24): Chapter 3 + Testing** [Target: 40 hours]

**Anthony (25h):**
- Days 1-4: Record Chapter 3 videos (6-7 videos × 1.5h = 12h)
- Days 5-7: Final video edits, YouTube optimization, website polish (13h)

**Team (15h):**
- Days 1-4: Write Chapter 3 docs in parallel (9h)
- Days 5-7: Recruit testers, create testing protocols, begin user testing (6h)

**Deliverables:**
- ✅ Chapter 3 complete (videos, docs, website)
- ✅ All templates and resources finalized
- ✅ User testing begins (2 testers recruited and starting workshop)

---

### **Week 4 (Nov 25-29): QA + Presentation** [Target: 40 hours, but Thanksgiving!]

**IMPORTANT:** Thanksgiving is Nov 28 - plan for reduced availability

**Anthony (20h realistic):**
- Days 1-2: Incorporate user feedback, fix bugs (8h)
- Days 3-4: Final QA (website, videos, docs) (7h)
- Day 5: Presentation prep, rehearsal (5h)

**Team (20h realistic):**
- Days 1-2: Analyze user testing feedback, document findings (8h)
- Days 3-4: Final content QA, link checks, grammar review (7h)
- Day 5: Presentation prep, rehearsal, final polish (5h)

**Deliverables:**
- ✅ All user feedback incorporated
- ✅ Website, videos, and docs polished and final
- ✅ Business 2200 presentation ready
- ✅ Project launched and publicly accessible

---

## Success Metrics (Updated for 3 Chapters)

### Completion Metrics
- ✅ 3 chapters completed in multi-format (video + written)
- ✅ 18-21 videos uploaded to YouTube with captions
- ✅ Website deployed on Vercel with all content integrated
- ✅ GitHub repository public with documentation and templates
- ✅ Minimum 2 external users test workshop and provide feedback

### Quality Metrics
- ✅ Videos: 1080p, clear audio, professional thumbnails, accurate captions
- ✅ Written docs: Grammar-checked, beginner-friendly, properly formatted
- ✅ Website: Mobile-responsive, accessible (WCAG AA), fast loading (<3s)
- ✅ User satisfaction: 80%+ testers rate "satisfied" or "very satisfied"

### Learning Outcomes (Students completing Chapters 1-3 can:)
- ✅ Articulate a clear game concept with story elements
- ✅ Design 3 core game mechanics with rationale
- ✅ Set up a game development environment (Godot or Unity)
- ✅ Navigate basic engine interface and import assets

**Students will NOT (deferred to Phase 2):**
- ❌ Build a working prototype (Chapter 4 content)
- ❌ Conduct formal playtesting (Chapter 5 content)

**Mitigation:** Chapter 3 resources include links to free tutorials for prototype building and playtesting so students can continue learning independently.

---

## Post-MVP Roadmap (Phase 2)

After Business 2200 class completion, if desired:

**Phase 2 Features (Optional Future Work):**
- Add Chapters 4-5 in multi-format (prototype building, playtesting)
- User accounts with progress tracking (Supabase Auth)
- Interactive exercises (code sandboxes, quizzes)
- Community features (comments, student project gallery)
- Additional engine tutorials (GameMaker, Unreal, etc.)

**Potential Use Cases:**
- SLCC officially adopts as student resource
- Published as open educational resource (OER)
- Portfolio piece for team members
- Foundation for expanded workshop series or course

---

## Risk Management (4-Week Timeline)

### High Likelihood Risks

**Risk:** Video production takes longer than expected
**Mitigation:** Batch recording (2-3 videos per session), simplify editing, use auto-captions

**Risk:** Thanksgiving Week 4 reduces availability
**Mitigation:** Front-load work to Weeks 1-3, keep Week 4 for QA/polish only

**Risk:** Next.js learning curve slows Anthony
**Mitigation:** Use Next.js starter template, leverage Vercel docs, keep website simple initially

### Medium Likelihood Risks

**Risk:** External testers don't sign up or drop out
**Mitigation:** Recruit 3-4 testers (expect 1-2 to drop), offer small incentive (pizza gift card, portfolio credit)

**Risk:** Supabase integration adds complexity
**Mitigation:** Make database optional for MVP - launch without user accounts, add later if time permits

**Risk:** Team member unavailable due to coursework
**Mitigation:** Flexible role swapping, Anthony as backup for all tasks

### Contingency Plan

**If behind schedule by end of Week 2:**
- Reduce Chapter 3 to ~4-5 stories instead of 7
- Skip Supabase integration entirely (static site only)
- Simplify website design (basic styling, faster development)

**If behind schedule by end of Week 3:**
- Skip user testing or reduce to 1 tester with abbreviated feedback
- Launch with "beta" label and iterate post-class
- Focus on strong Business 2200 presentation showcasing what WAS completed

---

## Next Steps - Week 1 Action Items

### **Immediate (This Week):**

1. **Anthony:** Set up GitHub repository (use structure below)
2. **Anthony:** Initialize Next.js project with Tailwind CSS
3. **Anthony:** Deploy to Vercel (auto-deploy from GitHub main branch)
4. **Anthony:** Create YouTube channel and branding
5. **Team:** Set up Google Drive folders and Trello board
6. **Team:** Design branding assets (logo, color palette, video thumbnail template)

### **GitHub Repository Structure:**

```
/gamedevworkshop
├── README.md (project overview, setup instructions)
├── /website
│   ├── /src
│   │   ├── /app (Next.js App Router pages)
│   │   ├── /components (React components)
│   │   └── /styles (Tailwind CSS)
│   ├── /public (images, icons, assets)
│   └── package.json
├── /docs
│   ├── /chapter-1 (Markdown files for written content)
│   ├── /chapter-2
│   ├── /chapter-3
│   └── /resources
├── /templates
│   ├── game-concept-template.md
│   ├── gdd-template.md
│   └── quick-reference.pdf
└── /assets
    ├── /branding (logo, colors, fonts)
    ├── /video-assets (thumbnails, intros, outros)
    └── /diagrams (charts, flowcharts, examples)
```

### **Google Drive Structure:**

```
/Game Dev Workshop Project
├── /Video Scripts (drafts for all video narration)
├── /Raw Recordings (unedited video files)
├── /Edited Videos (final exports before YouTube upload)
├── /Written Drafts (Google Docs before converting to Markdown)
├── /Templates (editable versions before GitHub upload)
├── /Meeting Notes (weekly check-ins, decisions)
└── /Testing (user feedback, survey responses)
```

### **Trello Board Columns:**

- **Backlog** (stories not yet started)
- **In Progress** (actively being worked on)
- **Review** (peer review needed)
- **Testing** (user testing needed)
- **Done** (completed and integrated)

---

## Summary

**Scope:** 3 chapters (Story & Concept, Game Mechanics, Development Tools)
**Timeline:** 4 weeks (Nov 4 - Nov 29)
**Tech Stack:** Next.js + React + Tailwind + Vercel + Supabase + YouTube
**Roles:** Anthony (web + video lead), Team (docs + templates)
**Capacity:** 160 hours (feasible with streamlining and parallelization)
**Success Criteria:** 18-21 videos, complete website, 2+ user testers, strong presentation

**Status:** APPROVED - Ready to begin Week 1 infrastructure setup

---

**Document Status:** ✅ FINAL - Approved by Anthony (Project Lead)
**Next Action:** Begin Week 1 tasks immediately
**Next Update:** After Week 1 retrospective (adjust plan based on actual velocity)
