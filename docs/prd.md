# Game Development Workshop - Product Requirements Document (PRD)

**Version:** 1.0
**Status:** Draft
**Last Updated:** 2025-10-27
**Product Manager:** John
**Project Team:** Aaron, Gabe, Zayda
**Course:** Business 2200, SLCC

---

## Goals and Background Context

### Goals

- Deliver a complete 5-chapter workshop guide (PDF format) that enables SLCC students to create their first game prototype in ~8 hours
- Create comprehensive downloadable templates (game concept doc, GDD, playtesting forms) that students can immediately use
- Provide curated, actionable tool recommendations and setup guides exclusively using free/accessible software
- Design hands-on exercises with clear success criteria that students can complete within chapter time estimates
- Compile resource links and troubleshooting FAQs that address common beginner obstacles
- Test materials with minimum 2 external users who successfully complete workshop and produce working prototypes
- Meet Business 2200 class deadline (Week 6) with all materials peer-reviewed and presentation-ready
- Establish reusable content structure that could support future expansion or SLCC integration

### Background Context

SLCC students interested in game development currently face fragmented learning resources that result in "tutorial hell"—consuming endless content without completing projects. Existing solutions (YouTube tutorials, semester-long courses, engine documentation) either lack structure, require significant time/financial commitment, or assume technical prerequisites that beginners don't possess.

This workshop addresses the gap by providing a time-boxed (8 hours), completion-focused learning path using exclusively free tools. By emphasizing iteration over perfection and providing structured templates, students overcome analysis paralysis and achieve a tangible outcome: a working game prototype demonstrating 2-3 core mechanics.

The Business 2200 context provides both timeline structure (6-week development cycle) and collaborative accountability (4-person team). Success validates whether this content can serve as ongoing SLCC resource or foundation for expanded workshop series.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|---------|
| 2025-10-27 | 1.0 | Initial PRD draft created from Project Brief | John (PM) |

---

## Requirements

### Functional

**FR1:** The workshop shall consist of exactly 5 chapters with the following titles and time allocations:
- Chapter 1: Story & Concept Development (1.5 hours)
- Chapter 2: Game Mechanics & Design (1.5 hours)
- Chapter 3: Development Tools & Getting Started (2 hours)
- Chapter 4: Building Your First Prototype (2.5 hours)
- Chapter 5: Playtesting & Iteration (0.5 hours)

**FR2:** Each chapter shall include the following standardized components:
- Learning goal statement (1-2 sentences)
- Instructional content sections with beginner-friendly language
- At least one hands-on exercise with clear success criteria
- Estimated completion time for each exercise
- Resource links relevant to chapter topic
- Visual aids (screenshots, diagrams, or examples) to support comprehension

**FR3:** The workshop shall provide downloadable template files in editable formats (Word .docx or Google Docs) including:
- Game concept document template (1-page format)
- Simplified Game Design Document (GDD) template
- Playtesting questionnaire template
- Feedback analysis worksheet

**FR4:** Chapter 3 shall include comprehensive tool setup guides with:
- Comparison chart for Godot, Unity Personal, and GameMaker Studio highlighting beginner-friendliness, 2D/3D capabilities, and learning curve
- Step-by-step installation guides with screenshots for each recommended engine
- Interface tour and basic navigation for chosen engine
- Troubleshooting FAQ addressing common installation/compatibility issues
- Git/GitHub basics for version control (optional for beginners)

**FR5:** The workshop shall compile curated resource links organized by category:
- Free asset libraries (OpenGameArt, itch.io, Freesound, etc.)
- Art tools (Piskel, GIMP, Blender)
- Audio tools (Audacity, Bfxr, Bosca Ceoil)
- Community resources (Discord servers, Reddit communities, game jam calendars)
- Continued learning pathways (next tutorials, courses, or books)

**FR6:** Chapter 4 exercises shall guide students to build a playable prototype that includes:
- Player movement/controls implementation
- At least one core game mechanic (defined in Chapter 2)
- Basic collision detection and interaction
- Simple UI elements (score display, health bar, or timer)
- Placeholder art and audio assets
- Target: 1-minute playable experience

**FR7:** Chapter 5 shall provide playtesting guidance including:
- Playtesting preparation checklist (what to fix before showing others)
- Sample feedback questions organized by category (fun, difficulty, clarity, bugs)
- Observation vs. direct questioning techniques
- Framework for prioritizing feedback (critical vs. nice-to-have)
- Iteration workflow (test → analyze → revise → repeat)

**FR8:** The final deliverable package shall include:
- Complete 5-chapter workshop guide in PDF format (target <20MB file size)
- Separate downloadable templates folder (Word/Google Docs formats)
- Resource links document (can be appendix in main PDF or separate file)
- Quick reference sheet summarizing key workflows (1-2 pages)

**FR9:** All materials shall undergo peer review using defined quality checkpoints:
- Meets time estimate accuracy (±20%)
- Uses beginner-friendly language (glossary for technical terms, no unexplained jargon)
- Includes functional external links
- Contains visual aids to support instructions
- Exercise instructions are unambiguous and testable
- Reviewed by at least one team member who didn't write the chapter

**FR10:** The workshop shall be user-tested with minimum 2 external participants who:
- Have not seen materials before
- Represent target audience (SLCC students, beginner-level game dev experience)
- Complete pre-workshop survey assessing skill level and expectations
- Attempt all 5 chapters within 1-2 week period
- Complete post-workshop survey providing feedback on clarity, difficulty, and satisfaction
- Successfully produce working game prototype as defined in FR6

**FR11:** All content shall maintain consistent formatting standards:
- Uniform heading hierarchy (H1 for chapters, H2 for sections, H3 for subsections)
- Consistent font family and sizes throughout
- Code snippets (if any) in monospace font with syntax highlighting or clear delineation
- Numbered lists for sequential instructions, bulleted lists for non-sequential items
- Screenshots include captions and red boxes/arrows highlighting relevant UI elements
- Page numbers and table of contents for navigation

**FR12:** The workshop shall include motivational elements to combat "tutorial hell":
- Explicit acknowledgment of tutorial paralysis in introduction
- Encouragement statements emphasizing iteration over perfection (at least one per chapter)
- Celebration of milestone achievements (e.g., "Congratulations! You've completed your first game concept!")
- Realistic expectation-setting about challenges and debugging as normal parts of development

### Non-Functional

**NFR1:** Content shall be accessible to students with varying computer specifications:
- Recommended engines must run on low-end laptops (4GB RAM minimum)
- Installation guides address limited administrator access (e.g., portable versions, web-based alternatives)
- File downloads are provided via commonly accessible platforms (Google Drive, Dropbox, or direct links)

