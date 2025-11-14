# Chapter 3.5: Understanding Assets and Importing
**Target Runtime:** 11-12 minutes
**Script Word Count:** ~1,650 words
**Key Topics:**
- What assets are and types you'll use
- Where to find free assets (legally and safely)
- Importing assets into Godot
- Importing assets into Unity (with pixel-art configuration)

---

## HOOK (0:00-0:15)

[VISUAL: Empty gray game scene, lifeless and boring]

**[Dramatic, setting up the problem]**

This is your game right now. Empty. Gray. Lifeless.

[VISUAL: Transformation - sprites, music, and effects appearing, game coming alive with color and personality]

And this is your game **after** you add assets. Vibrant. Alive. **Playable.**

**[Exciting, energetic]**

Assets are the **building blocks** of your game's look and feel—sprites, sounds, music, fonts. They're what turn your empty project into something people actually want to play.

Today, we're learning **how to find free assets** and **import them** into both Godot and Unity.

Your game is about to get **way** more interesting. Let's go!

---

## INTRO (0:15-1:00)

[VISUAL: Title card - "Chapter 3.5: Understanding Assets and Importing"]

**[Welcoming, setting clear objectives]**

Welcome back! You know your engine's interface. You can navigate the panels. Now it's time to add the **fun stuff**—visual and audio content.

[VISUAL: Montage of asset types - sprites, sounds, fonts appearing]

Today we're covering:
- **What assets are** and the types you'll use most
- **Where to find free assets** (legally and safely—licenses matter!)
- **How to import into Godot**—drag-and-drop simplicity
- **How to import into Unity**—plus critical settings for pixel art
- **How to organize your project** from day one

[VISUAL: Chapter roadmap with current location highlighted]

By the end of this video, you'll have **your first sprite imported** and displayed in your game. This is where it starts feeling **real**.

Let's start with the basics: **What even are assets?**

---

## MAIN CONTENT (1:00-10:00)

### What Are Assets? (1:00-2:15)

[VISUAL: Animated definition appearing with examples]

**[Clear, foundational teaching]**

An **asset** is any external file you bring into your project to make your game come alive.

[VISUAL: Icons appearing for each asset type]

**Assets include:**
- **Sprites** (2D images for characters, environments, objects)
- **Audio files** (sound effects, background music)
- **Fonts** (text styling for UI, menus, dialogue)
- **Scripts** (code files that define game logic)
- **Animations** (sprite sheets, animated sequences)

**[Key distinction]**

[VISUAL: Diagram showing asset file vs instance]

**Important distinction:**
- **Assets (files)** live in your project folder (like `Sprites/player.png`)
- **Objects in your scene** are *instances* of those assets (a Player GameObject using player.png)

Think of it like this: If you have a photo of a tree—that's the **asset**. You can place 50 copies of that tree in your level—those are **instances**. One asset file, many objects from it.

**[Quick overview of asset types]**

[VISUAL: Asset type examples appearing]

For 2D games like Pixel Quest, you'll mostly use:

**1. Sprites (PNG/JPG images)**
- Characters, enemies, platforms, backgrounds, UI buttons

**2. Tilemaps**
- Collections of small tiles (16x16, 32x32 pixels) for building levels efficiently

**3. Audio (WAV/OGG files)**
- Sound effects (jump, collect, hit) and music (looping background tracks)

**4. Fonts (TTF/OTF files)**
- Text styling for menus, dialogue, tutorials

Let's talk about **where to get these for free**.

---

### Where to Find Free Assets (2:15-4:15)

[VISUAL: "Free Asset Sites" title card]

**[Enthusiastic, sharing resources]**

You don't have to create every asset yourself! The game dev community shares **tons** of free resources.

**[Important legal note, serious tone]**

But—and this is critical—**"free" doesn't always mean "do whatever you want."** Licenses matter. We'll cover that too.

**Top Free Asset Sites:**

[VISUAL: Website logos and screenshots appearing for each]

