# Chapter 2 Quick Reference - Game Mechanics & Design

**SLCC Game Development Workshop - Chapter 2 Cheat Sheet**

> 💡 **Print this!** Keep it handy while designing your game mechanics. All the key concepts from Chapter 2 in one page.

---

## Core vs Secondary Mechanics

**Core Mechanics:** Essential to gameplay, used constantly, define your game

- **Example (Platformer):** Jump, run, wall-climb
- **Example (Puzzle):** Move objects, activate switches, combine items
- **Example (Strategy):** Build units, gather resources, attack

**Secondary Mechanics:** Support core mechanics, used occasionally, add variety

- **Example (Platformer):** Double-jump power-up, shop system, map screen
- **Example (Puzzle):** Hint system, inventory management, dialogue choices
- **Example (Strategy):** Diplomacy, tech tree, hero abilities

**Rule of Thumb:** Start with **3 core mechanics MAX** for your first game!

---

## Four Types of Player Agency

**1. Tactical Decisions (Moment-to-Moment)**
- Split-second choices during gameplay
- Example: "Do I jump now or wait for the platform?"
- Example: "Which enemy do I attack first?"

**2. Strategic Decisions (Long-Term Planning)**
- Choices that affect future gameplay
- Example: "Should I upgrade health or damage?"
- Example: "Which path do I explore first?"

**3. Moral Decisions (Values-Based)**
- Choices reflecting player's ethics/personality
- Example: "Save the village or take the treasure?"
- Example: "Tell the truth or lie to the NPC?"

**4. Creative Decisions (Expression)**
- Choices about aesthetics/style, no "correct" answer
- Example: "How do I decorate my base?"
- Example: "Which character class matches my playstyle?"

**Your game doesn't need ALL four!** Focus on the types that fit your genre.

---

## Flow State (Challenge vs. Skill)

```
High Challenge
      │
  A N X I E T Y
      │
─────┼────── (Perfect Balance = FLOW)
      │
  B O R E D O M
      │
Low Challenge
      │
    Low Skill ───────────── High Skill
```

**Flow State = When challenge matches player skill**

- Too easy = boredom (player disengages)
- Too hard = anxiety/frustration (player quits)
- Just right = flow (time flies, player is immersed)

**How to maintain flow:**
- Start easy, increase difficulty gradually
- Teach mechanics before testing mastery
- Offer difficulty options (assist modes, hard modes)
- Watch playtesting—adjust based on where players struggle

---

## Three Types of Progression

**1. Level-Based Progression**
- Players unlock new areas/content by completing previous content
- Example: Beat World 1 → unlock World 2
- **Pro:** Clear goals, structured experience
- **Con:** Can feel linear/restrictive

**2. Skill-Based Progression**
- Players improve through mastering mechanics (no stat upgrades)
- Example: Celeste, Super Meat Boy—you get better, character doesn't
- **Pro:** Skill mastery feels rewarding
- **Con:** Can frustrate less skilled players (include assist modes!)

**3. Unlock-Based Progression**
- Players gain new abilities/items that open new paths
- Example: Metroidvanias—get double-jump, access high areas
- **Pro:** Encourages exploration and backtracking
- **Con:** Can feel gated if unlocks are far apart

**You can combine types!** Most games use 2-3 progression systems.

---

## Balancing Principles Checklist

When designing mechanics, ask yourself:

- [ ] **Is this mechanic fun on its own?** (Not just useful, but enjoyable)
- [ ] **Does it interact with other mechanics?** (Creates depth and combos)
- [ ] **Can I explain it in 30 seconds?** (Not too complex)
- [ ] **Will players use it regularly?** (Not a one-off gimmick)
- [ ] **Does it fit my game's theme?** (Reinforces story/setting)
- [ ] **Is there counterplay/strategy?** (Not just a "win button")
- [ ] **Can I teach it in one level/encounter?** (Not overwhelming)
- [ ] **Does it scale with difficulty?** (Stays relevant late-game)

If you answered "no" to more than 2 questions, reconsider that mechanic!

---

## Feedback Types

**Immediate Feedback (Instant Response)**
- What happens the MOMENT player acts
- **Visual:** Screen shake, particle effects, animations
- **Audio:** Sound effects (jump sound, hit sound, collect sound)
- **Haptic:** Controller rumble (if applicable)
- **Why it matters:** Confirms player's action registered

**Short-Term Feedback (Seconds to Minutes)**
- Rewards for small accomplishments
- **Examples:** Checkpoints, level completion, collectibles, combo counters
- **Why it matters:** Keeps player motivated moment-to-moment

**Long-Term Feedback (Minutes to Hours)**
- Rewards for sustained play
- **Examples:** Story progression, ability unlocks, achievement notifications
- **Why it matters:** Provides sense of overall progress

**Design tip:** Layer all three! Every action should have immediate feedback, contribute to short-term goal, and advance long-term progression.

---

## Reward Types

**Intrinsic Rewards (Internal Satisfaction)**
- Mastery (getting better at the game)
- Curiosity (learning lore, exploring world)
- Creativity (expressing yourself through gameplay)
- Challenge (overcoming difficult obstacles)

**Extrinsic Rewards (External Prizes)**
- Points/scores
- Collectibles (coins, stars, achievements)
- Unlockables (new characters, skins, levels)
- Leaderboards/rankings

**Best games combine both:**
- **Celeste:** Intrinsic (mastering movement) + Extrinsic (strawberries to collect)
- **Portal:** Intrinsic (solving puzzles) + Extrinsic (story progression, cake!)
- **Stardew Valley:** Intrinsic (creative farming) + Extrinsic (completing bundles)

