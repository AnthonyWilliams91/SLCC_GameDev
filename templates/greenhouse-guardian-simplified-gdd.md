# Greenhouse Guardian - Simplified Game Design Document (GDD)

**Game Title:** Greenhouse Guardian
**Designer:** Workshop Example Team
**Date:** November 2025
**Version:** 1.0

> 💡 **About This Document:** This is an alternate GDD example showing how a COZY PUZZLE-SIM uses the same template differently than Pixel Quest's challenging platformer. Notice how mechanics, progression, and difficulty differ based on genre!

---

## 1. Game Overview (From Chapter 1 Concept Doc)

**Genre:** Cozy Puzzle-Simulation / Narrative Adventure

**Core Gameplay Loop:**
Wake up → Check plant health → Identify problems → Solve environmental puzzles (light, water, temperature) → Watch plants grow → Collect seeds/unlock lore → Expand greenhouse → Sleep and repeat

**30-Second Pitch:**
Greenhouse Guardian is a cozy puzzle game where you're a solar-powered maintenance robot caring for the last plants on Earth in a post-apocalyptic biodome. Solve environmental puzzles to give each plant the light, water, and nutrients it needs, and discover why this greenhouse—and these plants—matter. It's Stardew Valley meets The Witness, with a heartfelt story about finding purpose in preservation.

---

## 2. Core Mechanics

> ⚠️ **Design Note:** We chose 3 mechanics that focus on thoughtful problem-solving rather than reflexes. This is a COZY game, so no time pressure or fail states!

### Mechanic 1: Plant Care & Diagnosis

**Player Input:**
- **Left-click on plant:** Inspect plant health
- **Right-click on plant:** Open care menu (water, adjust light, check soil)
- **Scroll wheel/zoom:** Get closer to examine plant details

**Game Response:**
- Plant displays health status (thriving, healthy, needs attention, wilting)
- Diagnostic scan shows specific needs:
  - **Light:** Full sun, partial shade, full shade
  - **Water:** High, medium, low frequency
  - **Soil:** Nutrient levels (nitrogen, phosphorus, potassium)
- Visual feedback: Healthy plants are vibrant and upright, struggling plants droop or yellow
- Encyclopedia entry appears showing plant's real-world info and care requirements

**Why This is Fun/Engaging:**
- **Detective work:** Players must diagnose what each plant needs by observation
- **Educational:** Learn about real plants and botany through gameplay
- **Satisfying transformation:** Watching wilted plants recover feels rewarding
- **Low-stress:** No timer, no punishment for mistakes—plants never die permanently

**Reference Example:**
- **Stardew Valley:** Plant care loop is relaxing and rewarding
- **Animal Crossing:** Daily check-ins create attachment to your space

**Implementation Notes:**
- Plant health: 4 states (thriving 90-100%, healthy 60-90%, needs attention 30-60%, wilting <30%)
- Visual indicators: Color saturation decreases with health, leaves droop at <50% health
- Diagnostic UI: Clean, minimal overlay showing three need bars (light/water/soil)
- Recovery time: Plants improve within 1-2 in-game days of correct care
- 30+ plant species total, each with unique care profiles based on real botany

---

### Mechanic 2: Environmental Puzzle Solving

**Player Input:**
- **Click and drag mirrors:** Redirect sunlight beams to reach shaded plants
- **Click pipe segments:** Rotate to connect water source to planter beds
- **Adjust dials:** Set temperature zones for different greenhouse wings
- **Mix soil components:** Drag nitrogen/phosphorus/potassium icons to create custom soil

**Game Response:**
- **Light puzzles:** Sunlight beams trace visible paths, illuminate plants when positioned correctly
- **Water puzzles:** Pipes show water flow when connected, planters fill when route is complete
- **Temperature puzzles:** Zone indicators show current temp, plants react to changes
- **Soil puzzles:** Mixing table shows nutrient ratios, plants respond to soil improvements

Each puzzle has:
- Clear goal (e.g., "Direct sunlight to the fern in the corner")
- Visual feedback (beams of light, water flow, temperature colors)
- Multiple valid solutions (encourage creativity)
- No time limit (solve at your own pace)

**Why This is Fun/Engaging:**
- **Gentle challenge:** Puzzles are thoughtful, not stressful
- **Spatial reasoning:** Figuring out mirror angles and pipe routes feels satisfying
- **Creative expression:** Multiple solutions mean players can approach problems their way
- **Immediate feedback:** See results instantly (light reaches plant, water flows)

**Reference Example:**
- **The Witness:** Environmental puzzles without time pressure or punishment
- **A Monster's Expedition:** Cozy puzzle design that teaches through experimentation