**1. Kenney.nl**

This is my **favorite** for beginners.

- **What it is:** Huge collection by one artist (Kenney Vleugels)
- **License:** CC0 (public domain)—use freely, no attribution required!
- **Best for:** Consistent art style, tilesets, UI elements, sounds
- **Why it's amazing:** All free, no strings attached. High quality. Beginner-friendly.

[VISUAL: Kenney asset pack examples - platformer sprites, UI buttons]

**Kenney packs perfect for Pixel Quest:**
- "1-Bit Pack" (monochrome pixel art)
- "Abstract Platformer" (simple shapes for platforms)
- "Digital Audio" (retro SFX)

**2. OpenGameArt.org**

- **What it is:** Massive library of free game assets (sprites, music, SFX)
- **Licenses:** Mostly CC0, CC-BY (attribution required), GPL
- **Best for:** 2D sprites, pixel art, tilesets

[VISUAL: OpenGameArt interface showing search results]

**How to use:**
1. Search for what you need (e.g., "platformer character")
2. **Check the license** (read carefully!)
3. Download
4. Give credit if required (usually in game credits or README)

**3. itch.io (Game Assets Section)**

[VISUAL: itch.io asset page]

- **What it is:** Indie marketplace with free and paid asset packs
- **Licenses:** Varies—always check individual listings
- **Best for:** Pixel art, soundtracks, asset bundles

Filter by "Free" and tags like "pixel art," "2D," "platformer."

**4. Freesound.org**

[VISUAL: Freesound interface]

- **What it is:** Collaborative database of free sound effects
- **Licenses:** CC0, CC-BY (check individual sounds)
- **Best for:** Jump sounds, hit effects, ambient noise, glitch SFX for Pixel Quest

**5. Incompetech.com (Music)**

[VISUAL: Incompetech music library]

- **What it is:** Royalty-free music by Kevin MacLeod
- **License:** CC-BY (attribution required—but Kevin provides exact text to copy)
- **Best for:** Background music for all genres

**[Critical section on licenses]**

[VISUAL: License comparison table appearing]

**Understanding Licenses (Super Important!)**

Not all "free" assets are truly free. Here's what licenses mean:

