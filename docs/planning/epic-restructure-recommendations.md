# Epic Restructure Recommendations for Multi-Format Delivery

**Document Purpose:** This document outlines recommended structural changes to the PRD epic/story organization to accommodate multi-format workshop delivery (videos + written documentation + website) instead of the originally assumed single PDF deliverable.

**Version:** 1.0
**Date:** 2025-10-31
**Created by:** Bob (Scrum Master)
**Status:** Recommendations for Team Review

---

## Executive Summary

### Original Assumption vs. Actual Deliverables

**ORIGINAL PRD ASSUMPTION:**
- Single deliverable: 5-chapter PDF workshop guide
- Text and images only (no video/multimedia)
- Self-paced reading experience
- Estimated 8 hours total (reading + exercises)

**ACTUAL DELIVERABLES (confirmed by Anthony):**
- **Multiple formats:** Video lessons + written documentation + website integration
- **Three parallel tracks:**
  1. **Videos:** Instructional content hosted on YouTube and custom website
  2. **Written Docs:** Text-based content on website + downloadable PDFs (GitHub repository)
  3. **Website:** Custom site integrating videos, written content, resources, navigation
- **Accessibility focus:** Students choose video OR written path (not both required)
- **Multi-platform:** YouTube, GitHub, custom website

### Key Implications

This format change affects:
1. **Work scope:** Video production adds 50-100% more work per story (scripting, recording, editing, captioning)
2. **Skill requirements:** Team needs video editing, voiceover, YouTube management expertise
3. **Timeline:** Video production is time-intensive; may extend development phases
4. **Testing:** Must validate BOTH video and written formats separately (double testing effort)
5. **Epic structure:** Current PRD epics assume single-format content; need restructuring
6. **Story breakdown:** Some stories should split into video vs. written tracks, others need parallel production tasks

---

## Recommended Epic Restructure

### Current PRD Epic Structure (PDF-Focused)

```
Epic 1: Chapter 1 - Story & Concept Development
  Story 1.1: Introduction to Game Concepts and Genres
  Story 1.2: Brainstorming Techniques
  Story 1.3: Core Gameplay Loop
  Story 1.4: Story Structure
  Story 1.5: Character Development
  Story 1.6: World-Building
  Story 1.7: Exercise - Create One-Page Concept Doc
  Story 1.8: Resources and Next Steps

Epic 2-5: [Similar structure for remaining chapters]

Epic 6: Templates & Resources
  Story 6.1-6.8: [Template creation, resource compilation]

Epic 7: Testing, Review & Finalization
  Story 7.1-7.12: [QA, testing, packaging]
```

### Proposed Restructured Epic Organization (Multi-Format)

```
Epic 1: Chapter 1 - Story & Concept Development (CONTENT CREATION)
  Story 1.1: Intro to Game Concepts - Video Production
  Story 1.2: Intro to Game Concepts - Written Document
  Story 1.3: Brainstorming Techniques - Video Production
  Story 1.4: Brainstorming Techniques - Written Document
  Story 1.5: Core Gameplay Loop - Video Production
  Story 1.6: Core Gameplay Loop - Written Document
  [... continue for all Chapter 1 content sections ...]

Epic 2-5: [Similar split structure for remaining chapters]

Epic 6: Templates & Resources (UNCHANGED - platform-agnostic)
  Story 6.1-6.8: [Same as PRD]

Epic 7: Website Development & Integration (NEW EPIC)
  Story 7.1: Website Architecture & Platform Setup
  Story 7.2: Homepage & Navigation Structure
  Story 7.3: Chapter Landing Pages (Template)
  Story 7.4: Video Player Integration
  Story 7.5: Downloadable Resources System
  Story 7.6: User Progress Tracking (Optional/Future)
  Story 7.7: Accessibility Compliance Testing
  Story 7.8: Cross-Device Testing (Desktop/Mobile/Tablet)

Epic 8: Video Production Infrastructure (NEW EPIC)
  Story 8.1: Video Production Standards & Workflow
  Story 8.2: YouTube Channel Setup & Branding
  Story 8.3: Video Editing Template Creation
  Story 8.4: Captioning Workflow & Standards
  Story 8.5: Visual Asset Library Development
  Story 8.6: B-Roll Footage Collection

Epic 9: Testing, Review & Finalization (EXPANDED)
  Story 9.1: Establish Peer Review Process (Video + Written)
  Story 9.2: Conduct Peer Reviews - Video Content
  Story 9.3: Conduct Peer Reviews - Written Content
  Story 9.4: Recruit External User Testers
  Story 9.5: User Testing - Video Track
  Story 9.6: User Testing - Written Track
  Story 9.7: Analyze User Feedback (Both Formats)
  Story 9.8: Incorporate Feedback & Finalize
  Story 9.9: Final Website Integration QA
  Story 9.10: YouTube Playlist Organization
  Story 9.11: GitHub Repository Organization
  Story 9.12: Prepare Business 2200 Presentation
```

