# Pixel Quest: First Project Setup Guide

**SLCC Game Development Workshop - Chapter 3: Development Tools**

Complete step-by-step setup for creating your Pixel Quest project in both Godot and Unity, configured correctly from day one.

---

## About This Guide

**What You'll Set Up:**
- Project structure and folder organization
- Resolution and rendering settings for pixel art
- Import settings for sprites and audio
- Version control (Git) for your project
- Your first test sprite

**Pixel Quest Reminder:**
- **Genre:** 2D Puzzle-Platformer
- **Character:** Bit - a single cyan pixel with RGB glitch effect
- **Art Style:** Minimalist pixel art with glitch aesthetics
- **Target Resolution:** 1920x1080 (scales down to 1280x720)
- **Physics:** 2D platformer physics with wall-cling mechanic

**Two Paths:**
This guide covers both Godot and Unity. Jump to your chosen engine:
- [Pixel Quest Setup in Godot](#pixel-quest-setup-in-godot)
- [Pixel Quest Setup in Unity](#pixel-quest-setup-in-unity)

---

## Pixel Quest Setup in Godot

### Step 1: Create New Project

1. Launch **Godot**
2. In Project Manager, click **"New Project"**
3. Fill in project details:
   - **Project Name:** `Pixel Quest`
   - **Project Path:** Browse to `Documents/Godot Projects/` and create folder `PixelQuest`
   - **Renderer:** **Compatibility** (OpenGL 3.0—best for 2D pixel art)
   - **Version Control:** None (we'll set up Git manually)
4. Click **"Create & Edit"**

> 💡 **Tip:** Use CamelCase for folder name (`PixelQuest`) to avoid spaces in file paths.

> ✅ **Success Check:** Godot Editor opens with empty project.

---

### Step 2: Configure Project Settings for Pixel Art

**Open Project Settings:**
- **Project** → **Project Settings** (top menu)

**Display Settings (Critical for Pixel Art):**

1. Navigate to: **Display → Window**
   - **Viewport Width:** `640`
   - **Viewport Height:** `360`
   - (This is 16:9 aspect ratio—scales perfectly to 1920x1080)

2. Scroll down to **Stretch** section:
   - **Mode:** `canvas_items` (scales pixel art correctly without blurring)
   - **Aspect:** `keep` (maintains 16:9 ratio, adds letterboxing if needed)
   - **Scale:** `1` (default)

**Rendering Settings (Pixel-Perfect Graphics):**

1. Navigate to: **Rendering → Textures**
   - **Default Texture Filter:** **Nearest** (NOT Linear!)
   - This prevents blurry sprites—keeps pixels sharp

2. Navigate to: **Rendering → 2D**
   - **Snap 2D Transforms to Pixel:** `true` (optional, helps prevent sub-pixel jitter)
   - **Snap 2D Vertices to Pixel:** `true` (optional)

**Physics Settings:**

1. Navigate to: **Physics → 2D**
   - **Default Gravity:** `980` (matches real-world gravity feel)
   - Leave other defaults for now (we'll tweak during gameplay programming)

**Input Map (Set Up Basic Controls):**

1. Navigate to: **Input Map**
2. Add these actions:
   - **Action:** `move_left` → Add Event → **A** key and **Left Arrow**
   - **Action:** `move_right` → Add Event → **D** key and **Right Arrow**
   - **Action:** `jump` → Add Event → **Space** and **W**
   - **Action:** `wall_cling` → Add Event → **Shift**
   - **Action:** `glitch_phase` → Add Event → **E** (for later unlock)

3. Click **"Close"** to save Project Settings

> ✅ **Success Check:** Project Settings saved. Window shows 640x360 viewport.

---

### Step 3: Create Folder Structure

**In FileSystem Dock (bottom-left):**

Right-click `res://` and create these folders:

- [ ] **Scenes/** (for .tscn files)
  - [ ] **Scenes/Levels/** (individual level scenes)
  - [ ] **Scenes/Characters/** (player, enemies)
  - [ ] **Scenes/UI/** (menus, HUD)

- [ ] **Scripts/** (for .gd scripts)
  - [ ] **Scripts/Player/** (player-specific scripts)
  - [ ] **Scripts/Enemies/** (enemy AI scripts)
  - [ ] **Scripts/Managers/** (game managers, level controllers)

- [ ] **Sprites/** (for images)
  - [ ] **Sprites/Player/** (Bit character sprites)
  - [ ] **Sprites/Environment/** (platforms, tiles)
  - [ ] **Sprites/Effects/** (glitch particles, VFX)
  - [ ] **Sprites/UI/** (buttons, icons, health bars)

- [ ] **Audio/** (for sound files)
  - [ ] **Audio/Music/** (background music)
  - [ ] **Audio/SFX/** (sound effects)

- [ ] **Fonts/** (for .ttf font files)

- [ ] **Shaders/** (for .gdshader files—glitch effects)

**Your structure should look like:**
```
res://
├── Scenes/
│   ├── Levels/
│   ├── Characters/
│   └── UI/
├── Scripts/
│   ├── Player/
│   ├── Enemies/
│   └── Managers/
├── Sprites/
│   ├── Player/
│   ├── Environment/
│   ├── Effects/
│   └── UI/
├── Audio/
│   ├── Music/
│   └── SFX/
├── Fonts/
└── Shaders/
```

> 💡 **Tip:** Organize from day one. Saves hours of searching for files later.

> ✅ **Success Check:** All folders visible in FileSystem Dock.

---

### Step 4: Create Main Scene

1. In **Scene Dock** (left panel), click **"Other Node"**
2. Search for and create: **Node2D** (generic 2D root node)
3. Rename it: Right-click → **Rename** → Type: `Main`
4. Save the scene: **Scene → Save Scene**
5. Save as: `res://Scenes/main.tscn`

**Set as Main Scene:**
1. **Project → Project Settings → Application → Run**
2. **Main Scene:** Browse to `res://Scenes/main.tscn`
3. Close settings

> ✅ **Success Check:** Main scene saved. Pressing F5 should run empty gray window.

---

### Step 5: Import First Test Sprite (Bit Character Placeholder)

For now, we'll use a simple placeholder sprite until you have final art.

**Create Placeholder Sprite:**

1. Open any image editor (Paint, Photoshop, GIMP, Aseprite)
2. Create a **1x1 pixel** image
3. Fill it with **cyan** color: `#00FFFF` (RGB: 0, 255, 255)
4. Save as: `bit_placeholder.png`

**Import to Godot:**

1. Drag `bit_placeholder.png` from your file explorer into `res://Sprites/Player/` in FileSystem Dock
2. Click the sprite in FileSystem Dock
3. **Import Tab** (top-center area) settings:
   - **Compress:** Lossless
   - **Filter:** **Nearest** (critical for pixel art!)
   - **Mipmaps:** Off
4. Click **"Reimport"** to apply

**Add Sprite to Scene:**

1. In Scene Dock, click **"+" icon** (Add Node)
2. Search for: **Sprite2D**
3. Create it (appears as child of Main)
4. Rename to: `BitCharacter`
5. In **Inspector** (right panel):
   - **Texture:** Drag `bit_placeholder.png` from FileSystem Dock
   - **Transform → Scale:** Set to `(16, 16)` to make the 1-pixel visible
6. You should see a tiny cyan square in the viewport

**Position It:**
- In Inspector, **Transform → Position:** Set to `(320, 180)` (center of 640x360 screen)

> ✅ **Success Check:** Cyan square visible in viewport at center. Press F5 to run—you should see it in the game window!

---

### Step 6: Configure Pixel-Perfect Camera

Add a camera so we can control what the player sees:

1. In Scene Dock, click **"+" icon** (Add Node)
2. Search for: **Camera2D**
3. Create as child of `Main`
4. In **Inspector**:
   - **Enabled:** ✓ (checked)
   - **Zoom:** `(2, 2)` (zoom in 2x for pixel-art aesthetic)
   - **Position Mode:** Snap to Pixel (optional, in Advanced settings)

> ✅ **Success Check:** Camera centers on scene. Press F5—viewport shows zoomed view.

---

### Step 7: Set Up Git Version Control

**Initialize Git Repository:**

1. Open **Terminal** (macOS/Linux) or **Git Bash** (Windows)
2. Navigate to project folder:
   ```bash
   cd ~/Documents/Godot\ Projects/PixelQuest
   ```
3. Initialize Git:
   ```bash
   git init
   ```

**Create .gitignore File:**

1. In project root, create file: `.gitignore`
2. Add Godot-specific rules (see [godot-gitignore-template.txt](#) in templates folder):
   ```
   # Godot-specific ignores
   .import/
   export.cfg
   export_presets.cfg
   .mono/
   data_*/
   *.translation

   # OS-specific
   .DS_Store
   Thumbs.db

   # Editor
   .vscode/
   *.swp
   *.swo
   *~
   ```
3. Save the file

**Make First Commit:**

```bash
git add .
git commit -m "Initial Pixel Quest project setup - Godot"
```

**Optional: Push to GitHub:**

1. Create repository on GitHub (name: `pixel-quest`)
2. Link and push:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/pixel-quest.git
   git branch -M main
   git push -u origin main
   ```

> ✅ **Success Check:** `git status` shows clean working tree. GitHub repo (if created) shows files.

---

### Step 8: Test the Project

**Run the Game:**
1. Press **F5** (or click Play button)
2. You should see:
   - Gray background
   - Cyan square (Bit placeholder) at center
   - 640x360 window
3. Press **F8** or close window to stop

**Verify Pixel-Perfect Rendering:**
- Sprite should be **sharp**, not blurry
- If blurry: Check Project Settings → Rendering → Textures → Default Texture Filter = Nearest

> ✅ **Success Check:** Game runs. Sprite is sharp. No errors in Output panel.

---

### Godot Setup Complete!

**What You Have:**
- ✅ Pixel Quest project created
- ✅ Project settings configured for pixel art (640x360, nearest filtering)
- ✅ Organized folder structure
- ✅ Main scene with test sprite
- ✅ Camera2D set up
- ✅ Git version control initialized
- ✅ Test run successful

**Next Steps:**
1. Replace placeholder sprite with final art (when ready)
2. Add player movement script (Chapter 4+)
3. Design first level layout
4. Implement wall-cling mechanic
5. Add collectibles (data fragments)

---

## Pixel Quest Setup in Unity

### Step 1: Create New Project

1. Launch **Unity Hub**
2. Click **"New Project"**
3. Select template: **2D Core** (NOT 3D!)
4. Configure:
   - **Project Name:** `PixelQuest`
   - **Location:** `Documents/Unity Projects/`
   - **Unity Version:** Your installed LTS version (e.g., 2022.3 LTS)
5. Click **"Create Project"**
6. Wait for Unity to load (30 seconds to 2 minutes)

> ✅ **Success Check:** Unity Editor opens with SampleScene loaded.

---

### Step 2: Configure Project Settings for Pixel Art

**Open Project Settings:**
- **Edit → Project Settings**

**Player Settings (Window Resolution):**

1. In left sidebar, select **Player**
2. Expand **Resolution and Presentation**
3. Set:
   - **Default Screen Width:** `640`
   - **Default Screen Height:** `360`
   - **Fullscreen Mode:** `Windowed` (for testing)
   - **Run In Background:** ✓ (checked, helpful during development)

**Quality Settings (Disable Anti-Aliasing):**

1. In left sidebar, select **Quality**
2. For **Default** quality level:
   - **Anti Aliasing:** `Disabled` (critical for pixel art!)
   - **Texture Quality:** `Full Res`
   - **Anisotropic Textures:** `Per Texture`

**Physics Settings:**

1. In left sidebar, select **Physics 2D**
2. **Gravity:** `y = -9.8` (default is fine, adjust later if needed)
3. Leave other defaults

**Close Project Settings**

> ✅ **Success Check:** Settings saved. Game view should reflect 640x360 resolution.

---

### Step 3: Create Folder Structure

**In Project Window (bottom panel):**

Right-click **Assets** folder and create:

- [ ] **Scenes/** (for .unity scene files)
  - [ ] **Scenes/Levels/** (individual levels)
  - [ ] **Scenes/UI/** (menu scenes)

- [ ] **Scripts/** (for .cs C# scripts)
  - [ ] **Scripts/Player/** (player controller scripts)
  - [ ] **Scripts/Enemies/** (enemy AI)
  - [ ] **Scripts/Managers/** (game manager, level loader)

- [ ] **Sprites/** (for images)
  - [ ] **Sprites/Player/** (Bit character)
  - [ ] **Sprites/Environment/** (platforms, tiles)
  - [ ] **Sprites/Effects/** (glitch VFX)
  - [ ] **Sprites/UI/** (icons, buttons)

- [ ] **Audio/** (for sound files)
  - [ ] **Audio/Music/**
  - [ ] **Audio/SFX/**

- [ ] **Prefabs/** (for reusable GameObjects)
  - [ ] **Prefabs/Player/**
  - [ ] **Prefabs/Enemies/**
  - [ ] **Prefabs/Environment/**

- [ ] **Materials/** (for shaders and materials)

- [ ] **Fonts/** (for .ttf font files)

**Your structure:**
```
Assets/
├── Scenes/
│   ├── Levels/
│   └── UI/
├── Scripts/
│   ├── Player/
│   ├── Enemies/
│   └── Managers/
├── Sprites/
│   ├── Player/
│   ├── Environment/
│   ├── Effects/
│   └── UI/
├── Audio/
│   ├── Music/
│   └── SFX/
├── Prefabs/
│   ├── Player/
│   ├── Enemies/
│   └── Environment/
├── Materials/
└── Fonts/
```

> ✅ **Success Check:** All folders visible in Project Window.

---

### Step 4: Configure Main Camera for 2D Pixel Art

**Select Main Camera:**
1. In **Hierarchy**, click **Main Camera**

**Inspector Settings:**
- **Projection:** `Orthographic` (should already be set for 2D template)
- **Size:** `3` (adjust to taste—smaller = more zoomed in)
- **Clipping Planes:**
  - **Near:** `-10`
  - **Far:** `10`
- **Background:** Solid Color → Choose `#1A1A1A` (dark gray) or black

> 💡 **Tip:** Camera Size controls zoom. For pixel art, smaller values (2-5) give a closer, more retro feel.

> ✅ **Success Check:** Game View shows orthographic (flat) 2D perspective.

---

### Step 5: Save Main Scene

1. **File → Save As...**
2. Navigate to: `Assets/Scenes/`
3. Name: `MainScene`
4. Click **Save**

**Set as Build Scene:**
1. **File → Build Settings**
2. Click **Add Open Scenes** (adds MainScene to build list)
3. Close Build Settings

> ✅ **Success Check:** MainScene appears in Scenes/. Build Settings shows it.

---

### Step 6: Import First Test Sprite (Bit Character Placeholder)

**Create Placeholder Sprite:**

1. Open image editor (Paint, Photoshop, GIMP, Aseprite)
2. Create **1x1 pixel** image
3. Fill with **cyan:** `#00FFFF`
4. Save as: `bit_placeholder.png`

**Import to Unity:**

1. Drag `bit_placeholder.png` into `Assets/Sprites/Player/` folder
2. Click the sprite in Project Window
3. **Inspector → Import Settings:**
   - **Texture Type:** `Sprite (2D and UI)`
   - **Pixels Per Unit:** `16` (makes 1 pixel = 16 Unity units—adjust to taste)
   - **Filter Mode:** **Point (no filter)** ← CRITICAL FOR PIXEL ART!
   - **Compression:** `None`
   - **Max Size:** `64` (small sprite, doesn't need large texture)
4. Click **Apply**

**Add Sprite to Scene:**

1. Drag `bit_placeholder.png` from Project Window into **Scene View** (or Hierarchy)
2. Unity creates a GameObject named `bit_placeholder` with **SpriteRenderer** component
3. Rename GameObject in Hierarchy: `BitCharacter`
4. In **Inspector → Transform:**
   - **Position:** `(0, 0, 0)` (center of camera view)
   - **Scale:** `(4, 4, 1)` (makes the tiny pixel more visible—adjust to taste)

> ✅ **Success Check:** Cyan square visible in Scene View and Game View.

---

### Step 7: Configure Sprite Import Defaults (For Future Sprites)

**Set Default Import Settings:**

1. **Edit → Project Settings → Editor**
2. Scroll to **Default Behavior Mode:** Set to `2D`
3. This makes future sprite imports default to 2D settings

**Alternatively, create a preset:**
1. Select `bit_placeholder.png` in Project Window
2. Inspector → Preset dropdown (top-right) → **Save current to...**
3. Name: `PixelArtSprite`
4. Save in `Assets/`
5. For future sprites: Select sprite → Inspector → Load Preset → `PixelArtSprite`

> 💡 **Tip:** This saves time—all future sprites auto-import with pixel-perfect settings.

---

### Step 8: Set Up Input System (Optional: New Input System or Legacy)

Unity has two input systems. For beginners, **Legacy Input Manager** is simpler.

**Using Legacy Input Manager (Recommended for Beginners):**

1. **Edit → Project Settings → Input Manager**
2. Expand **Axes**
3. Verify these exist (they're usually default):
   - **Horizontal:** Left/Right arrows, A/D keys
   - **Vertical:** Up/Down arrows, W/S keys
   - **Jump:** Space bar

(These are built-in. We'll use them in scripts later.)

**Optional: New Input System (More Advanced):**

1. **Window → Package Manager**
2. Search: `Input System`
3. Click **Install**
4. Unity asks to restart → Click **Yes**
5. Create Input Actions asset (tutorial for later)

> 💡 **Tip:** Stick with Legacy Input Manager for now. Easier to learn.

> ✅ **Success Check:** Input Manager shows Horizontal, Vertical, Jump axes.

---

### Step 9: Set Up Git Version Control

**Initialize Git:**

1. Open **Terminal** or **Git Bash**
2. Navigate to project:
   ```bash
   cd ~/Documents/Unity\ Projects/PixelQuest
   ```
3. Initialize:
   ```bash
   git init
   ```

**Create .gitignore File:**

Create `.gitignore` in project root with Unity-specific rules (see [unity-gitignore-template.txt](#)):

```
# Unity-specific ignores
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/

# Visual Studio / Rider
.vs/
.idea/
*.csproj
*.unityproj
*.sln
*.suo
*.user
*.userprefs
*.pidb
*.booproj

# OS
.DS_Store
Thumbs.db

# Unity Asset Store Tools
AssetStoreTools/
```

**Make First Commit:**

```bash
git add .
git commit -m "Initial Pixel Quest project setup - Unity"
```

**Optional: Push to GitHub:**

```bash
# Create repo on GitHub first, then:
git remote add origin https://github.com/YOUR_USERNAME/pixel-quest.git
git branch -M main
git push -u origin main
```

> ✅ **Success Check:** `git status` clean. GitHub shows project files.

---

### Step 10: Test the Project

**Run the Game:**
1. Press **Ctrl+P** (Windows) or **Cmd+P** (Mac)—or click **Play button** (top-center)
2. **Game View** activates
3. You should see:
   - Dark gray background
   - Cyan square (Bit placeholder) at center
4. Press **Play button** again to stop

**Verify Pixel-Perfect Rendering:**
- Sprite should be **sharp**, not blurry
- If blurry: Select sprite → Inspector → Filter Mode = **Point (no filter)** → Apply

> ⚠️ **Warning:** Changes made during Play Mode DON'T save! Always stop Play Mode before editing.

> ✅ **Success Check:** Game runs. Sprite sharp. No console errors.

---

### Unity Setup Complete!

**What You Have:**
- ✅ Pixel Quest project created in Unity
- ✅ Project settings configured (640x360, no anti-aliasing)
- ✅ Organized folder structure
- ✅ Main scene saved with camera configured
- ✅ Test sprite imported with pixel-perfect settings
- ✅ Input system ready (Legacy Input Manager)
- ✅ Git version control initialized
- ✅ Test run successful

**Next Steps:**
1. Replace placeholder sprite with final Bit character art
2. Write PlayerController script for movement
3. Create first level with platforms (Tilemap)
4. Implement wall-cling mechanic (Raycast detection)
5. Add collectibles (data fragments with triggers)

---

## Common Setup Issues (Both Engines)

### Sprite Looks Blurry

**Godot:**
- **Project Settings → Rendering → Textures → Default Texture Filter:** Nearest
- Per-sprite: Select sprite → Import tab → Filter: Nearest → Reimport

**Unity:**
- Select sprite → Inspector → Filter Mode: **Point (no filter)** → Apply
- **Edit → Project Settings → Quality → Anti Aliasing:** Disabled

---

### Git Commit Fails

**Error: "Nothing to commit"**
- Make sure `.gitignore` is in project root (not inside subfolder)
- Try: `git add -A` instead of `git add .`

**Error: "Permission denied"**
- macOS/Linux: Check file permissions with `ls -la`
- Might need: `chmod +x .git/hooks/*` if hooks exist

---

### Project Won't Run

**Godot:**
- Check **Output panel** (bottom) for errors
- Verify main scene is set: Project Settings → Application → Run → Main Scene

**Unity:**
- Check **Console window** (Window → General → Console) for errors
- Verify scene is in Build Settings: File → Build Settings → Scenes in Build

---

## Next Steps for Pixel Quest

**After completing this setup:**

1. **Learn basic scripting:**
   - Godot: Follow GDQuest's "Your First 2D Game" tutorial
   - Unity: Follow Unity Learn's "Ruby's Adventure"

2. **Create first level:**
   - Godot: Use TileMap node for platforms
   - Unity: Use Tilemap (Window → 2D → Tile Palette)

3. **Implement player movement:**
   - Horizontal movement (left/right)
   - Jumping (with gravity)
   - Wall-cling detection (Raycasts)

4. **Add core mechanics:**
   - Collectibles (data fragments)
   - Glitch-phase ability (later unlock)
   - Level transitions

5. **Polish:**
   - Particle effects (glitch aesthetics)
   - Sound effects (movement, collecting, glitching)
   - Background music (chiptune-style)

---

## Resources

**Art Assets (Placeholder/Free):**
- **Kenney.nl:** Free pixel art packs
- **OpenGameArt.org:** Community-created assets
- **itch.io:** Indie asset bundles

**Tutorials:**
- **Godot:** GDQuest, Heartbeast, Brackeys (principles transfer)
- **Unity:** Unity Learn, Brackeys, Code Monkey

**Version Control:**
- **GitHub Desktop:** gui.github.com (easier than command-line Git)
- **Git Cheat Sheet:** education.github.com/git-cheat-sheet-education.pdf

---

**Document Version:** 1.0
**Created for:** SLCC Game Development Workshop - Chapter 3
**Purpose:** Complete first-project setup guide for Pixel Quest
**Engines Covered:** Godot 4.x, Unity 2022 LTS

**You're ready to build Pixel Quest! Start with player movement and build one mechanic at a time.**