**Implementation Notes:**
- **Light puzzles:** Grid-based mirror placement, beams trace 45/90-degree angles
- **Water puzzles:** Pipe segments can rotate 90 degrees, must create closed path from source to destination
- **Temperature puzzles:** Vents can be opened/closed to adjust heat distribution
- **Soil puzzles:** Drag-and-drop interface, visual representation of N-P-K ratios
- Difficulty scales: Early puzzles use 2-3 elements, late puzzles require 6-8 steps

---

### Mechanic 3: Exploration & Discovery

**Player Input:**
- **WASD or arrow keys:** Navigate greenhouse as Sprout (small robot)
- **E key:** Interact with objects (doors, logs, terminals)
- **Tab key:** Open map/plant encyclopedia

**Game Response:**
- **Unlocking new areas:** Completing a greenhouse wing unlocks the next (7 wings total)
- **Finding logs:** Scattered research notes reveal story of scientists who built biodome
- **Discovering rare seeds:** Hidden in corners, require creative puzzle solutions to access
- **Plant encyclopedia growth:** Each new plant species adds entry with real botanical facts

**Why This is Fun/Engaging:**
- **Sense of discovery:** Finding hidden logs and rare seeds feels like uncovering secrets
- **Story revelation:** Logs piece together narrative about why greenhouse exists
- **Collectible satisfaction:** Completing encyclopedia provides completionist goal
- **Pacing variety:** Breaks up puzzle-solving with gentle exploration

**Reference Example:**
- **Firewatch:** Environmental storytelling through found notes
- **Outer Wilds:** Discovery-driven gameplay where learning IS progression

**Implementation Notes:**
- 7 unlockable greenhouse wings (Main Dome, Tropical, Desert, Aquatic, Orchid, Carnivorous, Seed Vault)
- 20-25 scientist logs hidden throughout (tell story of apocalypse and hope)
- 30+ plant encyclopedia entries (each includes real-world plant facts)
- Sprout moves at relaxed pace (no running/rushing—this is cozy!)
- Map gradually fills in as player explores

---

## 3. Mechanic Interactions

**How do your mechanics work together?**

The three mechanics create a **holistic plant care experience**:

- **Care + Puzzles:** Diagnosing plant needs tells you which puzzles to solve (fern needs shade → use mirrors to block direct sun)
- **Puzzles + Exploration:** Solving puzzles in one wing unlocks new areas to explore
- **Exploration + Care:** Discovering new plant species introduces new care challenges
- **All Three Together:** Late-game challenges require exploring to find rare plants, solving complex environmental puzzles, and maintaining balanced care for multiple species

**Do they create interesting combinations or emergent gameplay?**

Yes! Examples:
- **Resource Trade-offs:** Limited sunlight means directing light to one plant shadows another—players must prioritize
- **Chain Reactions:** Adjusting temperature for tropical plants affects nearby desert plants—must balance zones carefully
- **Creative Solutions:** Players discover unintended mirror configurations that work better than "intended" solutions
- **Optimization Opportunities:** Efficient pipe routing can water multiple plants with one solution

**Can players express different playstyles?**

Absolutely:
- **Completionists:** Collect all 30+ plant species, read every log, fill entire encyclopedia
- **Story-Focused:** Focus on main path, unlock just enough to see ending
- **Puzzle Enthusiasts:** Seek out most complex environmental challenges, optimize solutions
- **Casual Gardeners:** Spend time making greenhouse aesthetically beautiful, focus on care over completion

---

## 4. Progression & Difficulty

**How will you introduce mechanics to players?**

- **Mechanic learned first:** Plant Care & Diagnosis (Tutorial, Main Dome Day 1)
- **Mechanic learned second:** Environmental Puzzles—Light (Main Dome Day 2-3)
- **Mechanic learned third:** Exploration & Discovery (Main Dome complete, Tropical Wing unlocks)

**How does challenge increase over time?**

**Main Dome (Tutorial):**
- 5 simple plants (tomato, lettuce, basil—familiar species)
- Basic light puzzles (1-2 mirrors)
- Teaches care loop and UI

**Tropical Wing:**
- 5 new species requiring high humidity
- Introduces water routing puzzles (simple 3-pipe solutions)
- Adds misting systems (timed environmental element)

**Desert Wing:**
- 5 species needing LOW water (opposite of previous wing)
- Light AND water puzzles combined
- Teaches resource scarcity (limited water, must route efficiently)