**NFR2:** PDF deliverable shall meet accessibility standards:
- Screen-reader compatible (proper heading structure, alt text for images)
- High-contrast text (minimum 4.5:1 ratio for body text, 3:1 for headings)
- Readable on mobile devices (avoid text in images where possible)
- Searchable text (no scanned images)

**NFR3:** All external resource links shall be verified functional within 1 week of final delivery:
- Test all URLs to confirm they resolve correctly
- Provide alternative links or archived versions for critical resources
- Note if resources require account creation (e.g., Unity account)

**NFR4:** Chapter completion times shall be validated through testing:
- At least one team member completes each chapter while timing themselves
- External testers' completion times averaged and compared to estimates
- Time estimates adjusted if actual times exceed ±20% variance

**NFR5:** Materials shall be version-controlled and collaboratively editable:
- Google Drive folder structure with clear naming conventions
- Track changes enabled for peer review process
- Version history maintained for rollback capability
- Final deliverables stored in `/deliverables` folder with version numbers

**NFR6:** Project shall maintain organized documentation throughout development:
- Weekly meeting notes stored in `/docs/planning` folder
- Memory summaries created after each significant work session (format: `YYYY-MM-DD_brief-summary.md` in `/memories` folder)
- Changelog updated in this PRD whenever requirements are modified
- Context uploads (reference materials, inspirational examples) stored in `/context-uploads` folder

**NFR7:** Team collaboration shall follow defined workflow:
- Weekly check-in meetings to review progress and blockers
- Task assignments tracked via Trello/Notion board or shared spreadsheet
- Chapter drafts completed minimum 3 days before peer review deadline to allow review time
- All peer review feedback documented and addressed before finalizing chapter

**NFR8:** Testing shall validate both technical functionality and pedagogical effectiveness:
- Technical validation: All installation steps, code snippets, and exercises tested for accuracy
- Pedagogical validation: External testers confirm instructions are understandable and achievable
- Feedback collected via structured surveys, not just informal comments

---

## User Interface Design Goals

### Overall UX Vision

The workshop guide is a **linear, structured learning experience** designed for self-paced progression. The UX prioritizes clarity and confidence-building through incremental wins. Each chapter functions as a discrete module with clear entry/exit criteria, allowing students to pause and resume without losing context.

Visual design should feel **approachable and encouraging**, not overly formal or academic. Use of color, callout boxes, and icons helps students quickly identify key information (exercises, tips, warnings, resources). The overall tone is supportive coach rather than distant instructor.

### Key Interaction Paradigms

- **Progressive Disclosure:** Concepts build sequentially; avoid introducing advanced topics before foundations are established
- **Learn by Doing:** Every concept is followed by immediate application in exercises—no long theory sections without hands-on practice
- **Chunking:** Content broken into digestible sections (5-10 minute reads) followed by interaction
- **Signposting:** Clear indicators of progress ("You are here" markers, chapter completion checklists)
- **Safety Nets:** Frequent reminders that mistakes are expected; provide troubleshooting tips and "if you get stuck" guidance

### Core Screens and Views

_(Note: This is a PDF document, not interactive software, but conceptual "views" for navigation)_

- **Title Page / Cover:** Workshop title, description, target audience, time commitment
- **Table of Contents:** Clickable links to each chapter (PDF hyperlinks)
- **Introduction / How to Use This Guide:** Overview of structure, tips for success, mindset framing
- **Chapter Landing Pages:** Chapter number, title, learning goal, estimated time, prerequisites
- **Instructional Content Sections:** Text, images, diagrams with clear headings
- **Exercise Boxes:** Visually distinct sections with step-by-step instructions and success criteria
- **Resource Appendices:** Organized lists of tools, assets, and community links
- **Troubleshooting Section:** FAQ organized by common issues (installation, performance, debugging)
- **Quick Reference Sheet:** 1-2 page summary of key workflows and shortcuts

### Accessibility

**Target:** WCAG AA compliance for digital educational materials

- Proper heading hierarchy (H1 → H2 → H3) for screen readers
- Alt text for all images describing content/purpose
- High-contrast text (black/dark gray on white, or inverse)
- Font size minimum 11pt for body text
- Avoid color as sole indicator of meaning (use icons + color)
- Hyperlinks clearly distinguishable from body text
- Downloadable templates in accessible formats (Word with proper structure, not just styled text)

### Branding

**Visual Style:** Clean, modern, student-friendly

- Color palette: Friendly but professional (avoid overly bright/juvenile colors)
  - Suggestion: Primary color for headings (e.g., teal or blue), secondary accent for callouts (e.g., orange for tips, yellow for cautions)
- Typography: Sans-serif for readability (e.g., Open Sans, Lato, or system default)
- Icons: Simple, recognizable icons for exercises (✏️), tips (💡), warnings (⚠️), resources (📚)
- Consistent header/footer with chapter name and page numbers
- SLCC logo on cover page (if permitted/available)

