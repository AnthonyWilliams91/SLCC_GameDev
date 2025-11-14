# Pixel Quest - Simplified Game Design Document (GDD)

**Game Title:** Pixel Quest
**Designer:** Workshop Example Team
**Date:** November 2025
**Version:** 1.0

> 💡 **About This Document:** This is the completed GDD for Pixel Quest, our workshop example game. Use this as reference when filling out your own GDD template!

---

## 1. Game Overview (From Chapter 1 Concept Doc)

**Genre:** 2D Precision Platformer / Puzzle-Platformer

**Core Gameplay Loop:**
Navigate challenging platforming sections → Overcome obstacles using movement and glitch mechanics → Collect data fragments → Progress to next zone → Unlock story and new abilities

**30-Second Pitch:**
Pixel Quest is a challenging 2D platformer where you play as Bit—a single pixel who gained consciousness inside a glitching computer. You're being hunted by anti-virus software that thinks you're corrupted data. Navigate through different programs (text editors, image editors, web browsers) using glitch-based abilities to escape to the internet. It's tight platforming like Celeste meets the philosophical themes of SOMA, all wrapped in a striking glitch-art aesthetic.

---

## 2. Core Mechanics

> ⚠️ **Design Note:** We designed 3 core mechanics that work together to create engaging platforming challenges with puzzle elements.

### Mechanic 1: Precision Movement & Wall-Cling

**Player Input:**
- **Arrow Keys/WASD:** Left/Right movement
- **Spacebar:** Jump (hold for variable height)
- **Hold direction toward wall:** Activate wall-cling

**Game Response:**
- Bit moves smoothly with responsive controls and tight deceleration
- Jump height varies based on button hold duration (tap = small hop, hold = full jump)
- When touching a wall surface while moving toward it, Bit "sticks" to the wall and can slowly slide down
- While wall-clinging, pressing jump launches Bit away from wall at an angle (wall-jump)
- Jump feels floaty and light (Bit is literally one pixel, so low gravity feels appropriate)

**Why This is Fun/Engaging:**
- **Mastery-based:** Players improve through practice, making previously impossible sections feel routine
- **Expressive:** Skilled players can chain wall-jumps for faster routes and stylish movement
- **Fair difficulty:** Deaths feel like player error, not cheap game design
- **Satisfying feedback:** Tight controls make success feel earned

**Reference Example:**
- **Celeste:** Gold standard for tight 2D platforming controls and wall-cling mechanic
- **Super Meat Boy:** Responsive movement with fast retry encourages experimentation

**Implementation Notes:**
- Movement speed: ~200 pixels/second
- Jump height: Variable from 50-150 pixels based on button hold
- Wall-cling: Slide down at 30 pixels/second, wall-jump launches at 45-degree angle
- Coyote time: 0.1 seconds (grace period to jump after leaving platform)
- Jump buffer: 0.15 seconds (register jump input slightly before landing)

---

### Mechanic 2: Glitch-Phase Ability (Mid-Game Unlock)

**Player Input:**
- **Shift key:** Hold to activate glitch-phase mode
- **Release Shift:** Deactivate phase (or auto-deactivate when meter depletes)

**Game Response:**
- Bit flickers and leaves RGB color-separation trails (visual glitch effect)
- Bit can pass through solid objects (walls, platforms, obstacles, enemies)
- Phase meter depletes while active (displayed as bar in UI)
- Meter recharges when standing on stable platforms (not while moving or in air)
- If meter runs out mid-phase, Bit becomes solid again immediately

**Why This is Fun/Engaging:**
- **Puzzle-solving:** Players must plan phase usage carefully (limited resource)
- **Risk/reward:** Phasing through dangerous areas is risky if meter runs out
- **Creative solutions:** Multiple paths through levels (phase shortcut vs. standard route)
- **Progression satisfaction:** Unlocking phase opens up previously inaccessible areas for backtracking

**Reference Example:**
- **Dishonored:** Blink ability feels powerful but resource-limited
- **Celeste:** Dash mechanic is limited use per jump, requires strategic planning