---

## Alternative Approach: Hybrid Epic Structure

### Option B: Keep Content Epics Together, Add Production Epics

Instead of splitting every story into video/written, keep content epics together but add explicit production phases:

```
Epic 1: Chapter 1 - Content Development (DESIGN & SCRIPTING)
  Story 1.1: Intro to Game Concepts - Content Planning
  Story 1.2: Brainstorming Techniques - Content Planning
  Story 1.3: Core Gameplay Loop - Content Planning
  [... all Chapter 1 sections as content planning stories ...]

Epic 1B: Chapter 1 - Video Production (PRODUCTION PHASE)
  Story 1B.1: Record All Chapter 1 Videos (Batch Production)
  Story 1B.2: Edit All Chapter 1 Videos
  Story 1B.3: Add Captions to All Chapter 1 Videos
  Story 1B.4: Upload to YouTube & Website

Epic 1C: Chapter 1 - Written Documentation (PRODUCTION PHASE)
  Story 1C.1: Write All Chapter 1 Sections
  Story 1C.2: Format & Export PDFs
  Story 1C.3: Upload to GitHub & Website

Epic 1D: Chapter 1 - Website Integration (INTEGRATION PHASE)
  Story 1D.1: Create Chapter 1 Landing Page
  Story 1D.2: Integrate All Videos & Written Content
  Story 1D.3: Test Navigation & Resources

[Repeat structure for Chapters 2-5]
```

**Pros of Option B:**
- Clearer workflow phases (plan → produce video → produce written → integrate)
- Allows batch production (more efficient for video recording/editing)
- Easier to assign roles (one person handles all videos, another all written docs)
- Reduces context-switching

**Cons of Option B:**
- Longer time before completing any single section fully
- Harder to test individual sections early
- Requires more upfront content planning before production begins

---

## Recommended Approach: HYBRID with Iterative Releases

**Best of Both Worlds Strategy:**

### Phase-Based Epic Structure with Iterative Completion

