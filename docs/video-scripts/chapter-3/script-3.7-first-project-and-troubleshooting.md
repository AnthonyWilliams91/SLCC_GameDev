# Chapter 3.7: Creating Your First Project and Troubleshooting
**Target Runtime:** 10-11 minutes
**Script Word Count:** ~1,450 words
**Key Topics:**
- Creating a properly configured project in Godot
- Creating a properly configured project in Unity
- Essential project settings for pixel-art games
- Common troubleshooting issues and solutions

---

## HOOK (0:00-0:15)

[VISUAL: Empty project template transforming into a vibrant game]

**[Triumphant, celebratory energy]**

This is it. The moment where everything you've learned comes together.

[VISUAL: Montage of Chapter 3 journey - engine installation, interface tour, asset importing]

You've chosen your engine. Installed your tools. Toured the interface. Imported assets. Set up version control.

**Now you're going to create your first real project.**

[VISUAL: "Press Play" button appearing, game launching]

By the end of this video, you'll have a **working project ready for development**. Pixel Quest—or your game—is about to become **real**.

Let's build something!

---

## INTRO (0:15-0:45)

[VISUAL: Title card - "Chapter 3.7: Creating Your First Project and Troubleshooting"]

**[Excited, acknowledging the milestone]**

Welcome to the **final video of Chapter 3**! Let's take a moment to appreciate how far you've come:

[VISUAL: Checklist appearing with items checking off]

✅ Learned what game engines are and why they matter
✅ Compared Godot and Unity and chose your path
✅ Installed your engine successfully
✅ Toured the interface and learned navigation
✅ Imported your first assets
✅ Set up version control

**Now it's time to create your project.**

[VISUAL: Roadmap showing current final step]

Today we're covering:
- Creating a Godot project with proper settings
- Creating a Unity project with proper settings
- Configuring for pixel-art games
- Importing your first sprite and testing
- Troubleshooting common first-project issues

By the end, you'll have a **blank canvas ready for painting**. Let's go!

---

## MAIN CONTENT (0:45-9:00)

### Creating Your First Godot Project (0:45-3:45)

[VISUAL: Godot logo with "Project Creation Guide"]

**[Clear, step-by-step walkthrough]**

Let's create a Godot project from scratch with the right settings!

**[Screen recording starts - Godot Project Manager]**

**Step 1: Open Godot Project Manager**

[VISUAL: Godot Project Manager window]

1. Launch Godot
2. The **Project Manager** window opens
3. Click **"New Project"** button (top-right)

**Step 2: Configure Project Settings**

[VISUAL: New Project dialog with fields highlighted]

A dialog appears. Fill in:

- **Project Name:** "Pixel Quest" (or your game's name)
- **Project Path:** Click **"Browse"** → Navigate to where you want to save (e.g., `Documents/Godot Projects/`)
  - Create a new folder: **PixelQuest** (no spaces—use CamelCase or underscores)
- **Renderer:** Choose **"Compatibility"** (OpenGL 3.0)
  - Why? Best for 2D games, runs on older hardware, most stable

Click **"Create & Edit"**

[VISUAL: Godot Editor opening]

The editor loads! You're in!

**Step 3: Configure Project Settings for Pixel Art**

[VISUAL: Project Settings window]

Go to **Project → Project Settings** (top menu).

**Setting 1: Window Size**

1. Navigate to: **Display → Window**
2. Set:
   - **Viewport Width:** 640
   - **Viewport Height:** 360
   - (16:9 aspect ratio, great for pixel art—scales to 1920x1080)
3. **Stretch → Mode:** canvas_items (scales pixel art properly)
4. **Stretch → Aspect:** Keep (maintains aspect ratio)

**Setting 2: Pixel-Perfect Rendering**

[VISUAL: Rendering settings highlighted]

1. Navigate to: **Rendering → Textures**
2. **Default Texture Filter:** Set to **Nearest** (NOT Linear!)
   - This makes sprites sharp and pixelated, no blurring

Click **"Close"**

**Step 4: Save Your Main Scene**

[VISUAL: Creating and saving first scene]

1. In the **Scene Dock** (left), click **"2D Scene"** (creates a Node2D as root)
2. Right-click Node2D → **Rename** → Type: **Main**
3. **Scene → Save Scene As...** → Name: **main.tscn**
4. Save in `res://Scenes/` (create folder if needed)

Your first scene is saved!

**Step 5: Create Folder Structure**

[VISUAL: FileSystem Dock showing organized folders]

In the **FileSystem Dock** (bottom-left), create folders:

1. Right-click `res://` → **New Folder** → Name: **Scenes**
2. Repeat for: **Scripts**, **Sprites**, **Audio**, **Fonts**

Move `main.tscn` into the Scenes folder.

**Step 6: Import and Test a Sprite**

[VISUAL: Importing sprite and displaying it]

1. Download/create a simple sprite (or use Godot's `icon.svg`)
2. Drag it into `res://Sprites/` in FileSystem Dock
3. Click the sprite → **Import** tab → **Filter: Nearest** → **Reimport**
4. In Scene Dock, add a **Sprite2D** node (click + icon, search "Sprite2D")
5. Drag your sprite onto the **Texture** property in Inspector
6. **The sprite appears in the Viewport!**

**Step 7: Test That Everything Works**

[VISUAL: Running the project]

Press **F5** (or click "Run Project")

Godot asks: "No main scene defined. Select one?"
→ Click **"Select Current"** (uses main.tscn)

A gray window appears with your sprite!

**Success!** Press **F8** to stop.

[VISUAL: Celebratory animation]

**Your Godot project is ready for development!**

---

### Creating Your First Unity Project (3:45-7:00)

[VISUAL: Unity logo with "Project Creation Guide"]

**[Same energy, equal treatment for Unity]**

Let's create a Unity project with proper settings for pixel art!

**[Screen recording starts - Unity Hub]**

**Step 1: Open Unity Hub**

[VISUAL: Unity Hub Projects tab]

1. Launch **Unity Hub**
2. Click **"Projects"** tab
3. Click **"New Project"** button

**Step 2: Choose Template and Configure**

[VISUAL: New Project dialog with template selection]

- **Template:** Select **"2D Core"** (NOT 3D, NOT URP/HDRP)
- **Project name:** PixelQuest (no spaces)
- **Location:** Browse to save location (e.g., `Documents/Unity Projects/`)

Click **"Create Project"**

Unity loads (takes 30 seconds to 2 minutes).

**Step 3: Configure Project Settings for Pixel Art**

[VISUAL: Project Settings window]

Go to **Edit → Project Settings**.

**Setting 1: Default Screen Resolution**

1. Select **Player** (left sidebar)
2. Expand **Resolution and Presentation**
3. Set:
   - **Default Screen Width:** 640
   - **Default Screen Height:** 360

**Setting 2: Disable Anti-Aliasing**

1. Select **Quality** (left sidebar)
2. **Anti Aliasing:** Set to **Disabled**
   - Anti-aliasing blurs pixels—we want sharp edges!

Close **Project Settings**.

**Step 4: Save Your Main Scene**

[VISUAL: Saving the scene]

1. **File → Save As...**
2. Navigate into **Scenes/** folder (create it: right-click Assets → Create → Folder → "Scenes")
3. Name: **MainScene**
4. Click **Save**

Your scene is now `Assets/Scenes/MainScene.unity`

**Step 5: Create Folder Structure**

[VISUAL: Project Window showing organized folders]

In the **Project Window**, create folders:

Right-click **Assets** → **Create → Folder** → Name:
- **Scenes** (if not created)
- **Scripts**
- **Sprites**
- **Audio**
- **Prefabs**
- **Materials**
- **Fonts**

**Step 6: Configure Main Camera for 2D**

[VISUAL: Main Camera settings in Inspector]

1. In **Hierarchy**, click **Main Camera**
2. In **Inspector**, find **Camera** component:
   - **Projection:** Orthographic (should already be set for 2D)
   - **Size:** 5 (controls zoom—adjust as needed)
   - **Background:** Solid Color → Choose dark gray or black

**Step 7: Import and Test a Sprite**

[VISUAL: Importing sprite with proper settings]

1. Download/create a simple sprite
2. Drag it into **Assets/Sprites/** in Project Window
3. Click sprite → **Inspector** → **Import Settings:**
   - **Texture Type:** Sprite (2D and UI)
   - **Pixels Per Unit:** 16 or 32
   - **Filter Mode:** **Point (no filter)** ← CRITICAL!
   - **Compression:** None
   - Click **Apply**

[VISUAL: Adding sprite to scene]

4. Drag sprite from Project Window into **Scene View**
5. Unity creates a GameObject with SpriteRenderer
6. **The sprite appears!**

**Step 8: Test That Everything Works**

[VISUAL: Pressing Play button]

Press **Ctrl+P** (Windows) or **Cmd+P** (Mac) (or click **Play button**)

The **Game View** activates, showing your sprite!

**Success!** Press **Ctrl+P** again to stop.

**[Important reminder with warning icon]**

**Remember:** Changes in Play mode DON'T save! Always stop Play mode before editing.

[VISUAL: Celebratory animation]

**Your Unity project is ready for development!**

---

### Troubleshooting Common Issues (7:00-8:30)

[VISUAL: "Troubleshooting" title card with wrench icon]

**[Helpful, problem-solving tone]**

Things not going smoothly? Here are solutions to common first-project issues:

**Godot Issues:**

[VISUAL: Error examples with solutions appearing]

**Problem: Sprite looks blurry instead of sharp**

**Solution:**
- **Project → Project Settings → Rendering → Textures**
- **Default Texture Filter:** Set to **Nearest**
- Or per-sprite: Click sprite → Import tab → **Filter: Nearest** → Reimport

**Problem: "No main scene defined" when pressing F5**

**Solution:**
- When prompted, click **"Select Current"**
- Or: **Project Settings → Application → Run → Main Scene** → Browse to main scene

**Problem: Godot crashes when running project**

**Solution:**
- Update graphics drivers
- Try **Compatibility renderer** (Project Settings → Rendering → Renderer)
- Check Output panel for errors

**Unity Issues:**

[VISUAL: Unity error examples with solutions]

**Problem: Sprite looks blurry**

**Solution:**
- Click sprite → Inspector
- **Filter Mode: Point (no filter)**
- Click **Apply**

**Problem: Changes made during Play mode disappear**

**Solution:**
- This is Unity's design. Play mode is temporary.
- **Always stop Play mode** (Ctrl+P) **before editing**
- Unity shows Play mode with colored tint as a reminder

**Problem: "Script compilation errors" in Console**

**Solution:**
- Read the Console error (tells you file and line number)
- Double-click error → Opens script in Visual Studio
- Fix the error (missing semicolon, typo)
- Save → Unity auto-recompiles

**Problem: Objects are huge or tiny**

**Solution:**
- Select sprite → Inspector
- **Pixels Per Unit:** Try 16, 32, or 64
- Click **Apply**

---

## RECAP (8:30-9:15)

[VISUAL: Checklist appearing with all items checked]

**[Proud, congratulatory]**

Let's celebrate what you've accomplished in Chapter 3:

✅ **Learned** what game engines are and why they matter
✅ **Compared** Godot and Unity and made an informed choice
✅ **Installed** your engine and troubleshot issues
✅ **Toured** the interface and learned navigation
✅ **Imported** assets and configured them properly
✅ **Set up** version control to protect your work
✅ **Created** your first project with proper settings
✅ **Ran** your first game (even if it's just a sprite on screen)

[VISUAL: Game development milestone unlocked animation]

**You now have:**
- A working game engine
- An organized project ready for development
- Your first imported asset
- Knowledge of where to get help when stuck

**This is huge!**

---

## CALL-TO-ACTION (9:15-10:30)

[VISUAL: Presenter on camera, inspirational energy]

**[Motivational, forward-looking]**

You've completed the **SLCC Game Development Workshop - Chapter 3: Development Tools & Getting Started**.

[VISUAL: Journey recap montage]

You came in with a game concept (Chapter 1) and a mechanics design (Chapter 2). You're leaving with a **working development environment** and the knowledge to start building.

**You're a game developer now.** Not because you've shipped a hit game (yet), but because you've taken the first real steps.

**[Practical next steps]**

**What comes after Chapter 3?**

[VISUAL: Next steps roadmap appearing]

This workshop ends here, but your journey is just beginning. Here's what to do next:

**1. Follow Engine-Specific Tutorials**

[VISUAL: Tutorial recommendations appearing]

**For Godot:**
- **GDQuest's "Your First 2D Game"** (official, free)
- **Heartbeast's "Action RPG" series** (YouTube)

**For Unity:**
- **Unity Learn: "Ruby's Adventure"** (official 2D tutorial)
- **Brackeys' "How to Make a Video Game"** (YouTube classic)

These teach player movement, physics, scripting, UI, enemy AI.

**2. Build Pixel Quest One Mechanic at a Time**

[VISUAL: Development timeline]

Don't try to build everything at once:
- **Week 1-2:** Player movement (left/right, jump)
- **Week 3:** Wall-cling mechanic
- **Week 4:** Level design (platforms, hazards)
- **Week 5-6:** Collectibles (data fragments)

**One mechanic per week.** Test constantly. Commit to Git regularly.

**3. Join Game Dev Communities**

[VISUAL: Community icons - Reddit, Discord]

Don't develop in isolation:
- Share progress on Reddit (r/gamedev, r/godot, r/Unity3D)
- Join Discord servers (find other beginners)
- Participate in game jams (Ludum Dare, GMTK)

**4. Finish Something Small**

[VISUAL: "FINISH" text appearing triumphantly]

**The most important skill: finishing projects.**

Pixel Quest's full vision is ambitious. That's great! But don't let ambition kill your project.

**Compromise:**
- Build **Zone 1 only** as your MVP (Minimum Viable Product)
- 5-10 levels, basic mechanics, simple hazards
- **Ship it** (even if it's rough)

A finished 10-minute game teaches you more than an unfinished 10-hour game.

**[Final encouragement]**

[VISUAL: Presenter on camera, genuine emotion]

If you're feeling overwhelmed, that's normal. Game development is hard. You're learning engines, programming, design, art, audio, project management—**that's a LOT.**

But thousands of people with zero experience have done exactly what you're doing. They started with nothing, learned step by step, shipped their first game (even if rough), then got better with each project.

**You're not special—and that's great news.** You don't need to be a genius. You just need to be **persistent**.

[VISUAL: Text overlay - "Make a tiny game. Finish it. Ship it. Learn. Repeat."]

**Make a tiny game. Finish it. Ship it. Learn from it. Repeat.**

That's the path. You're on it now.

**[Final call-to-action]**

**Go make something. The world needs your games.**

[VISUAL: "CHAPTER 3 COMPLETE" celebration screen]

**Congratulations on completing Chapter 3!** See you in the games!

**[End screen with resource links:]**
- Unity Learn: learn.unity.com
- GDQuest (Godot): gdquest.com
- Kenney Assets: kenney.nl
- Community Discord
- Patreon/Support links

---

**[END OF SCRIPT - Runtime: ~10-11 minutes]**