**Implementation Notes:**
- Phase meter: 3 seconds at base level (upgradeable to 5 seconds with collectibles)
- Recharge rate: 1 second of meter per 2 seconds standing on stable platform
- Visual effect: RGB separation increases with meter depletion (warns player)
- Sound effect: Digital glitch noise intensifies as meter depletes
- Level design: Early phase puzzles require 1-2 seconds, later puzzles require full meter optimization

---

### Mechanic 3: Environmental Interaction (Glitch Exploitation)

**Player Input:**
- **No additional buttons:** This mechanic is environmental, not player-activated
- **Player observes and adapts:** Watch platform behavior, time movements accordingly

**Game Response:**
- **Glitching Platforms:** Phase in/out on predictable timers (solid → transparent → solid)
- **Unstable Surfaces:** Shake and warn before disappearing temporarily
- **Corrupted Data Blocks:** Can be moved by touching them while phasing
- **Anti-Virus Patrols:** Follow predictable paths, touching them = instant respawn
- **System Processes:** Large moving objects (like cursor sweeps) create dynamic obstacles

**Why This is Fun/Engaging:**
- **Pattern recognition:** Players learn to read environmental cues
- **Dynamic challenge:** Even familiar sections feel fresh because environment is "alive"
- **Thematic cohesion:** Glitch mechanics reinforce story (you're inside unstable computer)
- **Emergent gameplay:** Combining phase with environmental timing creates skill expression

**Reference Example:**
- **Hollow Knight:** Environmental hazards feel fair because they're telegraphed clearly
- **Portal:** Environmental puzzles require observation and creative thinking

**Implementation Notes:**
- Glitching platforms: 3-second cycle (2s solid, 1s transparent, repeat)
- Unstable surfaces: 0.5s shake warning before 2s disappear
- Visual telegraphing: Platforms flash/pulse before phase transitions
- Audio cues: Distinct sounds for each environmental element
- Color coding: Stable = white, unstable = flickering, dangerous = red tint

---

## 3. Mechanic Interactions

**How do your mechanics work together?**

The three mechanics create a **layered challenge** where players must combine movement skill, resource management, and environmental awareness:

- **Movement + Environment:** Players must time jumps around glitching platforms and moving hazards
- **Phase + Environment:** Players can phase through unstable platforms at precise moments to avoid getting stuck
- **Movement + Phase:** Advanced players can phase mid-jump to pass through walls, enabling sequence breaks and speedrun routes
- **All Three Combined:** Late-game puzzles require chaining wall-jumps while phasing through hazards and timing environmental cycles

**Do they create interesting combinations or emergent gameplay?**

Yes! Examples:
- **The Phase-Jump:** Phase through a wall mid-jump, then wall-cling on the far side (advanced tech)
- **Glitch-Riding:** Phase into a moving platform, ride it while solid objects pass through you, un-phase precisely at destination
- **Sequence Breaking:** Skilled players can skip intended routes by combining mechanics creatively
- **Safe vs. Risky Routes:** Every section has a "safe" path (conserve phase) and "risky" path (burn phase for shortcuts)

**Can players express different playstyles?**

Absolutely:
- **Methodical Players:** Conserve phase meter, use safe routes, study patterns before acting
- **Aggressive Players:** Spend phase meter liberally for faster completion, accept higher retry rates
- **Speedrunners:** Optimize phase usage, discover unintended shortcuts, chain mechanics for maximum speed
- **Completionists:** Use phase to explore hidden areas for data fragments (collectibles require creative phase usage)

---

## 4. Progression & Difficulty

**How will you introduce mechanics to players?**

- **Mechanic learned first:** Movement & Jumping (Tutorial, Zone 1)
- **Mechanic learned second:** Wall-Cling & Wall-Jump (Zone 1, Level 3)
- **Mechanic learned third:** Glitch-Phase (Zone 4 unlock, after collecting enough data fragments)

**How does challenge increase over time?**

**Zone 1 (Text Editor):**
- Teaches core movement in safe environment
- Simple obstacles with generous timing
- Introduces anti-virus patrols (teaches consequence of failure)

**Zone 2 (Image Editor):**
- Adds layer-switching complexity (RGB channels)
- Faster-moving hazards (eraser sweeps)
- Requires chaining wall-jumps

**Zone 3 (Web Browser):**
- Introduces hyperlink teleportation (spatial puzzle element)
- Multiple tabs create parallel realities (same space, different layouts)
- Faster pace, more hazards active simultaneously

**Zone 4 (File System):**
- **Phase ability unlocks here**
- Teaches phase basics in isolated tutorial chambers
- Combines phase with all previous mechanics

**Zone 5 (System Core):**
- Master-level challenges requiring ALL mechanics
- Precision phase usage with tight timing windows
- Culminates in anti-virus confrontation and escape sequence

**Sketch 5 levels/challenges:**

### Level 1: Text Editor - Tutorial

- **Goal:** Reach the end of the first paragraph, collect 1 data fragment
- **Mechanics Used:** Left/Right movement, Jump
- **What Player Learns:** Basic controls, how to collect fragments, what anti-virus looks like (but it's far away)

### Level 2: Text Editor - Cursor Chase

- **Goal:** Navigate three sentences while cursor sweeps back and forth
- **Mechanics Used:** Movement, Jump, basic timing
- **What Player Learns:** Environmental hazards have patterns, patience is key

### Level 3: Image Editor - Layer Shift

- **Goal:** Switch between RGB layers to access different platform paths, reach top of canvas
- **Mechanics Used:** Movement, Jump, Wall-Cling, Layer-Switching (Q/E keys)
- **What Player Learns:** Wall-clinging for vertical navigation, layer mechanics

### Level 4: Web Browser - Hyperlink Maze

- **Goal:** Use hyperlinks to navigate non-linear space, find 3 fragments hidden across different "pages"
- **Mechanics Used:** All movement mechanics, Hyperlink teleportation
- **What Player Learns:** Spatial reasoning, non-linear level design

### Level 5: System Core - Phase Gauntlet

- **Goal:** Reach the firewall using phase to pass through unstable code structures
- **Mechanics Used:** ALL mechanics (movement, wall-jump, phase, environmental timing)
- **What Player Learns:** Mastery—combining everything learned for final challenge

---

## 5. Feedback & Rewards

**Immediate Feedback:**

**Visual:**
- **Successful jump/landing:** Bit pulses slightly with soft glow
- **Wall-cling activation:** RGB trails appear around Bit
- **Phase activation:** Screen gets subtle scanline effect, Bit flickers
- **Taking damage/dying:** Screen flash, Bit explodes into RGB pixels

**Audio:**
- **Jump:** Soft "blip" sound (8-bit style)
- **Land:** Subtle "click"
- **Wall-cling:** Digital "stick" sound
- **Phase activate:** Glitch noise (like digital interference)
- **Collect fragment:** Chime + bright particle effect
- **Death:** Distorted error sound

**Short-Term Rewards:**

- **Checkpoints:** Frequent auto-save points (every 30-60 seconds of gameplay)
- **Data fragments:** 3-5 per level, unlock lore entries when collected
- **Level completion:** Satisfying "ZONE COMPLETE" screen with time displayed
- **NPC dialogue:** Encountering friendly glitches provides story context

**Long-Term Rewards:**

- **Zone unlocks:** Completing Zone 1 unlocks Zone 2, creating sense of progression
- **Phase ability unlock:** Major power-up at midpoint (feels transformative)
- **Phase meter upgrades:** Every 5 fragments collected = +0.5 seconds max phase time
- **Story revelations:** Lore entries piece together narrative of computer world
- **Multiple endings:** Final choice determines Bit's fate (Escape / Acceptance / Revolution)
- **Speed-run timer:** Built-in timer for players who want to optimize completion times

---

## 6. Player Agency & Decisions

**What meaningful choices do players make in your game?**

**Tactical Decisions (moment-to-moment):**

- **Route choice:** Safe path (conserve phase) vs. risky shortcut (spend phase)
- **Resource management:** Use phase now or save for harder section ahead?
- **Risk assessment:** Attempt difficult jump or take longer safe route?
- **Timing decisions:** Jump now or wait for platform to become solid?

**Strategic Decisions (long-term planning):**

- **Exploration vs. Speed:** Spend time finding all fragments (upgrade phase meter) or rush forward?
- **Backtracking:** Return to early zones with phase ability to access previously unreachable fragments?
- **Skill vs. Upgrades:** Rely on player skill with base mechanics or grind fragments for upgrades?

**Other Decision Types:**

- **Moral/Philosophical (Ending):** Submit to deletion, escape to internet, or convince anti-virus to change?
- **Playstyle expression:** Speedrun, 100% completion, or casual story-focused playthrough?

**Why these decisions matter:**

Players feel ownership over their journey. Two players can have very different experiences based on risk tolerance, exploration habits, and ending choice. Decisions have consequences (spending phase early means less later), but no choice is permanently "wrong"—you can always retry or backtrack.

---

## 7. Art & Audio Direction (High-Level)

**Visual Style:**

- **Pixel art** with intentional glitch aesthetic
- **Minimalist character design:** Bit is literally one pixel (white with RGB separation when glitching)
- **High-contrast environments:** Clean backgrounds with pops of color
- **Glitch effects:** Scanlines, RGB color separation, pixel sorting, screen tearing (all intentional)
- **Retro CRT aesthetic:** Simulates old monitor with modern polish

**Color Palette/Mood:**

- **Zone 1 (Text Editor):** Black and white, stark and clinical (emphasizes isolation)
- **Zone 2 (Image Editor):** Vibrant RGB primaries (red, green, blue), chaotic and colorful
- **Zone 3 (Web Browser):** Blues and whites (hyperlink aesthetic), overwhelming but navigable
- **Zone 4 (File System):** Grays and ambers (retro computer terminal), melancholic archives
- **Zone 5 (System Core):** Deep blacks with electric blues/greens (raw code), alien and unstable

**Overall mood:** Retro-futuristic, digital, slightly unsettling but beautiful

**Audio Style:**

- **Chiptune music** with glitch elements (intentional audio artifacts)
- **Dynamic soundtrack:** Music intensifies when anti-virus is near, softens in safe areas
- **Minimal sound effects:** Clean 8-bit sounds for actions, distorted sounds for errors/damage
- **Ambient background:** Subtle computer noises (fan hum, hard drive clicks) create atmosphere

**Key Visual/Audio References:**

- **Visual:** Superhot (bold minimalism), Pony Island (glitch aesthetic), Thomas Was Alone (simple shapes with personality)
- **Audio:** Fez (chiptune atmosphere), Celeste (emotional electronic soundtrack), Undertale (retro sounds with modern production)

---

## 8. Technical Requirements

**Target Platform(s):**

- **Primary:** PC (Windows, macOS, Linux via Steam/Itch.io)
- **Secondary:** Web browser (HTML5 export for accessibility)
- **Stretch goal:** Nintendo Switch (if successful)

**Game Engine:**

- **Godot 4.x** (free, open-source, excellent 2D platformer support)
- **Why Godot:** Beginner-friendly, great documentation, pixel-art-friendly, free to distribute

**Target Development Time:**

- **MVP (Zone 1 only):** 3-4 months for beginner team
- **Full game (5 zones):** 8-12 months with iterative releases

**MVP Scope:**

**What's in the MVP:**
- Zone 1: Text Editor (10-15 levels, ~20 minutes of gameplay)
- Core movement mechanics (move, jump, wall-cling)
- Basic collectibles (10 data fragments)
- Simple story (awakening, anti-virus introduction, escape from Zone 1)
- One ending (reach Zone 2)
- Basic glitch aesthetic (scanlines, RGB separation on Bit)

**What's NOT in MVP (added later):**
- Zones 2-5 (post-launch content updates)
- Glitch-phase ability (Zone 4 unlock)
- Multiple endings
- Speedrun leaderboards
- Advanced visual effects

**Why this scope works:**
- MVP is a complete, playable experience
- Can ship and gather feedback quickly
- Each new zone is a content update that adds value
- Modular design prevents scope creep

---

## 9. Balancing & Difficulty Considerations

**Target Difficulty Level:**

**Hard but Fair** (like Celeste or Super Meat Boy)

- Core game is challenging for experienced platformer players
- Optional assist mode makes it accessible to anyone

**How will you ensure fair challenge?**

- **Instant respawn:** No loading screens, deaths are fast and painless
- **Frequent checkpoints:** Never lose more than 30-60 seconds of progress
- **Clear telegraphing:** All hazards are visually distinct and predictable
- **Generous coyote time:** 0.1s grace period to jump after leaving platform
- **Jump buffering:** Register jump input slightly before landing
- **Playtesting:** Watch real players struggle, adjust difficulty accordingly

**Will you include accessibility options?**

**Yes—Assist Mode includes:**
- **Invincibility:** Can't die (for story-focused players)
- **Infinite phase meter:** No resource management required
- **Slower game speed:** 75% or 50% speed options
- **Extended coyote time:** Larger timing windows for jumps

**No judgment for using assist mode—it's clearly positioned as "play YOUR way"**

**How will you handle player frustration?**

- **Difficulty curve:** Introduce mechanics gradually, save hardest sections for late game
- **Varied challenge types:** Mix precision platforming with puzzle sections for pacing variety
- **Optional content:** Hardest challenges tied to optional collectibles, not main path
- **Skippable sections:** If player dies 20+ times, offer "skip this section?" prompt
- **Positive death messages:** "Try again!" instead of "YOU DIED" (reduce negativity)

---

## 10. Revision Log

> 💡 **Living Document:** This shows how Pixel Quest's design evolved during development.

| Date | Change Made | Reason |
|------|-------------|---------|
| Nov 2025 | Initial GDD created | Formalized design after concept doc completion |
| (Future) | Reduced Zone 1 from 20 to 15 levels | Playtesting showed 20 was too long for first zone |
| (Future) | Added jump buffering (0.15s) | Playtesters felt jumps were "missing" unfairly |
| (Future) | Increased checkpoint frequency | Players frustrated losing 2+ minutes of progress |

---

## 11. Next Steps

**Before starting development (Chapter 3):**

- [x] All 3 core mechanics fully documented
- [x] Progression outlined (5 zones sketched)
- [x] Feedback systems defined
- [x] MVP scope clearly defined
- [ ] Shared with peer for feedback (would do before actual dev)

**Ready to move to Chapter 3?**

- [x] I can explain each mechanic in 30 seconds
- [x] I know which mechanic players learn first (movement & jump)
- [x] I have a plan for how difficulty increases (zone by zone)
- [x] I'm excited to start building!

---

## Additional Notes for Students

**What makes Pixel Quest's mechanics design strong?**

1. **Three distinct mechanics** that each serve a purpose:
   - Movement = skill expression
   - Phase = resource management + puzzle-solving
   - Environment = pattern recognition

2. **Mechanics interact meaningfully:**
   - Not just three separate systems
   - Combining them creates emergent gameplay
   - Skilled players can use mechanics in unintended ways (speedrun tech)

3. **Clear progression:**
   - Teach mechanics one at a time
   - Let players master each before introducing next
   - Final challenges require mastery of all

4. **Difficulty is intentional:**
   - We CHOSE to make a hard game
   - But we included assist mode for accessibility
   - Fair challenge, not cheap difficulty

5. **Mechanics reinforce theme:**
   - Glitch abilities fit story (you ARE a glitch)
   - Environmental hazards make sense (anti-virus hunting you)
   - Even failure (respawning) fits theme (data restoration)

**Use this as your model when designing YOUR game's mechanics!**

---

**Document Version:** 1.0
**Last Updated:** November 2025
**Status:** Complete (Example for workshop students)

**Next Step for Students:** Use this example as reference while filling out YOUR simplified GDD template!