```
PHASE 1: INFRASTRUCTURE & PILOTS (Week 1-2)

Epic 0: Project Setup & Infrastructure
  Story 0.1: Website Platform Selection & Setup
  Story 0.2: YouTube Channel Creation & Branding
  Story 0.3: Video Production Workflow & Standards Documentation
  Story 0.4: GitHub Repository Structure Setup
  Story 0.5: Team Skill Assessment & Role Assignment

Epic 1: Chapter 1 - Pilot Content (Full Multi-Format)
  Story 1.1: Intro to Game Concepts (Video + Written + Web) - PILOT
    - Sub-tasks: Script, record, edit, caption, write, format, integrate
    - Use as template for all future stories
  Story 1.2: Brainstorming Techniques (Video + Written + Web)
  Story 1.3: Core Gameplay Loop (Video + Written + Web)
  [Complete Chapter 1 fully before moving to Chapter 2]

---

PHASE 2: CHAPTERS 2-3 PRODUCTION (Week 3-4)

Epic 2: Chapter 2 - Game Mechanics & Design (Full Multi-Format)
  [Use established workflow from Pilot]
  Story 2.1-2.8: [All sections as Video + Written + Web stories]

Epic 3: Chapter 3 - Development Tools (Full Multi-Format)
  [Parallel production with Chapter 2 if team capacity allows]
  Story 3.1-3.8: [All sections as Video + Written + Web stories]

---

PHASE 3: CHAPTERS 4-5 PRODUCTION (Week 4-5)

Epic 4: Chapter 4 - Building Prototype (Full Multi-Format)
  [Most hands-on chapter - heavy on screen recordings]
  Story 4.1-4.10: [All sections as Video + Written + Web stories]

Epic 5: Chapter 5 - Playtesting & Iteration (Full Multi-Format)
  [Final instructional chapter]
  Story 5.1-5.9: [All sections as Video + Written + Web stories]

---

PHASE 4: SUPPORTING MATERIALS (Ongoing/Week 5)

Epic 6: Templates & Resources (Platform-Agnostic)
  Story 6.1-6.8: [Downloadable templates, resource lists, FAQs]
  [Produce in parallel with chapter production as needed]

---

PHASE 5: TESTING & FINALIZATION (Week 5-6)

Epic 7: Quality Assurance & User Testing
  Story 7.1: Peer Review - All Video Content
  Story 7.2: Peer Review - All Written Content
  Story 7.3: Peer Review - Website Navigation & Integration
  Story 7.4: External User Testing - Video Track
  Story 7.5: External User Testing - Written Track
  Story 7.6: Analyze Feedback & Prioritize Revisions
  Story 7.7: Implement Critical Revisions
  Story 7.8: Final Cross-Format Consistency Check

Epic 8: Packaging & Delivery
  Story 8.1: Final Website Deployment
  Story 8.2: YouTube Playlist Organization & Metadata
  Story 8.3: GitHub Repository Documentation (README, structure)
  Story 8.4: Downloadable Resource Packaging (ZIP files)
  Story 8.5: Create Quick Reference Guide
  Story 8.6: Prepare Business 2200 Presentation
  Story 8.7: Archive Project Files & Handoff Documentation
```

---

## Key Changes Needed to PRD

### 1. Update Epic Definitions

**CURRENT:** Each epic represents a content chapter (1:1 mapping)

**REVISED:** Each epic should explicitly state it includes:
- Video production track
- Written documentation track
- Website integration track
- Quality assurance for all formats

**Recommended Epic Goal Template:**

> **Epic X: Chapter X - [Title]**
>
> **Goal:** Deliver complete Chapter X content in all three formats (video, written, website) that [original goal from PRD]. This includes:
> - Producing 8-12 minute instructional videos for each section with full captions
> - Writing comprehensive text-based documentation (800-1000 words per section) formatted for web and PDF
> - Integrating all content into website chapter page with navigation and downloadable resources
> - Testing both video and written formats for clarity and effectiveness
>
> **Multi-Format Success Criteria:**
> - Students can learn chapter content from EITHER video OR written format
> - Both formats pass peer review and user testing
> - Website integration is accessible and functional across devices

### 2. Expand Story Acceptance Criteria

**CURRENT:** Stories have single set of acceptance criteria (text-focused)

**REVISED:** Every content story needs THREE sets of acceptance criteria:
1. Video Format Acceptance Criteria
2. Written Document Acceptance Criteria
3. Website Integration Acceptance Criteria

(See `story-template.md` for full structure)

### 3. Add New Epics to PRD

**Insert these NEW epics:**

#### Epic 0: Project Setup & Infrastructure (Week 1)
_Goal: Establish all technical platforms, workflows, and team processes before content production begins._

Stories:
- 0.1: Website platform selection, domain setup, hosting
- 0.2: YouTube channel creation, branding, playlist structure
- 0.3: GitHub repository setup with folder structure
- 0.4: Video production workflow documentation (tools, standards, templates)
- 0.5: Team skill assessment and role assignments (who handles video editing, writing, etc.)
- 0.6: Content calendar creation (mapping stories to timeline)

#### Epic 7: Website Development & Integration (Ongoing)
_Goal: Build and maintain custom website hosting all video and written content with accessible navigation._

Stories:
- 7.1: Website architecture design (page structure, navigation flow)
- 7.2: Homepage and site-wide navigation implementation
- 7.3: Chapter landing page template development
- 7.4: Video player integration and testing
- 7.5: Downloadable resources system (links to GitHub, Google Drive)
- 7.6: Search functionality (optional)
- 7.7: Accessibility compliance testing (WCAG AA)
- 7.8: Cross-device testing (desktop, tablet, mobile)
- 7.9: Performance optimization (page load times, video buffering)