**Tone & Voice:**
- Conversational but clear (use "you" and "we")
- Encouraging and empowering (avoid condescension)
- Practical and honest (acknowledge challenges, don't oversimplify)

### Target Device and Platforms

**Primary:** Desktop/laptop viewing (PDF opened on computer while following along with game engine on same device)

**Secondary:** Tablet viewing (students may read on tablet while working on desktop)

**Print-Friendly:** Designed to print well if students prefer physical copy (avoid dark backgrounds, ensure grayscale readability)

**PDF Features:**
- Hyperlinked table of contents for easy navigation
- Bookmarks for each chapter
- Searchable text for quick reference
- Optimized file size (<20MB) for easy download/sharing

---

## Technical Assumptions

### Repository Structure: Monorepo

All project files (planning docs, chapter drafts, templates, deliverables) are stored in a single shared Google Drive folder with the following structure:

```
/gameDevWorkshop
  /docs
    /planning
      - project-brief.md
      - roadmap.md
      - meeting-notes.md
    /chapters
      - chapter-1-story-concept.md (or .docx)
      - chapter-2-mechanics-design.md
      - chapter-3-tools-setup.md
      - chapter-4-prototype.md
      - chapter-5-playtesting.md
    /templates
      - game-concept-template.docx
      - gdd-template.docx
      - playtesting-questionnaire.docx
      - feedback-worksheet.docx
    /resources
      - tools-comparison-chart.md
      - asset-sources.md
      - community-links.md
      - troubleshooting-faq.md
  /memories
    - YYYY-MM-DD_brief-summary.md (session summaries)
  /deliverables
    - game-dev-workshop-v1.0.pdf (final packaged guide)
    - templates.zip (bundled templates)
    - quick-reference.pdf
  /context-uploads
    - (reference materials, screenshots, inspiration examples)
  /testing
    - pre-workshop-survey.docx
    - post-workshop-survey.docx
    - tester-feedback-notes.md
```

**Rationale:** Google Drive provides easy collaboration, version history, and accessibility for all team members without requiring Git knowledge. Single repository keeps all materials organized and linked.

### Service Architecture

**N/A** - This is a document-based product, not software services. However, content creation workflow follows structured process:

1. **Planning Phase (Week 1):** Define chapter outlines, assign ownership, establish standards
2. **Drafting Phase (Weeks 2-4):** Individual team members write assigned chapters in parallel
3. **Review Phase (Week 5):** Peer reviews using quality checklist, revisions based on feedback
4. **Testing Phase (Week 5-6):** External user testing, final revisions based on tester feedback
5. **Packaging Phase (Week 6):** Final PDF compilation, template bundling, presentation prep

**Collaboration Tools:**
- Google Docs for writing (track changes, comments)
- Google Sheets for task tracking and testing data
- Google Meet or Discord for weekly check-ins
- Google Forms for pre/post testing surveys

### Testing Requirements

**Content Testing (Manual):**
- **Peer Review:** Each chapter reviewed by at least one other team member using quality checklist
- **Technical Accuracy:** All installation steps, tool recommendations, and exercise instructions tested for accuracy
- **Timing Validation:** At least one team member completes each chapter while timing to validate estimates
- **External User Testing:** Minimum 2 testers from target audience complete full workshop
  - Pre-workshop survey assesses baseline skill level
  - Testers document blockers, confusion points, and time taken per chapter
  - Post-workshop survey captures satisfaction, achievement of learning goals, likelihood to recommend

**Automated Testing:** None (not applicable for content product)

**Success Criteria for Testing:**
- 100% of testers successfully install chosen game engine
- 100% of testers complete all 5 chapters
- 100% of testers produce working prototype meeting FR6 criteria
- 80%+ of testers report "satisfied" or "very satisfied" in post-survey
- Average chapter completion times within ±20% of estimates

### Additional Technical Assumptions and Requests

**Document Creation:**
- Chapter drafts written in Google Docs or Microsoft Word for easy collaboration
- Final PDF compiled using Adobe Acrobat, Google Docs export, or Word export (ensure hyperlinks preserved)
- Templates provided in both .docx and Google Docs formats for maximum accessibility

**Visual Assets:**
- Screenshots captured at standard resolution (1920x1080 or 1280x720) and resized for document
- Diagrams created using Draw.io, Lucidchart, or Figma (editable source files retained for future updates)
- Image file formats: PNG for screenshots (lossless), JPEG for photos (compressed)
- All images stored in `/docs/resources/images` subfolder with descriptive filenames

**Version Control:**
- Google Drive native version history for rollback capability
- Major milestones tagged with version numbers (v0.1 chapter drafts, v0.5 peer review, v1.0 final)
- Changelog maintained in PRD for requirement changes

**Game Engine Recommendations:**
- **Primary Recommendation:** Godot 4.x (open-source, beginner-friendly, lightweight)
- **Alternative 1:** Unity 2022 LTS Personal (industry-standard, extensive resources)
- **Alternative 2:** GameMaker Studio 2 (2D-focused, visual scripting + code)
- Note specific versions in guide to prevent confusion from UI changes in future updates

**Student Computer Requirements:**
- Minimum: Windows 10/macOS 10.14/Ubuntu 20.04, 4GB RAM, 2GB free storage
- Recommended: 8GB RAM, dedicated GPU for 3D development (not required for 2D)
- Internet connection for downloads (all software and assets available offline once downloaded)

**Accessibility Tools:**
- PDF accessibility checked using Adobe Acrobat Accessibility Checker or PAC 3 (PDF Accessibility Checker)
- Alt text added to all images before final export
- Heading structure validated in Word/Google Docs before PDF conversion

---

## Epic List

**Epic 1: Chapter 1 - Story & Concept Development**
_Goal:_ Deliver complete Chapter 1 content that teaches students brainstorming, genre exploration, and core gameplay loop definition, culminating in creation of a one-page game concept document.

**Epic 2: Chapter 2 - Game Mechanics & Design**
_Goal:_ Deliver complete Chapter 2 content that explains core vs. secondary mechanics, player agency, difficulty balancing, and guides students to design 3 core mechanics for their concept using a simplified GDD template.

**Epic 3: Chapter 3 - Development Tools & Getting Started**
_Goal:_ Deliver complete Chapter 3 content with engine comparison, installation guides, interface tutorials, and version control basics, enabling students to set up their chosen development environment successfully.

**Epic 4: Chapter 4 - Building Your First Prototype**
_Goal:_ Deliver complete Chapter 4 content that walks students through prototyping philosophy, implementing player controls, core mechanics, collision, UI, and placeholder assets to create a 1-minute playable prototype.

**Epic 5: Chapter 5 - Playtesting & Iteration**
_Goal:_ Deliver complete Chapter 5 content teaching playtesting preparation, feedback collection, observation techniques, prioritization, and iteration workflow, with exercises to conduct peer playtest and document findings.

**Epic 6: Templates, Resources & Supporting Materials**
_Goal:_ Create all downloadable templates, compile curated resource links, develop troubleshooting FAQ, and produce quick reference sheet to support workshop completion.

**Epic 7: Testing, Review & Finalization**
_Goal:_ Conduct peer reviews of all chapters, execute external user testing with minimum 2 participants, incorporate feedback, and package final deliverables for Business 2200 presentation.

---

## Epic 1: Chapter 1 - Story & Concept Development

**Goal:** This epic delivers the foundational chapter that helps students transition from vague interest in game development to having a concrete, documented game concept. Students learn brainstorming techniques, explore game genres, define core gameplay loops, and understand basic narrative structure for games. The chapter culminates in students creating their own one-page game concept document using the provided template. This establishes the creative foundation for all subsequent chapters.

### Story 1.1: Introduction to Game Concepts and Genres

As a **workshop participant**,
I want **clear explanations of what makes a game concept strong and examples of different game genres**,
so that **I understand the landscape of game design possibilities before creating my own concept**.

#### Acceptance Criteria

1. Section introduces the concept of a "game concept" as distinct from fully-fledged game (concept = core idea, not complete design)
2. Provides 5-7 game genre examples (platformer, puzzle, RPG, visual novel, shooter, strategy, simulation) with 1-2 sentence descriptions
3. Each genre includes at least one recognizable example game relatable to college students (e.g., "Celeste" for platformer, "Stardew Valley" for simulation)
4. Explains that genres can blend (e.g., "puzzle-platformer") and students aren't locked into one category
5. Includes visual aid: simple genre comparison chart or diagram
6. Reading time: ~10 minutes
7. Language is beginner-friendly with no unexplained jargon

### Story 1.2: Brainstorming Techniques for Game Ideas

As a **workshop participant**,
I want **structured brainstorming techniques that help me generate game ideas**,
so that **I can overcome blank-page paralysis and start developing my concept**.

#### Acceptance Criteria

1. Introduces 3-4 brainstorming techniques specifically for game ideas:
   - "What if?" questions (e.g., "What if Mario had a grappling hook?")
   - Personal experience inspiration (e.g., "What game would help me with X hobby?")
   - Genre mashup (combine two genres)
   - Problem-solving (create game addressing real-world issue)
2. Each technique includes 2-3 concrete examples
3. Provides guided prompts or questions for each technique
4. Encourages writing down multiple ideas without judging quality initially (quantity over quality)
5. Includes tip callout box: "Don't worry about originality—your first game is about learning, not creating the next hit"
6. Reading time: ~10 minutes

### Story 1.3: Defining Core Gameplay Loop

As a **workshop participant**,
I want **to understand what a core gameplay loop is and how to define one for my concept**,
so that **I can articulate the central repeating action that makes my game engaging**.

#### Acceptance Criteria

1. Defines "core gameplay loop" as the fundamental action cycle players repeat throughout the game
2. Provides formula: [Player Action] → [Game Response] → [Reward/Consequence] → [Repeat]
3. Includes 3-5 examples from well-known games with loops broken down:
   - Example: "Angry Birds: Aim slingshot → Launch bird → Watch destruction → See score → Retry or next level"
4. Explains difference between "core loop" (primary mechanic) and "meta loop" (progression systems)—focus on core loop for this workshop
5. Includes diagram or flowchart visualizing a gameplay loop
6. Exercise prompt: "Write your game's core gameplay loop in one sentence using the formula"
7. Reading time: ~15 minutes

### Story 1.4: Basic Story Structure for Games

As a **workshop participant**,
I want **simple frameworks for adding narrative to my game concept**,
so that **I can give my game context and emotional stakes without writing a novel**.

#### Acceptance Criteria

1. Explains that not all games need deep stories (Tetris doesn't), but narrative can enhance engagement
2. Introduces simplified story structures applicable to games:
   - **Goal-Oriented:** Character needs to achieve X (rescue, collect, reach destination)
   - **Conflict-Driven:** Character faces opposition (villain, environment, self)
   - **Mystery/Discovery:** Player uncovers what happened or explores unknown
3. Provides 2-3 examples of minimalist game narratives (e.g., "Journey," "Limbo," "Celeste")
4. Introduces concept of "environmental storytelling" (showing story through game world, not just text)
5. Includes tip: "Your first game can have a simple premise—focus on gameplay first"
6. Exercise prompt: "Write a 2-3 sentence narrative hook for your game concept"
7. Reading time: ~15 minutes

### Story 1.5: Character Development Basics

As a **workshop participant**,
I want **guidance on creating simple, memorable game characters**,
so that **players have someone to connect with or control in my game**.

#### Acceptance Criteria

1. Explains role of player character (PC) vs. non-player characters (NPCs)
2. Introduces character development questions:
   - Who is the character? (basic identity/role)
   - What do they want? (motivation)
   - What stands in their way? (obstacles)
   - What makes them relatable or interesting? (personality trait or unique ability)
3. Emphasizes visual distinctiveness for games (silhouette test, color palette)
4. Provides 2-3 examples of iconic game characters with analysis (Mario = optimistic, recognizable, accessible; Lara Croft = adventurous, capable, determined)
5. Includes tip: "For your first game, a simple character with one clear trait is enough"
6. Exercise prompt: "Describe your main character in 3-5 bullet points"
7. Reading time: ~10 minutes

### Story 1.6: World-Building Essentials

As a **workshop participant**,
I want **basics of creating a game world that supports my concept**,
so that **my game feels like a cohesive place rather than random assets**.

#### Acceptance Criteria

1. Defines "game world" as the setting where gameplay occurs (can be abstract like Tetris or detailed like Skyrim)
2. Introduces key world-building questions for games:
   - Where does this take place? (location, time period, or abstract space)
   - What are the rules of this world? (physics, magic, technology)
   - How does the world serve gameplay? (environment as obstacle, tool, or narrative element)
3. Explains "less is more" for first projects—focus on one distinctive aspect (e.g., "underwater city" or "clockwork forest")
4. Provides 2-3 examples of distinctive game worlds with minimal complexity (Hollow Knight's decaying kingdom, Celeste's mountain, Portal's test chambers)
5. Includes visual examples or references to world-building art
6. Exercise prompt: "Describe your game world in 2-3 sentences focusing on what makes it unique"
7. Reading time: ~10 minutes

### Story 1.7: Main Exercise - Create One-Page Game Concept Document

As a **workshop participant**,
I want **a structured template and guided exercise to create my one-page game concept document**,
so that **I have a concrete artifact capturing my game idea that I can reference in later chapters**.

#### Acceptance Criteria

1. Provides link to downloadable "Game Concept Template" (Word .docx and Google Docs formats)
2. Template includes clearly labeled sections:
   - Game Title
   - Genre(s)
   - Core Gameplay Loop (one sentence)
   - Narrative Hook (2-3 sentences)
   - Main Character (3-5 bullet points)
   - Game World (2-3 sentences)
   - Target Audience (who would enjoy this?)
   - Inspiration (games, movies, books that influenced this concept)
3. Instructions walk through filling out each section with reference to previous exercises
4. Includes example completed concept document for reference (fictional game, not a real title)
5. Provides success criteria: "Your concept document should answer 'What is this game?' in a way someone unfamiliar with games could understand"
6. Estimated exercise time: 30-40 minutes
7. Includes motivational callout: "Congratulations! You've just created your first game concept—this is the foundation for everything you'll build next!"

### Story 1.8: Chapter 1 Resources and Next Steps

As a **workshop participant**,
I want **curated resources for deepening my understanding of game concepts and a clear transition to Chapter 2**,
so that **I can explore further if interested and know what's coming next**.

#### Acceptance Criteria

1. Provides "Further Reading/Watching" section with 5-7 curated links:
   - Game design blogs/YouTube channels (e.g., Game Maker's Toolkit, Extra Credits)
   - Articles on core gameplay loops
   - Examples of excellent game narratives
   - Character design showcases
2. Includes "Chapter 1 Checklist":
   - ☐ Read all Chapter 1 sections
   - ☐ Completed brainstorming exercises
   - ☐ Filled out one-page game concept document
   - ☐ Shared concept with at least one person for feedback (optional but encouraged)
3. Preview of Chapter 2: "Now that you have your concept, Chapter 2 will help you design the specific mechanics that bring your idea to life"
4. Provides transition tip: "Keep your concept document handy—you'll reference it throughout the workshop!"
5. Reading time: ~5 minutes

---

## Epic 2: Chapter 2 - Game Mechanics & Design

**Goal:** This epic delivers the chapter that translates students' high-level game concepts into specific, actionable game mechanics. Students learn to distinguish core mechanics from secondary features, understand player agency and decision-making, design challenge progression, and create feedback loops. The chapter culminates in students designing 3 core mechanics for their game concept and documenting them in a simplified Game Design Document (GDD) template. This bridges creative vision with concrete gameplay design.

### Story 2.1: Core Mechanics vs. Secondary Mechanics

As a **workshop participant**,
I want **to understand the difference between core and secondary mechanics and their roles in game design**,
so that **I can prioritize which mechanics to implement in my prototype**.

#### Acceptance Criteria

1. Defines "core mechanics" as the primary actions players perform repeatedly (essential to gameplay)
2. Defines "secondary mechanics" as supporting actions that enhance core mechanics but aren't essential
3. Provides 3-4 game examples breaking down core vs. secondary:
   - Example: "Super Mario Bros: Core = jump, run; Secondary = power-ups, score collection"
4. Explains why identifying core mechanics matters for prototyping (build foundation first, add complexity later)
5. Includes exercise prompt: "List 2-3 potential core mechanics for your game concept from Chapter 1"
6. Reading time: ~10 minutes

### Story 2.2: Player Agency and Decision-Making

As a **workshop participant**,
I want **to understand how meaningful choices create engaging gameplay**,
so that **I can design mechanics that give players agency rather than just following scripts**.

#### Acceptance Criteria

1. Defines "player agency" as meaningful choices that impact gameplay outcomes
2. Explains spectrum from high agency (open-world exploration) to low agency (on-rails shooters)—both can be engaging if intentional
3. Introduces types of decisions players make:
   - **Tactical:** Immediate choices (which weapon to use now)
   - **Strategic:** Long-term choices (which skill tree to invest in)
   - **Moral:** Choices reflecting values (save or sacrifice NPC)
4. Provides 2-3 examples of games with strong player agency (Minecraft, Undertale, Hitman) and analysis of choice types
5. Includes exercise prompt: "What is one meaningful choice players will make in your game?"
6. Reading time: ~12 minutes

### Story 2.3: Challenge and Progression Systems

As a **workshop participant**,
I want **to learn how to design challenge that is engaging without being frustrating**,
so that **players feel accomplishment as they progress through my game**.

#### Acceptance Criteria

1. Introduces concept of "flow state" (challenge matches skill level—not too easy, not too hard)
2. Explains progression systems:
   - **Level-based:** Discrete stages increasing in difficulty (World 1-1, 1-2, etc.)
   - **Skill-based:** Player improves through practice, game difficulty stays constant
   - **Unlock-based:** New mechanics/tools introduced progressively
3. Provides diagram or graph showing ideal difficulty curve (gradual increase with occasional plateaus)
4. Includes 2-3 examples of games with well-designed progression (Celeste's assist mode, Dark Souls' learning curve, Portal's tutorial integration)
5. Discusses balancing challenge for different skill levels (easy mode, optional challenges)
6. Exercise prompt: "How will your game increase in challenge? (levels, enemies, puzzles, time pressure?)"
7. Reading time: ~15 minutes

### Story 2.4: Balancing Difficulty Curves

As a **workshop participant**,
I want **practical techniques for balancing difficulty in my game**,
so that **I can create a fair and satisfying experience without extensive playtesting (initially)**.

#### Acceptance Criteria

1. Introduces basic balancing principles:
   - Start easy (tutorial/introduction phase)
   - Introduce one new element at a time
   - Allow mastery before adding complexity
   - Provide feedback so players understand why they failed
2. Explains common difficulty balance mistakes:
   - Difficulty spikes (sudden jumps in challenge)
   - Punishment without teaching (unfair deaths)
   - Repetitive challenges (same obstacle repeatedly without variation)
3. Provides "rule of thumb" calculations for simple balance (e.g., enemy health = X attacks, jump distance = 1.5x player width)
4. Includes example: Comparing balanced vs. unbalanced level design with diagrams
5. Discusses playtesting as key to final balance (covered in Chapter 5)
6. Reading time: ~12 minutes

### Story 2.5: Feedback Loops and Player Rewards

As a **workshop participant**,
I want **to understand how feedback loops and rewards keep players engaged**,
so that **I can design satisfying moment-to-moment gameplay and long-term motivation**.

#### Acceptance Criteria

1. Defines "feedback loop" as the cycle where player action produces visible response, motivating further action
2. Introduces types of feedback:
   - **Immediate:** Visual/audio response to actions (jump sound, hit animation)
   - **Short-term:** Level completion, score increase
   - **Long-term:** Unlocks, progression, narrative beats
3. Explains reward types:
   - **Intrinsic:** Satisfaction from mastery, curiosity, narrative
   - **Extrinsic:** Points, achievements, unlockables
4. Provides 3-4 examples of effective feedback loops (Candy Crush's cascading matches, Doom's glory kill health drops, Hollow Knight's exploration rewards)
5. Discusses avoiding "grinding" (repetitive action for reward without engagement)
6. Exercise prompt: "What feedback will players receive for their actions? How will they feel rewarded?"
7. Reading time: ~12 minutes

### Story 2.6: Introduction to Game Design Documents (GDD)

As a **workshop participant**,
I want **to understand the purpose and structure of a Game Design Document**,
so that **I can organize my mechanics and design decisions in a reference document**.

#### Acceptance Criteria

1. Explains GDD purpose: blueprint for development, communication tool for teams, reference during implementation
2. Clarifies difference between professional GDD (50+ pages) and simplified version for prototypes (2-3 pages)
3. Outlines typical GDD sections (students will use simplified version):
   - Game Overview (from concept document)
   - Core Mechanics (detailed descriptions)
   - Progression/Levels (if applicable)
   - Art/Audio Direction (high-level vision)
   - Technical Requirements (platform, controls)
4. Emphasizes GDD is "living document" that evolves during development
5. Provides visual example: Screenshot of professional GDD structure (for awareness, not to replicate)
6. Reading time: ~8 minutes

### Story 2.7: Main Exercise - Design 3 Core Mechanics for Your Game

As a **workshop participant**,
I want **a structured exercise and template to design and document 3 core mechanics**,
so that **I have clear, implementable mechanics ready for prototyping in Chapter 4**.

#### Acceptance Criteria

1. Provides link to downloadable "Simplified GDD Template" (Word .docx and Google Docs formats)
2. Template includes sections for each mechanic:
   - Mechanic Name
   - Description (what does the player do?)
   - Player Input (keyboard, mouse, controller—what buttons?)
   - Game Response (what happens when player executes this mechanic?)
   - Why is this fun/engaging?
   - Example from another game (for reference)
3. Instructions walk through designing 3 mechanics for student's concept from Chapter 1
4. Provides guiding questions:
   - "What is the most important action in your game?"
   - "What makes this action satisfying to repeat?"
   - "How do these mechanics work together?"
5. Includes example completed mechanic design for reference (fictional game)
6. Success criteria: "Each mechanic should be specific enough that you (or someone else) could implement it in a game engine"
7. Estimated exercise time: 40-50 minutes
8. Includes checkpoint callout: "If you're struggling, simplify! Even great games like Portal started with one core mechanic (portal gun)"

### Story 2.8: Chapter 2 Resources and Next Steps

As a **workshop participant**,
I want **curated resources for deepening my mechanics design knowledge and a clear transition to Chapter 3**,
so that **I can explore further if interested and prepare for the technical setup phase**.

#### Acceptance Criteria

1. Provides "Further Reading/Watching" section with 5-7 curated links:
   - Game design theory videos (Game Maker's Toolkit "How to Make Your Game Feel Good")
   - Articles on balancing mechanics
   - Examples of innovative mechanics (Portal, Braid, Superhot)
   - Mechanics analysis blogs
2. Includes "Chapter 2 Checklist":
   - ☐ Read all Chapter 2 sections
   - ☐ Completed player agency and challenge exercises
   - ☐ Designed 3 core mechanics in simplified GDD template
   - ☐ Reviewed GDD with peer or friend for feedback (optional)
3. Preview of Chapter 3: "You have your concept and mechanics—now it's time to choose your tools and set up your development environment!"
4. Provides transition tip: "Keep your GDD handy alongside your concept document—you'll implement these mechanics in Chapter 4"
5. Reading time: ~5 minutes

---

## Epic 3: Chapter 3 - Development Tools & Getting Started

**Goal:** This epic delivers the chapter that transitions students from design to implementation by helping them choose appropriate game development tools, install and configure their chosen engine, understand the development environment interface, and set up version control basics. Students complete this chapter with a functional development environment and foundational knowledge to begin building their prototype in Chapter 4.

_(For brevity, I'll provide abbreviated versions of remaining epics—full story breakdowns would follow the same detailed format)_

### Story 3.1: Overview of Game Engines

**Acceptance Criteria Summary:** Explains what a game engine is, introduces Godot, Unity, and GameMaker with pros/cons for beginners, includes comparison chart (2D/3D, learning curve, community size, cost), provides guidance on choosing based on project type.

### Story 3.2: Detailed Engine Comparison Chart

**Acceptance Criteria Summary:** Provides downloadable/printable comparison chart for Godot, Unity, GameMaker covering: cost, platform support, 2D/3D capabilities, scripting languages, learning resources, community size, beginner-friendliness rating.

### Story 3.3: Installation and Setup Guide for Chosen Engine

**Acceptance Criteria Summary:** Step-by-step installation guides with screenshots for each engine (Windows/macOS/Linux), covers downloading, installing, initial configuration, account creation where needed, first launch verification.

### Story 3.4: Interface Tour and Basic Navigation

**Acceptance Criteria Summary:** Guided tour of chosen engine interface (viewport, inspector, scene hierarchy, project files), explains common UI elements, shows how to navigate 2D/3D views, adjust settings, demonstrates creating first empty project.

### Story 3.5: Understanding Assets (Sprites, Sounds, Scripts)

**Acceptance Criteria Summary:** Explains asset types (visual, audio, code), demonstrates importing assets into project, covers file organization best practices, introduces asset licenses and free resource websites.

### Story 3.6: Version Control Basics (Git/GitHub)

**Acceptance Criteria Summary:** Explains why version control matters, introduces Git basics (commit, push, pull), optional GitHub setup for project backup, provides simple workflow for solo developers, includes Git cheat sheet.

### Story 3.7: Main Exercise - Install Engine and Create First Project

**Acceptance Criteria Summary:** Guided exercise to install chosen engine, create new project, import sample asset (image or sound), save project, verify setup works. Success criteria: project opens without errors, asset displays/plays.

### Story 3.8: Chapter 3 Troubleshooting FAQ and Resources

**Acceptance Criteria Summary:** FAQ for common installation issues (permissions, missing dependencies, graphics drivers), troubleshooting steps, links to engine-specific documentation, community forums, preview of Chapter 4.

---

## Epic 4: Chapter 4 - Building Your First Prototype

**Goal:** This epic delivers the most hands-on chapter, guiding students through building a minimal playable prototype implementing the mechanics they designed in Chapter 2. Students learn prototyping philosophy, implement player movement/controls, add core mechanics, handle collision/interaction, create basic UI, and integrate placeholder assets. The chapter culminates in a 1-minute playable game demonstrating 2-3 core mechanics.

### Story 4.1: Prototyping Philosophy (Minimum Viable Product)

**Acceptance Criteria Summary:** Explains "prototype" vs. "final game," introduces MVP mindset (focus on core mechanics, not polish), discusses using placeholder art/audio, emphasizes iteration, provides examples of famous game prototypes.

### Story 4.2: Creating Player Movement and Controls

**Acceptance Criteria Summary:** Step-by-step tutorial for implementing basic player movement (2D: arrow keys/WASD, 3D: WASD + mouse look), covers input handling in chosen engine, includes code snippets with explanations, testing movement.

### Story 4.3: Implementing Core Mechanic #1

**Acceptance Criteria Summary:** Guided tutorial for implementing first core mechanic from student's GDD (e.g., jump, shoot, interact), covers scripting basics, testing mechanic, debugging common issues, placeholder feedback (sounds/visuals).

### Story 4.4: Implementing Core Mechanic #2 (Optional Extension)

**Acceptance Criteria Summary:** Guidance for adding second mechanic (if time allows), integration with first mechanic, balancing complexity vs. scope, option to defer to post-workshop iteration.

### Story 4.5: Basic Collision and Interaction

**Acceptance Criteria Summary:** Explains collision detection, implementing simple collision (player hits wall/object/enemy), trigger zones for interactions, testing collision boundaries, debugging collision issues.

### Story 4.6: Simple UI Elements (Score, Health, Timer)

**Acceptance Criteria Summary:** Creating basic UI overlay, implementing score counter or health bar, updating UI based on game events, styling UI for readability, testing UI functionality.

### Story 4.7: Adding Placeholder Art and Audio

**Acceptance Criteria Summary:** Guidance on using simple shapes or free assets as placeholders, importing art/audio, applying to game objects, adjusting for consistency, links to free asset libraries (OpenGameArt, Freesound).

### Story 4.8: Main Exercise - Build 1-Minute Playable Prototype

**Acceptance Criteria Summary:** Comprehensive exercise combining all previous sections, students create short playable level/scene demonstrating core mechanic(s), success criteria: player can interact, mechanic functions, UI displays, game has clear win/lose condition or endpoint.

### Story 4.9: Debugging Tips and Common Issues

**Acceptance Criteria Summary:** Common prototype problems (objects falling through floor, input not responding, performance lag), step-by-step debugging process, engine-specific debugging tools, encouraging mindset for problem-solving.

### Story 4.10: Chapter 4 Resources and Next Steps

**Acceptance Criteria Summary:** Links to engine-specific tutorials, asset libraries, game dev communities for help, Chapter 4 checklist (working prototype created, mechanics tested, UI functional), preview of Chapter 5 (playtesting and iteration).

---

## Epic 5: Chapter 5 - Playtesting & Iteration

**Goal:** This epic delivers the final instructional chapter, teaching students how to prepare their prototype for feedback, conduct effective playtesting sessions, analyze feedback systematically, prioritize improvements, and understand the iterative development cycle. Students complete this chapter having conducted at least one playtest and documented findings for future iteration.

### Story 5.1: What is Playtesting and Why It Matters

**Acceptance Criteria Summary:** Defines playtesting as getting feedback from real players, explains why developers are "blind" to their own game's issues, discusses difference between internal (self) and external (others) testing, provides examples of games improved through playtesting.

### Story 5.2: Preparing Your Game for Testers

**Acceptance Criteria Summary:** Checklist for making prototype playtest-ready (clear instructions, fixed major bugs, identifiable win/lose states), guidance on what NOT to fix (minor polish issues), creating simple instructions document for testers.

### Story 5.3: Creating Feedback Forms and Questions

**Acceptance Criteria Summary:** Provides downloadable playtesting questionnaire template, covers question types (fun, difficulty, clarity, bugs), balance between open-ended and specific questions, guidance on non-leading questions.

### Story 5.4: Observing vs. Asking (Player Behavior Analysis)

**Acceptance Criteria Summary:** Explains importance of watching players vs. only asking questions, body language cues (frustration, confusion, delight), taking notes during playtests, avoiding interrupting or explaining during testing.

### Story 5.5: Prioritizing Feedback

**Acceptance Criteria Summary:** Framework for categorizing feedback (critical bugs, clarity issues, balance problems, nice-to-haves), distinguishing between common issues (fix) vs. outlier opinions (maybe ignore), using data from multiple testers.

### Story 5.6: Iterative Development Cycles

**Acceptance Criteria Summary:** Explains iteration as core game dev process (test → analyze → revise → repeat), discusses setting iteration goals (focus on one issue per cycle), provides timeline example (weekly iterations), encourages continued development post-workshop.

### Story 5.7: Main Exercise - Conduct Mini-Playtest with Peer

**Acceptance Criteria Summary:** Guided exercise to conduct playtest with at least one person, use questionnaire template, observe and take notes, document findings in feedback analysis worksheet, identify top 3 improvements to prioritize.

### Story 5.8: Next Steps and Continuing Education Resources

**Acceptance Criteria Summary:** Celebrates workshop completion, provides pathways for continued learning (advanced tutorials, game jams, online courses), links to game dev communities (Discord, Reddit), encouragement for ongoing iteration, resources for publishing/sharing prototypes (itch.io).

### Story 5.9: Chapter 5 Checklist and Workshop Completion

**Acceptance Criteria Summary:** Final checklist (all chapters completed, prototype built, playtest conducted, feedback documented), certificate of completion template (optional), post-workshop survey request, thank you and encouragement message.

---

## Epic 6: Templates, Resources & Supporting Materials

**Goal:** This epic delivers all supplementary materials that support workshop completion, including downloadable templates, curated resource compilations, troubleshooting guides, and quick reference sheets.

### Story 6.1: Create Game Concept Document Template

**Acceptance Criteria Summary:** Word and Google Docs template with structured sections (title, genre, core loop, narrative, character, world, audience, inspiration), instructions embedded in template, example filled-out version for reference.

### Story 6.2: Create Simplified Game Design Document (GDD) Template

**Acceptance Criteria Summary:** Word and Google Docs template for documenting 3 core mechanics (name, description, input, response, engagement rationale, example), sections for progression and art/audio direction, formatted for easy reading.

### Story 6.3: Create Playtesting Questionnaire Template

**Acceptance Criteria Summary:** Structured feedback form with sections (fun rating, difficulty assessment, clarity questions, bug reporting, open feedback), mix of scales and open-ended questions, available in Google Forms and printable Word formats.

### Story 6.4: Create Feedback Analysis Worksheet

**Acceptance Criteria Summary:** Template for organizing playtest feedback (tester name/date, key observations, common issues, critical bugs, improvement priorities), guidance on synthesizing feedback from multiple testers.

### Story 6.5: Compile Free Asset Resource List

**Acceptance Criteria Summary:** Organized list of free asset sources by category (2D art, 3D models, sound effects, music, fonts), brief descriptions, license notes (ensure students know commercial use permissions), tested links.

### Story 6.6: Compile Tool Setup Guides

**Acceptance Criteria Summary:** Step-by-step setup guides for Godot, Unity, GameMaker (with screenshots), common troubleshooting steps, system requirements, links to official documentation, portable/alternative versions for restricted computers.

### Story 6.7: Develop Troubleshooting FAQ

**Acceptance Criteria Summary:** FAQ organized by topic (installation, engine issues, scripting errors, performance), common error messages with solutions, links to community support forums, encouragement to search error messages online.

### Story 6.8: Create Quick Reference Sheet

**Acceptance Criteria Summary:** 1-2 page PDF summarizing key workflows (project creation, asset import, testing game, version control), keyboard shortcuts for common engines, reminder checklist for each chapter, designed for printing/posting near workspace.

---

## Epic 7: Testing, Review & Finalization

**Goal:** This epic ensures all workshop materials meet quality standards through peer review, validates effectiveness through external user testing, incorporates feedback for improvement, and packages final deliverables for Business 2200 class presentation.

### Story 7.1: Establish Peer Review Process

**Acceptance Criteria Summary:** Create peer review checklist based on quality checkpoints (time accuracy, beginner language, visual aids, working links, exercise clarity), assign chapters for cross-review (each member reviews another's work), set review deadlines.

### Story 7.2: Conduct Peer Reviews of All Chapters

**Acceptance Criteria Summary:** Each chapter reviewed by at least one team member who didn't write it, reviewers complete quality checklist, document feedback in shared document, identify critical issues vs. minor suggestions, provide constructive feedback.

### Story 7.3: Revise Chapters Based on Peer Feedback

**Acceptance Criteria Summary:** Chapter authors address critical peer review feedback, document changes in chapter changelog, re-review sections with major revisions, confirm all quality checklist items addressed.

### Story 7.4: Recruit External User Testers

**Acceptance Criteria Summary:** Post recruitment message to SLCC channels (class groups, Discord, social media), aim for minimum 2 testers from target audience (beginner-level game dev experience), provide pre-workshop survey, schedule testing window (5-7 days).

### Story 7.5: Conduct External User Testing

**Acceptance Criteria Summary:** Provide testers with all materials (chapters, templates, resources), testers complete pre-workshop survey, attempt all 5 chapters and exercises, track time per chapter, document blockers and confusion points, complete post-workshop survey.

### Story 7.6: Analyze User Testing Feedback

**Acceptance Criteria Summary:** Compile tester feedback and survey responses, identify common issues across testers, calculate average completion times vs. estimates, assess achievement of success metrics (prototype creation, satisfaction, tool setup success), prioritize improvements.

### Story 7.7: Incorporate User Testing Feedback and Finalize Content

**Acceptance Criteria Summary:** Address critical issues identified in user testing (clarity problems, technical blockers, inaccurate time estimates), adjust content based on feedback, verify all exercises work as intended, finalize all chapters.

### Story 7.8: Compile and Format Final PDF

**Acceptance Criteria Summary:** Combine all chapters into single document with consistent formatting, create table of contents with hyperlinks, add bookmarks for navigation, embed page numbers and headers, verify all images display correctly, ensure accessibility (heading structure, alt text).

### Story 7.9: Package Downloadable Templates and Resources

**Acceptance Criteria Summary:** Collect all templates into single ZIP file, organize with clear folder structure and filenames, include README with descriptions, test that all files open correctly, upload to accessible location (Google Drive, Dropbox), provide download link in main PDF.

### Story 7.10: Create Quick Reference Sheet

**Acceptance Criteria Summary:** Design 1-2 page quick reference PDF, summarize key workflows from each chapter, include common shortcuts and troubleshooting tips, format for easy printing, save as separate PDF.

### Story 7.11: Prepare Business 2200 Presentation Materials

**Acceptance Criteria Summary:** Create presentation slides summarizing project (problem, solution, process, outcomes), include user testing data and feedback, prepare demo of sample game prototype (if applicable), rehearse presentation with team, confirm deliverables meet class requirements.

### Story 7.12: Final Quality Assurance Check

**Acceptance Criteria Summary:** Run final QA checklist (all links functional, templates downloadable, PDF under 20MB, accessibility check passed, no spelling/grammar errors, version numbers consistent), confirm all deliverables present in /deliverables folder, archive project files for future reference.

---

## Checklist Results Report

_(This section will be populated after running the PM checklist task—deferred for now)_

**Note:** The PM checklist (`.bmad-core/checklists/pm-checklist.md`) should be executed after this PRD is reviewed and approved to validate completeness and quality.

---

## Next Steps

### For Team Review (Immediate)

**Aaron, Gabe, Zayda:** Please review this PRD thoroughly and provide feedback on:

1. **Epic/Story Structure:** Does the breakdown make sense? Are any chapters over/under-scoped?
2. **Requirements:** Are functional and non-functional requirements clear and achievable within 6-week timeline?
3. **Technical Assumptions:** Do the tool choices and collaboration methods work for everyone?
4. **Story Ownership:** Which chapters/stories do you want to lead? Let's assign based on interests/strengths.
5. **Timeline Feasibility:** Given your other coursework, is this scope realistic?

**Action Items:**
- [ ] Schedule team kickoff meeting (Week 1) to review PRD and assign chapters
- [ ] Confirm collaboration tools (Google Drive structure, task tracking method)
- [ ] Identify potential external testers for Week 5-6
- [ ] Clarify Business 2200 presentation requirements with instructor

### UX Expert Prompt

**Sally (UX Expert), please proceed with:**

Create front-end specification for the workshop PDF focusing on:
- Visual design system (color palette, typography, iconography for tips/warnings/exercises)
- Page layout templates (chapter landing pages, content sections, exercise boxes)
- Accessibility guidelines for PDF creation
- Screenshot annotation standards (red boxes/arrows for UI highlights)
- Quick reference sheet design mockup

Use this PRD's UI Design Goals section as input, referencing target audience (SLCC students, beginner-friendly) and deliverable format (PDF, must print well).

### Architect Prompt

**Winston (Architect), please proceed with:**

Create content architecture document defining:
- Standardized chapter structure template (heading hierarchy, section types)
- Style guide for consistent terminology and voice throughout workshop
- Asset organization system (image naming conventions, file structure)
- Template architecture (how templates relate to chapter content)
- Quality assurance framework (review checklist criteria)
- Collaboration workflow (how team members work in parallel without conflicts)

Use this PRD's requirements and technical assumptions as foundation, ensuring architecture supports 6-week timeline with 4-person team.

---

**Document Status:** ✅ PRD DRAFT COMPLETE - Ready for team and agent review
**Prepared by:** John, Product Manager
**Based on:** Project Brief v1.0 by Mary, Business Analyst
**Next Review Date:** Week 1 team kickoff meeting
