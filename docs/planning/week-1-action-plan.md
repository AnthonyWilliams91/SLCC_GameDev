# Week 1 Action Plan (Nov 4-10)

**Goal:** Complete infrastructure setup + Chapter 1 in multi-format
**Team Capacity:** 40 hours (Anthony 25h, Team 15h)

---

## Day 1-2: Infrastructure Setup (16 hours total)

### Anthony (8 hours)

**GitHub Repository Setup (2h)**
- [ ] Create public repository: `gamedevworkshop`
- [ ] Add folder structure: `/website`, `/docs`, `/templates`, `/assets`
- [ ] Create README.md with project overview
- [ ] Add .gitignore for Next.js project
- [ ] Invite team members as collaborators

**Next.js + Vercel Setup (4h)**
- [ ] Initialize Next.js 14 project with App Router: `npx create-next-app@latest`
- [ ] Install Tailwind CSS: `npx tailwindcss init -p`
- [ ] Create basic page structure:
  - Homepage (`/app/page.tsx`)
  - Chapter pages (`/app/chapters/[slug]/page.tsx`)
  - Resources page (`/app/resources/page.tsx`)
- [ ] Connect GitHub repo to Vercel account
- [ ] Deploy initial version to Vercel (auto-deploy on push to main)
- [ ] Verify deployment works: `your-project.vercel.app`

**Supabase Setup (2h) - OPTIONAL**
- [ ] Create Supabase project (free tier)
- [ ] Design simple schema (if needed for progress tracking):
  - `users` table (id, email, name)
  - `progress` table (user_id, chapter_id, completed_at)
- [ ] Install Supabase client: `npm install @supabase/supabase-js`
- [ ] Connect Next.js to Supabase
- **NOTE:** Can skip this for MVP if time is tight - add later

### Team (8 hours)

**Google Drive Organization (2h)**
- [ ] Create shared folder: "Game Dev Workshop Project"
- [ ] Create subfolders: Video Scripts, Raw Recordings, Edited Videos, Written Drafts, Templates, Meeting Notes, Testing
- [ ] Share with all team members (edit access)
- [ ] Create README doc explaining folder structure

**Trello Board Setup (2h)**
- [ ] Create board: "Game Dev Workshop"
- [ ] Create lists: Backlog, In Progress, Review, Testing, Done
- [ ] Add Epic 0 cards (infrastructure tasks)
- [ ] Add Epic 1 cards (Chapter 1 stories)
- [ ] Assign initial tasks to team members
- [ ] Share board with all team members

**Branding Assets (4h)**
- [ ] Design logo (simple, recognizable)
- [ ] Define color palette:
  - Primary color (headings, CTAs)
  - Secondary color (accents, highlights)
  - Background colors (light, dark modes)
  - Text colors (body, headings, links)
- [ ] Choose typography:
  - Heading font (e.g., Inter, Poppins)
  - Body font (e.g., Open Sans, Roboto)
- [ ] Create video thumbnail template (1280×720 with logo, chapter number, title space)
- [ ] Document branding guidelines in `/assets/branding/brand-guidelines.md`

---

## Day 3: YouTube Channel + Recording Setup (8 hours total)

### Anthony (5 hours)

**YouTube Channel Creation (2h)**
- [ ] Create Google account: `gamedevworkshop.slcc@gmail.com` (or similar)
- [ ] Create YouTube channel: "SLCC Game Dev Workshop"
- [ ] Upload channel art (banner + profile picture using branding)
- [ ] Write channel description with links to website and GitHub
- [ ] Create playlists:
  - "Chapter 1: Story & Concept Development"
  - "Chapter 2: Game Mechanics & Design"
  - "Chapter 3: Development Tools & Getting Started"
  - "Full Workshop Playlist"
- [ ] Share account credentials securely with team (password manager or encrypted doc)

**Video Recording Setup (3h)**
- [ ] Install OBS Studio: https://obsproject.com/
- [ ] Configure OBS settings:
  - Output: 1920×1080, 30fps, MP4 format
  - Audio: USB mic or headset, -16 LUFS target (normalized)
  - Scene: Screen capture + webcam (optional) + audio
- [ ] Test recording with sample script (30 seconds)
- [ ] Verify audio quality and video clarity
- [ ] Install DaVinci Resolve: https://www.blackmagicdesign.com/products/davinciresolve
- [ ] Test basic editing workflow (import, cut, export)
- [ ] Create video intro template (5-10 seconds):
  - Logo animation or static card
  - "SLCC Game Dev Workshop - Chapter X"

### Team (3 hours)

**Chapter 1 Script Drafting Begins (3h)**
- [ ] Review PRD Epic 1 stories 1.1-1.7
- [ ] Assign stories to team members:
  - Person A: Stories 1.1-1.2
  - Person B: Stories 1.3-1.4
  - Person C: Stories 1.5-1.6