#### Epic 8: Video Production Infrastructure (Week 1-2)
_Goal: Establish reusable video production assets, templates, and workflows to streamline chapter production._

Stories:
- 8.1: Define video production standards (resolution, audio quality, editing style)
- 8.2: Create video intro/outro templates (title cards, end screens)
- 8.3: Build visual asset library (B-roll footage, icons, transition effects)
- 8.4: Develop captioning workflow and quality standards
- 8.5: Set up YouTube channel branding (banner, profile, playlists)
- 8.6: Create video editing project templates (for consistency across editors)

### 4. Revise NFR2 (Non-Functional Requirements)

**CURRENT NFR2:**
> PDF deliverable shall meet accessibility standards: Screen-reader compatible, high-contrast text, readable on mobile...

**REVISED NFR2:**
> **All deliverables** (videos, written documents, website) shall meet accessibility standards:
> - **Videos:** Full closed captions (manually corrected), audio descriptions for visual-only content, high-contrast text overlays
> - **Written Documents:** Screen-reader compatible, proper heading hierarchy, alt text for images, high-contrast text (4.5:1 ratio minimum)
> - **Website:** WCAG AA compliant, keyboard navigation, skip-to-content links, captions toggle, mobile responsive design

### 5. Add New Functional Requirements

**Add these to FR section:**

**FR13: Video Content Requirements**
- Each instructional section shall have a corresponding 8-12 minute video covering the same key concepts as written content
- Videos shall include full manually-corrected closed captions
- Videos shall be hosted on YouTube and embedded on custom website
- Video quality minimum: 1080p resolution, 30fps, clear audio (no background noise)

**FR14: Written Content Requirements**
- Each instructional section shall have a corresponding written document (800-1000 words) covering the same key concepts as video content
- Written content shall be available on website and as downloadable PDF
- PDFs shall be formatted for printing with proper page breaks, headers, and page numbers

**FR15: Website Integration Requirements**
- Custom website shall host all video embeds, written content, and downloadable resources
- Website shall provide clear navigation between chapters and sections
- Website shall indicate student progress through workshop (chapter/section completion indicators)
- Website shall be responsive (functional on desktop, tablet, mobile devices)

**FR16: Multi-Format Equivalency**
- Video and written formats shall cover the same core learning objectives and key information
- Students shall be able to complete workshop using ONLY video format OR ONLY written format (both are complete learning paths)
- Exercises and templates shall be accessible from both video and written content pages

**FR17: GitHub Repository Requirements**
- All written documentation, templates, and code samples shall be version-controlled in GitHub repository
- Repository shall include README with workshop overview and navigation instructions
- Repository folder structure shall mirror website chapter organization
- Repository shall include LICENSE file (Creative Commons or similar for educational content)

### 6. Update Timeline Estimates

**CURRENT:** 6-week timeline assumes PDF-only production

**REVISED:** 6-week timeline remains but phases shift:

| Week | Original Plan (PDF) | Revised Plan (Multi-Format) |
|------|---------------------|----------------------------|
| Week 1 | Team kickoff, chapter outlines | **Infrastructure setup** (website, YouTube, workflows), pilot content (Story 1.1) |
| Week 2 | Drafting Chapters 1-2 | Complete Chapter 1 (video + written + web) |
| Week 3 | Drafting Chapters 3-4 | Complete Chapters 2-3 (video + written + web) |
| Week 4 | Drafting Chapter 5, templates | Complete Chapters 4-5 (video + written + web), templates |
| Week 5 | Peer review, user testing | User testing (both formats), incorporate feedback |
| Week 6 | Finalize PDF, prep presentation | Final QA, website deployment, GitHub documentation, presentation |

**Key Change:** Less content per week due to video production overhead, but infrastructure work in Week 1 streamlines later production.

### 7. Adjust Success Metrics

**UPDATE FR10 (User Testing):**

**CURRENT:**
> Minimum 2 external participants complete full workshop

**REVISED:**
> Minimum 4 external participants complete full workshop:
> - 2 testers using PRIMARY video format (with written content as reference)
> - 2 testers using PRIMARY written format (with videos as reference)
> - Testers alternate formats for at least one chapter to compare effectiveness
> - Post-survey assesses format preference and clarity of both