| License | Meaning | Commercial OK? | Attribution? |
|---------|---------|----------------|--------------|
| **CC0 (Public Domain)** | Do whatever you want | ✅ Yes | ❌ No (but nice to credit anyway) |
| **CC-BY** | Use freely, credit the creator | ✅ Yes | ✅ Yes (include creator's name) |
| **CC-BY-NC** | Use freely, non-commercial only | ❌ No (hobbyist/student only) | ✅ Yes |

[VISUAL: Warning icon appearing]

**Rule of thumb:**
- **For student projects:** CC-BY and CC-BY-NC are fine (just credit creators)
- **For commercial games:** Stick to CC0 and CC-BY only

**Always create a CREDITS.txt file** in your project listing every asset and its creator. Keeps you legal and shows respect.

---

### Importing Assets in Godot (4:15-6:15)

[VISUAL: Godot logo with "Importing Assets"]

**[Practical, step-by-step demonstration]**

Let's import your first asset in Godot!

**[Screen recording starts - Godot project open]**

**Step 1: Download an Asset**

For this demo, let's say you downloaded `bit_character.png`—a sprite of Bit, the Pixel Quest player character.

[VISUAL: Example sprite file shown]

**Step 2: Import into Godot (Drag-and-Drop)**

[VISUAL: Screen recording showing drag-and-drop]

1. Open Godot and your project
2. Locate the **FileSystem Dock** (bottom-left)
3. Open your file explorer (Windows Explorer, macOS Finder) and find `bit_character.png`
4. **Drag the file** from your file explorer into the FileSystem Dock (into `res://Sprites/` if you created that folder)
5. Godot **automatically imports it**!

**That's it.** Seriously. Godot makes this super simple.

**Step 3: Verify Import**

[VISUAL: FileSystem Dock showing imported sprite]

In the FileSystem Dock, you should see:
- `bit_character.png` (with a thumbnail preview)
- `bit_character.png.import` (Godot's metadata file—**don't delete this!**)

**Step 4: Configure Import Settings (Critical for Pixel Art!)**

[VISUAL: Import settings panel appearing]

1. Click `bit_character.png` in the FileSystem Dock
2. Look at the **Import** tab (top area, next to Scene/Import/Node tabs)
3. You'll see import settings:
   - **Filter:** Change to **Nearest** (NOT Linear!)
   - Why? **Linear makes pixel art blurry.** Nearest keeps it sharp.
4. Click **"Reimport"**

[VISUAL: Side-by-side comparison - Linear (blurry) vs Nearest (sharp)]

**This is critical for pixel art games!**

**Step 5: Use the Asset in Your Scene**

[VISUAL: Creating Sprite2D and assigning texture]

1. In the **Scene Dock**, click the **"+"** icon (Add Node)
2. Search for **Sprite2D** → Create
3. Select the Sprite2D node
4. In the **Inspector** (right panel), find the **Texture** property
5. **Drag** `bit_character.png` from FileSystem Dock onto the **Texture** field
6. **The sprite appears in the Viewport!**

[VISUAL: Sprite appearing in viewport, celebratory animation]

**Success!** You've imported and used your first asset in Godot!

---

### Importing Assets in Unity (6:15-8:30)

[VISUAL: Unity logo with "Importing Assets"]

**[Same energy, equal treatment for Unity]**

Now let's import in Unity!

**[Screen recording starts - Unity project open]**

**Step 1: Download an Asset**

Same asset: `bit_character.png`.

**Step 2: Import into Unity (Drag-and-Drop)**

[VISUAL: Screen recording showing drag-and-drop]

1. Open Unity and your project
2. Locate the **Project Window** (bottom panel)
3. Make sure you're in the **Assets** folder
4. Open your file explorer and find `bit_character.png`
5. **Drag the file** into the Project Window (into `Assets/Sprites/` if you created that folder)
6. Unity **automatically imports it**!

**Step 3: Verify Import**

[VISUAL: Project Window showing imported sprite]

In the Project Window, you should see:
- `bit_character.png` (with thumbnail)
- `bit_character.png.meta` (Unity's metadata file—**never delete this!**)

The `.meta` file tracks connections between assets. If you delete it, Unity loses references and things break.

**Step 4: Configure Import Settings (ESSENTIAL for Pixel Art!)**

[VISUAL: Inspector showing import settings]

**This step is critical in Unity.** Default settings are often wrong for pixel art.

1. Click `bit_character.png` in the Project Window
2. Look at the **Inspector** (right panel)—it now shows **Import Settings**
3. Change these settings:
   - **Texture Type:** Sprite (2D and UI) *(should be default)*
   - **Sprite Mode:** Single
   - **Pixels Per Unit:** 16 or 32 *(depends on sprite size—experiment)*
   - **Filter Mode:** **Point (no filter)** ← **CRITICAL!**
   - **Compression:** None *(keeps quality high)*
4. Click **"Apply"** (bottom-right)

[VISUAL: Filter Mode dropdown highlighted - "Point (no filter)" selected]

**If you leave Filter Mode on "Bilinear" (default), your pixel art will look blurry and terrible.**

[VISUAL: Side-by-side comparison - Bilinear (blurry) vs Point (sharp)]

**Always use Point (no filter) for pixel art!**

**Step 5: Use the Asset in Your Scene**

[VISUAL: Dragging sprite into Scene View]

1. **Drag** `bit_character.png` from the Project Window into the **Scene View** (or Hierarchy)
2. Unity automatically creates a **GameObject** with a **SpriteRenderer** component
3. **The sprite appears in the scene!**

[VISUAL: Sprite appearing in scene, celebratory animation]

**Alternatively** (more manual):
1. Hierarchy → Right-click → **2D Object → Sprite**
2. Select the new GameObject
3. Inspector → **Sprite Renderer** component → **Sprite** field
4. Click the circle icon next to "Sprite" → Select `bit_character.png`

**Success!** Your first Unity asset imported!

---

### Organizing Your Assets (8:30-9:30)

[VISUAL: Organized vs disorganized folder comparison]

**[Serious, this is important advice]**

**Critical lesson:** Don't dump all files in the root folder. **Organize from day one!**

**[Showing recommended structures]**

**Recommended Folder Structure (Godot):**

[VISUAL: Godot folder tree appearing]

```
res://
├── Scenes/
│   ├── main.tscn
│   └── levels/
├── Scripts/
│   ├── player_movement.gd
│   └── collectible.gd
├── Sprites/
│   ├── characters/
│   ├── environment/
│   └── ui/
├── Audio/
│   ├── sfx/
│   └── music/
└── Fonts/
```

**Recommended Folder Structure (Unity):**

[VISUAL: Unity folder tree appearing]

```
Assets/
├── Scenes/
├── Scripts/
├── Sprites/
│   ├── Characters/
│   ├── Environment/
│   └── UI/
├── Audio/
│   ├── SFX/
│   └── Music/
├── Prefabs/
└── Fonts/
```

**[Showing the difference it makes]**

**Scenario: Organized project**
- Need to update player sprite?
- Go to `Sprites/Characters/`
- Find `bit_character.png` immediately
- Update it, done in 30 seconds

**Scenario: Disorganized project**
- Root folder has 50+ files mixed together
- Scroll, search, can't remember filename
- 10 minutes wasted, frustration building

**Start organized. Future-you will thank present-you.**

---

## RECAP (9:30-10:15)

[VISUAL: Summary with key points]

**[Clear, confident summary]**

Let's recap what you learned:

- **Assets** are external files (sprites, audio, fonts) that bring your game to life
- **Free asset sources:** Kenney.nl (best for beginners), OpenGameArt, itch.io, Freesound, Incompetech
- **Licenses matter:** Always check CC0, CC-BY, CC-BY-NC—read the rules
- **Godot importing:** Drag-drop into FileSystem Dock, set **Filter: Nearest** for pixel art
- **Unity importing:** Drag-drop into Project Window, set **Filter Mode: Point (no filter)** for pixel art
- **Organize assets:** Create folder structure (Sprites/, Audio/, Scripts/) from day one

[VISUAL: Imported sprite appearing in both Godot and Unity side-by-side]

You now know how to find, import, and organize assets! Your game can finally have visuals and sounds.

---

## CALL-TO-ACTION (10:15-11:00)

[VISUAL: Presenter on camera, encouraging action]

**[Motivational, clear homework]**

Your homework: **Import your first asset!**

[VISUAL: Homework checklist appearing]

1. Go to Kenney.nl or OpenGameArt
2. Download a simple sprite (character or platform tile)
3. Import it into your engine (Godot or Unity)
4. **Configure the filter settings** (Nearest in Godot, Point in Unity)
5. Display it in your scene using Sprite2D (Godot) or SpriteRenderer (Unity)

**See your sprite on screen? Congratulations!** You just added visual content to your game.

**Next up:** Version Control Basics with Git! This section is **optional** but highly recommended. We'll show you how to back up your work so you never lose progress to a crash or mistake.

[VISUAL: Git/GitHub preview]

We'll cover:
- What version control is and why it matters
- The five Git commands you actually need
- Setting up GitHub for cloud backup
- GUI alternatives if you hate terminal commands

**[Encouraging, acknowledging progress]**

You're making **amazing progress**. You've designed your game, installed your engine, toured the interface, and now imported assets.

You're **so close** to having a working project. Let's keep going!

**[End screen with links to Kenney.nl, OpenGameArt, next video, community Discord]**

---

**[END OF SCRIPT - Runtime: ~11 minutes]**