- [ ] Draft video scripts in Google Docs (Video Scripts folder):
  - Use conversational tone
  - 800-1200 words = ~6-10 minutes spoken
  - Include [VISUAL: screenshot/diagram description] cues
- [ ] Begin writing accompanying written docs in parallel

---

## Day 4-7: Chapter 1 Production (16 hours total)

### Anthony (12 hours)

**Record Chapter 1 Videos (8h)**
- [ ] Record Story 1.1: Intro to Game Concepts (1h)
- [ ] Record Story 1.2: Brainstorming Techniques (1h)
- [ ] Record Story 1.3: Core Gameplay Loop (1h)
- [ ] Record Story 1.4: Story Structure (1h)
- [ ] Record Story 1.5: Character + World-Building (1h)
- [ ] Record Story 1.6: Main Exercise - Concept Doc (1.5h)
- [ ] Record Story 1.7: Resources and Next Steps (0.5h)
- **Tips:** Batch record 2-3 videos per session, take breaks, use script but speak naturally

**Edit Chapter 1 Videos (4h)**
- [ ] Import raw recordings into DaVinci Resolve
- [ ] Basic edits: Remove mistakes, pauses, "umms"
- [ ] Add intro/outro (5-10 seconds each)
- [ ] Color correction (if needed for screen captures)
- [ ] Audio normalization (-16 LUFS)
- [ ] Export videos: 1080p MP4, H.264 codec
- **Goal:** Clean, professional videos (not Hollywood-level - don't over-polish)

### Team (4 hours)

**Write Chapter 1 Docs (3h)**
- [ ] Convert video scripts to written Markdown docs:
  - Remove conversational filler
  - Add headings (##, ###)
  - Format code snippets with ```
  - Add links to resources
- [ ] Create diagrams and visuals:
  - Genre comparison chart
  - Gameplay loop flowchart
  - Story structure diagram
- [ ] Save to `/docs/chapter-1/` in GitHub repo
- [ ] Peer review each other's writing (clarity, grammar, formatting)

**Create Game Concept Template (1h)**
- [ ] Draft game concept template in Google Docs
- [ ] Sections: Title, Genre, Core Loop, Narrative, Character, World, Audience, Inspiration
- [ ] Add instructions and example filled-out version
- [ ] Convert to Markdown: `/templates/game-concept-template.md`
- [ ] Also create downloadable .docx version: `/templates/game-concept-template.docx`

---

## Weekend Check-in (End of Week 1)

### Deliverables Checklist

**Infrastructure** ✅
- [ ] GitHub repo set up with folder structure
- [ ] Next.js website deployed on Vercel
- [ ] YouTube channel created and configured
- [ ] Google Drive folders organized
- [ ] Trello board set up with tasks
- [ ] Branding assets created (logo, colors, thumbnail template)

**Chapter 1 Content** ✅
- [ ] 7 videos recorded and edited
- [ ] 7 videos uploaded to YouTube with:
  - Thumbnails
  - Captions (auto-generated + quick review)
  - Descriptions with links
  - Added to "Chapter 1" playlist
- [ ] 7 written docs in Markdown on GitHub
- [ ] Chapter 1 page on website with video embeds and written content
- [ ] Game concept template available for download

**Team Health** ✅
- [ ] All team members contributed
- [ ] No major blockers encountered
- [ ] Timeline on track (or flagged if behind)

### Retrospective Questions

1. **What went well this week?**
2. **What slowed us down?**
3. **Are we on pace for 4-week completion?**
4. **Any adjustments needed for Week 2?**
5. **Estimated hours spent vs. planned (40h)?**

### Adjustments for Week 2

If Week 1 took longer than 40 hours:
- Simplify video editing (fewer effects, faster turnaround)
- Reduce video length (6-8 min target instead of 8-10 min)
- Parallelize more (website integration while team writes docs)

If Week 1 was faster than expected:
- Add polish time for videos and website
- Start Chapter 2 content early
- Consider adding Supabase features if skipped

---

## Quick Reference: Tools & Accounts

**GitHub:** https://github.com/your-username/gamedevworkshop
**Vercel:** https://vercel.com/dashboard (connect GitHub repo)
**Supabase:** https://app.supabase.com/ (optional for MVP)
**YouTube:** https://studio.youtube.com/ (manage videos, analytics)
**Google Drive:** https://drive.google.com/ (shared folder)
**Trello:** https://trello.com/ (task board)

**Recording Tools:**
- OBS Studio: https://obsproject.com/
- DaVinci Resolve: https://www.blackmagicdesign.com/products/davinciresolve

**Design Tools (Free):**
- Canva: https://www.canva.com/ (branding, thumbnails)
- Figma: https://www.figma.com/ (design, wireframes)
- Draw.io: https://app.diagrams.net/ (flowcharts, diagrams)

---

**Week 1 Status:** Ready to begin
**Owner:** Anthony (coordination) + Whole Team
**Start Date:** November 4, 2025
**End Date:** November 10, 2025
**Next Review:** November 10 retrospective