**NEW SUCCESS METRIC:**
> **Format Parity Validation:**
> - Both video and written testers achieve same learning outcomes (create working prototype)
> - Both formats receive "clear and understandable" ratings of 4/5 or higher
> - No critical information is missing from either format
> - Students report feeling confident to continue learning after using either format

---

## Impact Analysis

### Workload Impact

**Per Story Estimate Changes:**

| Task Category | Original PDF Plan | Multi-Format Plan | Increase |
|---------------|-------------------|-------------------|----------|
| Content Planning | 2-3 hours | 3-4 hours | +33% |
| Writing | 4-6 hours | 4-6 hours (written) | Same |
| Video Production | 0 hours | 8-12 hours (new) | +∞ |
| Formatting | 1-2 hours | 2-3 hours (both formats) | +50% |
| Website Integration | 0 hours | 2-3 hours (new) | +∞ |
| Peer Review | 1-2 hours | 2-4 hours (both formats) | +100% |
| **TOTAL per Story** | **8-13 hours** | **21-32 hours** | **+150-200%** |

**Project-Wide Impact:**
- Original PRD: ~40 content stories × 10 hours avg = **400 hours**
- Multi-Format: ~40 content stories × 25 hours avg = **1000 hours**
- **Additional effort:** ~600 hours (150% increase)

**Team Capacity Check:**
- 4 team members × 6 weeks × 10 hours/week = **240 person-hours available**
- Even with reduced story count, multi-format is **4x over capacity**

**CRITICAL RECOMMENDATION:**
> **SCOPE REDUCTION REQUIRED**
>
> The team CANNOT produce all 40 PRD stories in multi-format within 6 weeks. Options:
> 1. **Reduce chapter count:** Focus on Chapters 1-3 only (foundation), defer Chapters 4-5 to post-MVP
> 2. **Reduce stories per chapter:** Combine smaller sections, focus on essential content
> 3. **Single-format pilot:** Produce Chapter 1 in full multi-format, remaining chapters as written-only with video plans for future
> 4. **Extend timeline:** Request 10-12 week timeline if Business 2200 allows

### Skill Requirements Impact

**NEW SKILLS NEEDED:**

| Role | Original Skills | New Skills Required |
|------|----------------|---------------------|
| **Content Writer** | Writing, research, formatting | Same + script writing for voice delivery |
| **Video Producer** | N/A | Screen recording, voiceover, video editing, captioning, YouTube management |
| **Web Developer** | Basic PDF formatting | HTML/CSS, CMS (WordPress/etc.), responsive design, video embedding |
| **Designer** | Diagrams, charts | Same + video graphics, title cards, overlays |
| **QA Tester** | Proofreading, link testing | Same + video playback testing, caption accuracy, cross-device testing |

**Team Skill Audit Needed:**
- Does anyone have video editing experience? (Tool: DaVinci Resolve, iMovie, Premiere Pro)
- Does anyone have web development experience? (HTML/CSS or WordPress)
- Does anyone have voiceover/audio recording experience?
- If no: Training time must be added to Week 1 infrastructure phase

### Budget Impact (Still $0)

**GOOD NEWS:** All required tools remain free/open-source:
- **Video editing:** DaVinci Resolve (free), iMovie (Mac), OpenShot (free)
- **Screen recording:** OBS Studio (free), QuickTime (Mac), ShareX (Windows)
- **Audio recording:** Audacity (free), built-in mic (quality sufficient for educational content)
- **Video hosting:** YouTube (free, unlimited uploads)
- **Website hosting:** GitHub Pages (free), Netlify (free tier), or SLCC hosting (if available)
- **Web development:** WordPress.com (free tier), or custom HTML/CSS (free)

**CONSTRAINT:** No budget for stock footage, so B-roll must be Creative Commons or team-created.

---

## Recommendations Summary

### Immediate Actions (Week 1)

1. **TEAM MEETING:** Review this document with Anthony, Gabe, Aaron, Zayda
   - Confirm deliverable formats (video + written + website)
   - Discuss scope reduction options (see Workload Impact section)
   - Assess team skills for video production and web development
   - Decide on revised epic structure (recommend Hybrid Iterative approach)