**Don't rely on extrinsic rewards alone!** If gameplay isn't fun without points, redesign mechanics.

---

## GDD Section Checklist

When filling out your Simplified GDD, include:

- [ ] **Game Overview** (genre, pitch, core loop)
- [ ] **3 Core Mechanics** (input, response, why it's fun, reference examples)
- [ ] **Mechanic Interactions** (how they work together)
- [ ] **Progression Plan** (how player learns mechanics, 3-5 level sketches)
- [ ] **Feedback Systems** (immediate, short-term, long-term rewards)
- [ ] **Player Decisions** (tactical, strategic, other)
- [ ] **Art/Audio Direction** (high-level vision, not final assets)
- [ ] **Technical Requirements** (platform, engine, timeline, MVP scope)
- [ ] **Balancing Notes** (difficulty level, accessibility options)
- [ ] **Revision Log** (track changes as design evolves)

**Your GDD should be 2-5 pages, not 50!** This is simplified for beginners.

---

## Common Design Pitfalls to Avoid

**1. Too Many Mechanics**
- ❌ Problem: 7+ core mechanics overwhelms players
- ✅ Solution: Start with 3 MAX, add more only if needed

**2. Mechanics Don't Interact**
- ❌ Problem: Each mechanic is isolated, no synergy
- ✅ Solution: Design mechanics that combine (Portal = portal + physics)

**3. Unclear Feedback**
- ❌ Problem: Player doesn't know if action worked
- ✅ Solution: Clear visual/audio confirmation for every action

**4. Difficulty Spikes**
- ❌ Problem: Level 3 is way harder than Level 2
- ✅ Solution: Gradual difficulty curve, teach before testing

**5. No Player Choice**
- ❌ Problem: Only one way to solve every challenge
- ✅ Solution: Multiple valid approaches (aggressive vs. defensive, fast vs. careful)

**6. Ignoring Accessibility**
- ❌ Problem: "Git gud" mentality alienates players
- ✅ Solution: Include assist modes (Celeste-style) for broader audience

**7. Designing Before Prototyping**
- ❌ Problem: Spending months on GDD without testing if it's fun
- ✅ Solution: Prototype core mechanic ASAP, iterate based on playtesting

**8. Feature Creep**
- ❌ Problem: Adding more and more mechanics/content without finishing MVP
- ✅ Solution: Define MVP scope, stick to it, add more AFTER v1.0 ships

---

## Top 5 Mechanics Design Resources

**1. Game Maker's Toolkit (YouTube)**
- Mark Brown's analysis of game mechanics
- Series: "How Game Designers Solved [Problem]"
- **Watch:** "Celeste's Assist Mode" and "What Makes a Good Puzzle?"

**2. The Art of Game Design (Book by Jesse Schell)**
- 100+ "lenses" for evaluating game design
- Chapter 10: Mechanics (essential reading)

**3. Flow: The Psychology of Optimal Experience (Book by Mihaly Csikszentmihalyi)**
- Science behind why games feel good
- Understanding flow state for better difficulty balancing

**4. GDC Talks (Free on YouTube)**
- **Search:** "Celeste difficulty design GDC"
- **Search:** "Portal 2 puzzle design GDC"
- **Search:** "Balancing multiplayer games GDC"

**5. Playtest Early and Often**
- **No book/video replaces real playtesting**
- Watch people play your prototype
- Note where they struggle, where they smile
- Iterate based on observation, not assumptions

---

## Key Formulas to Remember

**Core Gameplay Loop:**
```
[Player Action] → [Game Response] → [Reward/Consequence] → [Repeat]
```

**Balanced Challenge:**
```
Challenge Level ≈ Player Skill Level = Flow State
```

**Mechanic Value:**
```
Fun to Use + Useful + Interacts with Other Mechanics = Strong Mechanic
```

**Difficulty Curve:**
```
Teach Mechanic A → Master A → Introduce B → Combine A+B → Master Both → Add C
```

---

## Before Moving to Chapter 3

**Can you answer these questions about YOUR game?**

1. What are my 3 core mechanics?
2. How do they interact/combine?
3. What does the player DO in the first 30 seconds?
4. How does difficulty increase over time?
5. What rewards keep players engaged?
6. What decisions do players make?
7. What's my MVP scope (minimum shippable version)?

**If you can answer all 7, you're ready to start building!**

---

## Quick Decision Tree: Is This Mechanic Worth Adding?

```
Is it fun to use repeatedly?
    ├─ NO → Cut it or redesign
    └─ YES → Does it interact with existing mechanics?
            ├─ NO → Does it add enough variety to justify?
            │      ├─ NO → Cut it (feature creep)
            │      └─ YES → Keep but test heavily
            └─ YES → Does it fit the game's theme/genre?
                    ├─ NO → Rethink or save for different game
                    └─ YES → **ADD IT!**
```

---

## Parting Wisdom

> "A designer knows they have achieved perfection not when there is nothing left to add, but when there is nothing left to take away."
> — Antoine de Saint-Exupéry (adapted for game design)

**Start simple. Add complexity only when needed. Playtest constantly. Iterate fearlessly.**

---

**Chapter 2 Complete!** Ready for Chapter 3: Development Tools & Getting Started

**Document Version:** 1.0 | **Created for:** SLCC Game Development Workshop
**Print-Friendly:** Yes | **Page Count:** 1-2 pages (depending on print size)
