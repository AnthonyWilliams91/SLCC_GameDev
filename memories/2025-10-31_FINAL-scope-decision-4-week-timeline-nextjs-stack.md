# FINAL Session Memory: Scope Decision, 4-Week Timeline, Next.js Stack

**Date:** 2025-10-31
**Session Type:** Critical Decisions + PRD v2.0 Update
**Decision Maker:** Anthony (project lead)
**Status:** APPROVED - Ready for Week 1 execution

---

## FINAL DECISIONS CONFIRMED

### 1. Scope: **OPTION A - 3 CHAPTER MVP** ✅

**Chapters Included:**
- Chapter 1: Story & Concept Development (1.5 hours)
- Chapter 2: Game Mechanics & Design (1.5 hours)
- Chapter 3: Development Tools & Getting Started (2 hours)

**Chapters Deferred to Phase 2:**
- Chapter 4: Building Your First Prototype
- Chapter 5: Playtesting & Iteration

**Rationale:** Chapters 1-3 provide complete learning foundation. Students will have concept, mechanics, and tools. Can build prototypes independently using linked resources.

---

### 2. Timeline: **4 WEEKS (Nov 4-29)** ✅

**Original:** 6 weeks
**New:** 4 weeks (aggressive but achievable with Anthony's tech experience)

**Team Capacity:**
- 4 people × 10 hours/week × 4 weeks = **160 person-hours**
- With streamlining: ~160-180 hours needed → TIGHT BUT FEASIBLE

**Key Constraint:** Week 4 includes Thanksgiving (Nov 28) - front-load work to Weeks 1-3

---

### 3. Tech Stack: **Next.js + Vercel + Supabase** ✅

**Changed from Architect's Recommendation:**
- ~~Astro + Netlify~~ (Winston's original)
- **Next.js 14 + React 18 + Tailwind CSS + Vercel + Supabase** (Anthony's decision)

**Rationale:** Anthony has experience with Next.js stack and will lead both web and video production.

**Full Stack:**
- Frontend: Next.js 14 (App Router) + React 18 + Tailwind CSS
- Backend: Supabase (PostgreSQL, optional for MVP)
- Hosting: Vercel (free tier, auto-deploy from GitHub)
- Video: YouTube embeds
- Version Control: Git + GitHub (public repository)

---

### 4. Team Roles ✅

**Anthony (Project Lead):**
- Web development (Next.js, React, Tailwind, Supabase)
- Video production (recording, editing, YouTube management)
- Overall coordination and final decision authority

**Gabe, Aaron, Zayda (Content Team):**
- Written documentation (Markdown, Google Docs)
- Downloadable templates (game concept doc, GDD, etc.)
- Testing coordination (peer review, user testing)
- Visual assets (diagrams, screenshots, examples)

**Flexible Role Swapping:** Team can adjust based on capacity and progress

---

### 5. Engine Recommendations (from original roadmap) ✅

**Primary:** Godot (accessibility focus - beginner-friendly, free, open-source)
**Secondary:** Unity (for students who want to push boundaries - industry-standard)

**Note:** GameMaker deferred to reduce scope complexity

---

## Updated Epic Structure (3 Chapters, 38 Stories)

| Epic | Stories | Estimated Hours |
|------|---------|-----------------|
| **Epic 0:** Infrastructure Setup | 6 | 20-25h |
| **Epic 1:** Chapter 1 (Story & Concept) | 7 | 45-50h |
| **Epic 2:** Chapter 2 (Game Mechanics) | 7 | 45-50h |
| **Epic 3:** Chapter 3 (Dev Tools) | 7 | 45-50h |
| **Epic 4:** Templates & Resources | 4 | 15-20h |
| **Epic 5:** Testing, QA, Finalization | 7 | 25-30h |
| **TOTAL** | **38** | **195-225h** |

**With Streamlining Mitigations:** ~160-180h (FEASIBLE)

---

## Week-by-Week Timeline

### **Week 1 (Nov 4-10): Infrastructure + Chapter 1**
- Days 1-2: GitHub repo, Next.js + Vercel setup, Supabase, YouTube channel, branding
- Day 3: YouTube channel finalization, video recording setup test
- Days 4-7: Record and edit Chapter 1 videos (7 videos), write Chapter 1 docs
- **Deliverable:** Website live, Chapter 1 complete (video + written + integrated)

### **Week 2 (Nov 11-17): Chapter 2 + Website Polish**
- Days 1-4: Record Chapter 2 videos, write Chapter 2 docs in parallel
- Days 5-7: Edit videos, improve website UX, create GDD template, peer review
- **Deliverable:** Chapter 2 complete, Chapters 1-2 peer-reviewed and polished

### **Week 3 (Nov 18-24): Chapter 3 + Testing**
- Days 1-4: Record Chapter 3 videos, write Chapter 3 docs in parallel
- Days 5-7: Final video edits, website polish, recruit testers, begin user testing
- **Deliverable:** Chapter 3 complete, user testing begins (2 testers)

### **Week 4 (Nov 25-29): QA + Presentation** ⚠️ Thanksgiving Week
- Days 1-2: Incorporate user feedback, fix bugs
- Days 3-4: Final QA (website, videos, docs)
- Day 5: Presentation prep, rehearsal, final polish
- **Deliverable:** Project complete and launched, Business 2200 presentation ready

---

## Success Criteria

**Completion:**
- ✅ 3 chapters in multi-format (video + written + website)
- ✅ 18-21 videos on YouTube with captions
- ✅ Website deployed on Vercel with all content
- ✅ GitHub repository public with docs and templates
- ✅ Minimum 2 external users test and provide feedback

**Quality:**
- ✅ Videos: 1080p, clear audio, professional thumbnails, accurate captions
- ✅ Written docs: Grammar-checked, beginner-friendly, properly formatted
- ✅ Website: Mobile-responsive, accessible (WCAG AA), fast (<3s load)
- ✅ User satisfaction: 80%+ testers "satisfied" or "very satisfied"

**Learning Outcomes (Students completing Chapters 1-3):**
- ✅ Articulate game concept with story elements
- ✅ Design 3 core game mechanics with rationale
- ✅ Set up game development environment (Godot or Unity)
- ✅ Navigate basic engine interface and import assets

**Deferred Outcomes (Chapters 4-5):**
- ❌ Build working prototype (students can do independently with Chapter 3 resources)
- ❌ Conduct formal playtesting (students can research independently)

---

## Capacity Management & Mitigations

### Estimated Hours: 195-225h vs. Capacity: 160h

**Mitigation Strategies (Saves 35-65h):**

1. **Streamline Video Production (20-30h saved):**
   - Batch record 2-3 videos per session
   - Simplify editing (clean cuts, minimal effects)
   - Use auto-captions with quick manual review

2. **Parallelize Work (10-15h saved):**
   - Team writes docs while Anthony records videos
   - Website integration happens as content is ready (rolling deployment)
   - Templates created alongside chapters (not separate phase)

3. **Reduce Story Depth (10-15h saved):**
   - Story 1.5: Combined Character + World-Building (was 2 stories)
   - Story 2.3: Combined Challenge + Progression + Balancing (was 3 stories)
   - Story 3.5: Git basics optional (not required for beginners)

**Result:** ~160-180h → FEASIBLE with disciplined execution

---

## Risk Management

### High Risks
- **Video production slower than expected:** Batch recording, simplify editing
- **Thanksgiving reduces Week 4 capacity:** Front-load work to Weeks 1-3

### Medium Risks
- **Next.js learning curve:** Use starter template, keep website simple initially
- **Testers don't sign up:** Recruit 3-4 testers (expect 1-2 to drop), offer incentive

### Contingency Plan
**If behind by end of Week 2:**
- Reduce Chapter 3 to 4-5 stories instead of 7
- Skip Supabase integration (static site only)
- Simplify website design

---

## Documents Created This Session

1. **PRD v2.0 Scope & Timeline Update:** `/docs/planning/prd-v2-scope-and-timeline-update.md`
   - 3-chapter scope confirmed
   - 4-week timeline breakdown
   - Next.js tech stack specifications
   - Updated epics and requirements

2. **Week 1 Action Plan:** `/docs/planning/week-1-action-plan.md`
   - Day-by-day tasks for Week 1
   - Infrastructure setup checklist
   - Chapter 1 production workflow
   - Deliverables and retrospective format

3. **Architecture Document (from parallel agent):** `/docs/planning/architecture.md`
   - Comprehensive 32,000-word architecture
   - Original Astro recommendation (now updated to Next.js)
   - Video production standards
   - Collaboration workflows

4. **PRD Update Recommendations (from parallel agent):** `/docs/planning/prd-update-recommendations.md`
   - New functional requirements for multi-format
   - Epic restructure analysis
   - Timeline impact assessment

5. **First User Story (from parallel agent):** `/docs/stories/epic-1.1-intro-game-concepts.md`
   - Multi-format acceptance criteria example
   - Task breakdown template
   - Definition of Done

6. **Story Template (from parallel agent):** `/docs/planning/story-template.md`
   - Reusable template for all 38 stories
   - Multi-format structure (video + written + website)

7. **Epic Restructure Recommendations (from parallel agent):** `/docs/planning/epic-restructure-recommendations.md`
   - Capacity analysis (4x overrun identification)
   - Scope reduction options (led to Option A decision)

---

## Immediate Next Steps (Week 1 Starts Nov 4)

### Anthony's Tasks (Days 1-2):
1. Create GitHub repository: `gamedevworkshop`
2. Initialize Next.js 14 project with Tailwind CSS
3. Deploy to Vercel with auto-deploy from GitHub
4. Set up Supabase project (optional - can skip for MVP)
5. Create YouTube channel: "SLCC Game Dev Workshop"

### Team's Tasks (Days 1-2):
1. Set up Google Drive shared folder with subfolders
2. Create Trello board with Epic 0-5 cards
3. Design branding assets (logo, color palette, thumbnail template)
4. Begin drafting Chapter 1 video scripts

### Everyone's Tasks (Day 3):
1. Anthony: YouTube channel finalization + video recording setup test
2. Team: Continue script drafting for Chapter 1 (stories 1.1-1.7)

### Everyone's Tasks (Days 4-7):
1. Anthony: Record all Chapter 1 videos (7 videos, 1-1.5h each)
2. Team: Write Chapter 1 Markdown docs in parallel
3. Anthony: Edit videos and upload to YouTube
4. Team: Create game concept template
5. Everyone: Integrate Chapter 1 content into website

---

## Questions Resolved

✅ **Scope:** 3 chapters (Option A)
✅ **Timeline:** 4 weeks
✅ **Tech Stack:** Next.js + Vercel + Supabase
✅ **Roles:** Anthony (web + video lead), Team (docs + templates)
✅ **Engine Recommendations:** Godot (primary), Unity (secondary)
✅ **Testing Access:** SLCC student clubs confirmed

---

## Critical Success Factors

1. **Week 1 infrastructure setup** completed by Day 3 (avoid rework)
2. **Batch video recording** (2-3 per session) for efficiency
3. **Parallel work streams** (Anthony records while team writes)
4. **Front-load work to Weeks 1-3** (Thanksgiving in Week 4)
5. **Regular check-ins** (daily async updates, weekly sync meetings)

---

## Post-MVP Vision (Phase 2 - After Business 2200)

**Optional Future Work:**
- Add Chapters 4-5 in multi-format (prototype building, playtesting)
- User accounts with progress tracking (Supabase Auth)
- Interactive exercises (code sandboxes, quizzes)
- Community features (comments, student project gallery)

**Potential Use Cases:**
- SLCC officially adopts as student resource
- Published as open educational resource (OER)
- Portfolio piece for team members
- Foundation for expanded workshop series

---

**Session Status:** ✅ COMPLETE - All decisions finalized, PRD v2.0 approved, Week 1 plan ready
**Next Action:** Begin Week 1 tasks immediately (Nov 4, 2025)
**Owner:** Anthony (project lead) + Full Team
**Project Deadline:** November 29, 2025 (4 weeks)
**Business 2200 Presentation:** Week of November 29, 2025