2. **SCOPE DECISION:** Choose one of these options:
   - **Option A:** Full multi-format for Chapters 1-3 only (defer 4-5)
   - **Option B:** Chapter 1 as multi-format pilot, Chapters 2-5 as written-only with video plans
   - **Option C:** Request timeline extension to 10-12 weeks for full multi-format
   - **Option D:** Simplify content (fewer stories per chapter) to fit multi-format in 6 weeks

3. **UPDATE PRD:**
   - Add Epics 0, 7, 8 (Infrastructure, Website, Video Production)
   - Revise all content epic descriptions to include multi-format requirements
   - Update FR2, add FR13-FR17 (video, written, website, multi-format requirements)
   - Adjust timeline and success metrics
   - Add skill requirements and role definitions

4. **ASSIGN ROLES:**
   - **Video Lead:** Who will handle video editing and YouTube management?
   - **Web Lead:** Who will build/maintain website?
   - **Content Leads:** Who will write scripts and documents for each chapter?
   - **QA Lead:** Who will coordinate peer reviews and user testing?

5. **SET UP INFRASTRUCTURE (Week 1 Priority):**
   - [ ] Choose and configure website platform
   - [ ] Create YouTube channel (team account or personal?)
   - [ ] Set up GitHub repository with folder structure
   - [ ] Document video production workflow
   - [ ] Create video editing template (intro/outro)
   - [ ] Create website chapter page template
   - [ ] Test full workflow with Story 1.1 (Pilot)

### PRD Changes Priority

**HIGH PRIORITY (Must Do Before Starting Content):**
1. Add Epic 0 (Infrastructure Setup) - defines platforms and workflows
2. Update all epic descriptions to include multi-format requirements
3. Add FR13-FR17 (video, written, website requirements)
4. Revise timeline to reflect Week 1 infrastructure phase
5. Update user testing requirements (FR10) to test both formats

**MEDIUM PRIORITY (Can Do Alongside Content Production):**
1. Add Epic 7 (Website Development) - stories can run parallel to content
2. Add Epic 8 (Video Production Infrastructure) - streamlines later production
3. Revise NFR2 (accessibility) to cover all formats
4. Update success metrics to include format parity validation

**LOW PRIORITY (Can Defer):**
1. Detailed task breakdowns for every story (use template, fill in as you go)
2. Precise time estimates (refine after pilot story completion)
3. Specific tool selections (can decide during infrastructure setup)

---

## Conclusion

The shift from single PDF to multi-format delivery (videos + written docs + website) is a **major scope expansion** that requires:
- **2-3x more work per story** (video production adds significant effort)
- **New skills** (video editing, web development, YouTube management)
- **Infrastructure setup** (website, YouTube channel, workflows) before content production
- **Revised PRD** with new epics, requirements, and success criteria
- **Scope reduction OR timeline extension** to remain feasible within team capacity

**Recommended Path Forward:**
1. Use **Hybrid Iterative Epic Structure** (this document, Section III)
2. Complete **Epic 0 (Infrastructure)** in Week 1 before content production
3. Produce **Chapter 1 as multi-format pilot** to establish workflow and time estimates
4. **Reassess scope** after pilot completion (adjust chapter count or story count based on actual effort)
5. **Update PRD** with new epics and requirements before continuing to Chapter 2

**Critical Success Factor:** Team buy-in on scope reduction. Full 5-chapter multi-format may not be achievable in 6 weeks with 4 people. Better to deliver 3 chapters excellently than 5 chapters poorly.

---

**Next Steps:**
- [ ] Anthony reviews and approves restructure approach
- [ ] Team meeting to discuss scope and role assignments
- [ ] Update PRD with priority changes (High Priority items)
- [ ] Begin Epic 0 infrastructure setup
- [ ] Start Story 1.1 pilot production using new template

**Questions for Team:**
1. Do you have video editing experience? Web development experience?
2. What is maximum timeline flexibility (can we extend beyond 6 weeks)?
3. What is minimum acceptable scope (all 5 chapters? Or 3 chapters done well?)
4. YouTube hosting preference: Team account or personal account(s)?
5. Website platform preference: WordPress, GitHub Pages, custom HTML, or other?

---

**Document Status:** ✅ DRAFT COMPLETE - Ready for Team Review
**Created by:** Bob (Scrum Master)
**Date:** 2025-10-31