**Aquatic Lab:**
- 5 water plants (completely different care needs)
- Filtration puzzles (water flow + cleanliness)
- First multi-step puzzles (adjust 3+ variables)

**Orchid Wing:**
- 5 rare, delicate species (highest care requirements)
- Temperature + light + water puzzles combined
- Introduces soil mixing (nutrient customization)

**Carnivorous Wing:**
- 5 unusual species (Venus flytraps, pitcher plants)
- Complex environmental chains (one plant's output feeds another)
- Ecosystem balance puzzles

**Seed Vault (Endgame):**
- 5 extinct species (rarest plants)
- Master-level puzzles requiring ALL mechanics
- Story culminates (decide fate of seeds)

**Sketch 5 levels/challenges:**

### Challenge 1: Main Dome - First Plant

- **Goal:** Diagnose and heal one wilting tomato plant
- **Mechanics Used:** Plant inspection, watering
- **What Player Learns:** UI basics, how to read plant health

### Challenge 2: Main Dome - Light Puzzle

- **Goal:** Use two mirrors to redirect sunlight to shaded fern
- **Mechanics Used:** Plant diagnosis (fern needs indirect light), mirror placement
- **What Player Learns:** Environmental puzzles affect plant health

### Challenge 3: Tropical Wing - Misting System

- **Goal:** Route water pipes to reach 3 tropical plants simultaneously
- **Mechanics Used:** Pipe rotation, water flow logic
- **What Player Learns:** Multi-plant solutions, resource distribution

### Challenge 4: Desert Wing - Shade Management

- **Goal:** Use mirrors to BLOCK excess sunlight from succulents (opposite of previous light puzzles!)
- **Mechanics Used:** Light redirection (creative reversal), diagnosis
- **What Player Learns:** Same mechanics, different applications—think creatively!

### Challenge 5: Seed Vault - Extinct Species Revival

- **Goal:** Revive one extinct plant using perfect light + water + soil + temperature combination
- **Mechanics Used:** ALL mechanics (diagnosis, light, water, temperature, soil, exploration to find rare components)
- **What Player Learns:** Mastery—combining everything for final challenge

---

## 5. Feedback & Rewards

**Immediate Feedback:**

**Visual:**
- **Successful puzzle solution:** Light beams glow brighter, water flows smoothly, plants perk up
- **Plant improvement:** Leaves unfurl, colors become vibrant, flowers bloom
- **Sprout's eye display:** Shows ^_^ when plants healthy, O_O when problem detected, T_T when wilting
- **Environmental changes:** Steam from misters, temperature indicators glow

**Audio:**
- **Puzzle complete:** Gentle chime (nature-inspired, not electronic)
- **Plant thriving:** Soft rustle of leaves, subtle bloom sound
- **Water flow:** Calming water sounds
- **Discovery:** Warm bell tone when finding log or new seed
- **Ambient:** Greenhouse hum, distant birdsong, gentle wind through vents

**Short-Term Rewards:**

- **Daily completion:** Each in-game day ends with summary of plant health (satisfying progress report)
- **Wing completion:** Unlocking new area provides fresh visual space and new challenges
- **Seed collection:** Finding rare seeds adds to collection (visible progress)
- **Log discovery:** Each log unlocks story entry (narrative reward)

**Long-Term Rewards:**

- **Encyclopedia completion:** Filling entire plant encyclopedia (30+ entries)
- **Greenhouse transformation:** Watch barren biodome become lush garden over time
- **Story progression:** Discovering why greenhouse exists and what happened to world
- **Ending choice:** Decision about what to do with seeds (keep safe vs. release to world)
- **Photo mode unlock:** Late-game feature to capture beautiful greenhouse for sharing
- **Aesthetic satisfaction:** Pride in creating beautiful, thriving space

---

## 6. Player Agency & Decisions

**What meaningful choices do players make in your game?**

**Tactical Decisions (moment-to-moment):**

- **Which plant to help first:** When multiple plants need attention, prioritize based on urgency
- **Puzzle approach:** Multiple solutions to environmental puzzles—choose preferred method
- **Resource allocation:** Limited sunlight/water—decide which plants get priority
- **Exploration path:** Which wing to unlock next (after Main Dome, player chooses order)

**Strategic Decisions (long-term planning):**

- **Completionist vs. Story:** Collect everything or focus on main narrative?
- **Wing order:** Unlock Tropical or Desert first? (Different challenges, player choice)
- **Plant specialization:** Focus on mastering one plant type or grow diverse collection?
- **Aesthetic vs. Efficiency:** Arrange greenhouse for beauty or optimal care routing?

**Other Decision Types:**

- **Creative expression:** How to arrange plants, which species to cultivate most
- **Moral choice (Ending):** Keep seeds safe in vault vs. attempt to reseed the dead world (risky but hopeful)

**Why these decisions matter:**

Players shape their experience. Two players might have completely different greenhouses, unlock wings in different orders, and choose different endings. No "wrong" choices—just different paths through the game.

---

## 7. Art & Audio Direction (High-Level)

**Visual Style:**

- **Hand-drawn 2D art** with soft watercolor textures
- **Detailed plant illustrations:** Botanically accurate but stylized (warm, inviting)
- **Warm lighting:** Golden sunbeams, soft shadows, gentle glow from grow-lamps
- **Cozy color palette:** Earthy greens, browns, warm yellows, with pops of flower colors
- **Contrast:** Sterile metal greenhouse structure vs. vibrant organic plants

**Color Palette/Mood:**

- **Main Dome:** Warm yellows and soft greens (welcoming, tutorial space)
- **Tropical Wing:** Lush deep greens, vibrant flowers (rich, humid atmosphere)
- **Desert Wing:** Sandy beiges, dusty oranges, pale succulents (dry, sparse beauty)
- **Aquatic Lab:** Cool blues and greens, shimmering water (tranquil, flowing)
- **Orchid Wing:** Purples, pinks, whites (delicate, elegant)
- **Carnivorous Wing:** Deep reds, unusual shapes (slightly eerie but fascinating)
- **Seed Vault:** Cold blues and grays, preserved specimens (archival, important)

**Overall mood:** Warm, peaceful, melancholic hope (beautiful but tinged with loss)

**Audio Style:**

- **Ambient music:** Gentle acoustic guitar, soft piano, nature-inspired soundscapes
- **No harsh sounds:** Everything is soft, calming, meditative
- **Dynamic audio:** Music swells slightly when discovering story, quiets during puzzles
- **Nature sounds:** Rustling leaves, dripping water, distant birdsong (even though world outside is dead—these are memories)

**Key Visual/Audio References:**

- **Visual:** Gris (watercolor beauty), Spiritfarer (cozy hand-drawn art), botanical illustration books
- **Audio:** Stardew Valley (calm ambient music), A Short Hike (peaceful exploration), Eastshade (nature-focused soundscapes)

---

## 8. Technical Requirements

**Target Platform(s):**

- **Primary:** PC (Windows, macOS, Linux via Steam/Itch.io)
- **Secondary:** Nintendo Switch (perfect for cozy handheld experience)
- **Stretch:** Mobile/tablet (touch controls work well for puzzle interactions)

**Game Engine:**

- **Godot 4.x** or **Unity** (both handle 2D point-and-click well)
- **Why Godot:** Free, excellent 2D tools, easy UI systems
- **Why Unity alternative:** Larger asset store for plant sprites if team needs pre-made art

**Target Development Time:**

- **MVP (Main Dome only):** 3-4 months for beginner team
- **Full game (7 wings):** 8-10 months with iterative wing releases

**MVP Scope:**

**What's in the MVP:**
- Main Dome only (5 plant species, 10 simple puzzles)
- Basic care mechanics (water + light only, no soil/temp)
- Simple story (10 logs explaining setup)
- One ending (discover that other wings exist)
- Hand-drawn art for 5 plants (or placeholder sprites)
- Calming ambient music (royalty-free)

**What's NOT in MVP (added later):**
- Wings 2-7 (post-launch content updates)
- Soil and temperature mechanics (add in Wing 2)
- Photo mode
- Complex multi-step puzzles
- Full encyclopedia (start with 5 plants, expand to 30+)

**Why this scope works:**
- MVP is complete, cozy experience (20-30 minutes)
- Can gather feedback on core loop before building more content
- Each wing is modular (add as separate updates)
- Art requirements are manageable (5 detailed plants vs. 30)

---

## 9. Balancing & Difficulty Considerations

**Target Difficulty Level:**

**Easy to Medium—Cozy, Not Stressful**

- Puzzles are thoughtful but never frustrating
- No time limits, no fail states
- Anyone can complete the game (no gatekeeping)

**How will you ensure fair challenge?**

- **Tutorial integration:** First 3 puzzles teach mechanics explicitly with on-screen hints
- **Visual telegraphing:** Puzzles always show goal clearly (light beam should reach HERE)
- **Hint system:** If player spends 5+ minutes on puzzle, optional hint appears
- **No punishment:** Wrong solutions just don't work—plants don't die, no setbacks
- **Gradual complexity:** Early puzzles use 2-3 elements, late puzzles use 5-6 (but taught incrementally)

**Will you include accessibility options?**

**Yes:**
- **Colorblind modes:** Alternative visual indicators for plant health (not just color)
- **Text size options:** Scalable UI for readability
- **Puzzle skip option:** If player truly stuck, can skip puzzle (doesn't break progression)
- **Auto-solve hints:** Toggle that shows one valid solution (for players who want relaxation, not challenge)
- **No timer:** Game never rushes player

**How will you handle player frustration?**

- **Forgiving design:** Plants recover quickly from neglect (1-2 days), never die permanently
- **Encouragement:** Sprout's eye display shows positive emotions, gentle notifications
- **Varied activities:** If stuck on puzzle, can explore or tend other plants instead
- **Difficulty is OPTIONAL:** Main path is easy, completionist content (all 30 plants) offers harder challenges
- **Tone:** Game's narrative and UI language is always encouraging, never judgmental

---

## 10. Revision Log

> 💡 **Living Document:** Shows how Greenhouse Guardian's design evolved.

| Date | Change Made | Reason |
|------|-------------|---------|
| Nov 2025 | Initial GDD created | Formalized design after concept doc |
| (Future) | Reduced Main Dome from 7 to 5 plants | Playtesting showed 7 was overwhelming for tutorial |
| (Future) | Added hint system | Testers got stuck on water puzzles, needed optional help |
| (Future) | Removed plant death | Original design let plants die—testers found it stressful, not cozy |

---

## 11. Next Steps

**Before starting development (Chapter 3):**

- [x] All 3 core mechanics fully documented
- [x] Progression outlined (7 wings sketched)
- [x] Feedback systems defined
- [x] MVP scope clearly defined
- [ ] Shared with peer for feedback (would do before actual dev)

**Ready to move to Chapter 3?**

- [x] I can explain each mechanic in 30 seconds
- [x] I know which mechanic players learn first (plant care)
- [x] I have a plan for how difficulty increases (wing by wing)
- [x] I'm excited to start building!

---

## Additional Notes for Students

**How does Greenhouse Guardian differ from Pixel Quest?**

**Genre determines mechanics:**
- **Pixel Quest (Platformer):** Fast reflexes, precision timing, mastery through repetition
- **Greenhouse Guardian (Puzzle-Sim):** Slow observation, thoughtful solutions, relaxation

**Difficulty philosophy:**
- **Pixel Quest:** Hard but fair—designed to challenge skilled players (with assist mode for accessibility)
- **Greenhouse Guardian:** Easy to medium—designed for relaxation and anyone to complete

**Progression:**
- **Pixel Quest:** Linear zones unlocked by completing previous zone
- **Greenhouse Guardian:** After tutorial, player chooses wing order (more player freedom)

**Feedback:**
- **Pixel Quest:** Immediate, intense (death = screen flash, instant respawn)
- **Greenhouse Guardian:** Gentle, gradual (plants improve slowly over in-game days)

**Player motivation:**
- **Pixel Quest:** "I want to overcome this challenge and master the mechanics"
- **Greenhouse Guardian:** "I want to create a beautiful space and learn the story"

**BOTH ARE VALID DESIGNS!** Choose mechanics that fit YOUR game's genre and goals.

**What makes Greenhouse Guardian's mechanics design strong?**

1. **Three mechanics serve different needs:**
   - Care = core loop (what you do most)
   - Puzzles = engagement (prevent monotony)
   - Exploration = pacing (breaks up puzzle-solving)

2. **Mechanics reinforce theme:**
   - Caring for plants = preservation and hope
   - Puzzles = using technology to help nature
   - Discovery = uncovering lost knowledge

3. **No conflicting design goals:**
   - We want cozy → no timers, no deaths, no stress
   - We want thoughtful → puzzles have depth but no pressure
   - We want accessible → hint systems, forgiving design

4. **Modular content:**
   - Each wing is self-contained
   - Can ship Main Dome alone (MVP)
   - Add wings incrementally based on feedback

5. **Educational bonus:**
   - Players learn real botany
   - Plant care is based on actual species
   - Encyclopedia entries add value beyond gameplay

**Use this example if YOUR game is:**
- Puzzle-focused
- Story-driven
- Cozy/relaxing
- Educational
- Accessible to non-gamers

---

**Document Version:** 1.0
**Last Updated:** November 2025
**Status:** Complete (Alternate example for workshop students)

**Next Step for Students:** Compare this to Pixel Quest GDD. Notice how the SAME template works for DIFFERENT genres. Now fill out YOUR template for YOUR game!
