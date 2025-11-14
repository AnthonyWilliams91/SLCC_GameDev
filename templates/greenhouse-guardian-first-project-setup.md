# Greenhouse Guardian: First Project Setup Guide

**SLCC Game Development Workshop - Chapter 3: Development Tools**

Complete step-by-step setup for creating your Greenhouse Guardian project in both Godot and Unity, optimized for a cozy top-down puzzle-sim.

---

## About This Guide

**What You'll Set Up:**
- Project structure for a top-down game
- Resolution and rendering settings for cozy pixel art
- Import settings for character sprites and environment tiles
- Version control (Git)
- First test assets (character and tile)

**Greenhouse Guardian Reminder:**
- **Genre:** Cozy Puzzle-Sim (top-down perspective)
- **Character:** Greenhouse keeper (top-down sprite)
- **Art Style:** Warm, cozy pixel art (Stardew Valley aesthetic)
- **Target Resolution:** 1920x1080 (16:9 aspect ratio)
- **Physics:** Top-down movement (no gravity/jumping)
- **Core Loop:** Water plants, solve puzzles, expand greenhouse

**Two Paths:**
- [Greenhouse Guardian Setup in Godot](#greenhouse-guardian-setup-in-godot)
- [Greenhouse Guardian Setup in Unity](#greenhouse-guardian-setup-in-unity)

---

## Greenhouse Guardian Setup in Godot

### Step 1: Create New Project

1. Launch **Godot**
2. In Project Manager, click **"New Project"**
3. Configure:
   - **Project Name:** `Greenhouse Guardian`
   - **Project Path:** `Documents/Godot Projects/GreenhouseGuardian`
   - **Renderer:** **Compatibility** (best for 2D pixel art)
   - **Version Control:** None (manual Git setup)
4. Click **"Create & Edit"**

> ✅ **Success Check:** Godot Editor opens with empty project.

---

### Step 2: Configure Project Settings for Top-Down Game

**Open Project Settings:**
- **Project → Project Settings**

**Display Settings:**

1. Navigate to: **Display → Window**
   - **Viewport Width:** `640`
   - **Viewport Height:** `360`
   - (16:9 ratio, perfect for top-down games)

2. **Stretch** section:
   - **Mode:** `canvas_items` (scales pixel art correctly)
   - **Aspect:** `keep` (maintains ratio)

**Rendering Settings (Cozy Pixel Art):**

1. Navigate to: **Rendering → Textures**
   - **Default Texture Filter:** **Nearest** (sharp pixels)

2. Navigate to: **Rendering → 2D**
   - **Snap 2D Transforms to Pixel:** `true`
   - **Snap 2D Vertices to Pixel:** `true`

**Physics Settings (Top-Down Movement):**

1. Navigate to: **Physics → 2D**
   - **Default Gravity:** `0` ← CRITICAL! (No gravity in top-down games)
   - **Default Linear Damp:** `5` (adds slight drag to movement)

> 💡 **Tip:** Top-down games don't need gravity. Setting it to 0 prevents characters from "falling."

**Input Map (Top-Down Controls):**

1. Navigate to: **Input Map**
2. Add actions:
   - **Action:** `move_up` → **W** and **Up Arrow**
   - **Action:** `move_down` → **S** and **Down Arrow**
   - **Action:** `move_left` → **A** and **Left Arrow**
   - **Action:** `move_right` → **D** and **Right Arrow**
   - **Action:** `interact` → **E** and **Space** (water plants, talk to NPCs)
   - **Action:** `menu` → **Escape** and **Tab** (open inventory/pause)

3. Close Project Settings

> ✅ **Success Check:** Settings saved. Gravity = 0 for top-down physics.

---

### Step 3: Create Folder Structure

**In FileSystem Dock:**

Create this structure:

- [ ] **Scenes/**
  - [ ] **Scenes/Greenhouse/** (greenhouse interior scenes)
  - [ ] **Scenes/Characters/** (player, NPCs)
  - [ ] **Scenes/Plants/** (plant object scenes)
  - [ ] **Scenes/UI/** (inventory, menus)

- [ ] **Scripts/**
  - [ ] **Scripts/Player/** (player movement, interaction)
  - [ ] **Scripts/Plants/** (plant growth, watering logic)
  - [ ] **Scripts/Puzzles/** (puzzle mechanics)
  - [ ] **Scripts/Managers/** (game state, day/night cycle)

- [ ] **Sprites/**
  - [ ] **Sprites/Player/** (character sprites—4 directions)
  - [ ] **Sprites/Plants/** (plant growth stages)
  - [ ] **Sprites/Environment/** (greenhouse tiles, decorations)
  - [ ] **Sprites/UI/** (icons, inventory slots)

- [ ] **Audio/**
  - [ ] **Audio/Music/** (cozy background music)
  - [ ] **Audio/SFX/** (watering, footsteps, plant growth)

- [ ] **Fonts/** (for UI text)

- [ ] **Tilesets/** (for TileMap tiles)

**Final structure:**
```
res://
├── Scenes/
│   ├── Greenhouse/
│   ├── Characters/
│   ├── Plants/
│   └── UI/
├── Scripts/
│   ├── Player/
│   ├── Plants/
│   ├── Puzzles/
│   └── Managers/
├── Sprites/
│   ├── Player/
│   ├── Plants/
│   ├── Environment/
│   └── UI/
├── Audio/
│   ├── Music/
│   └── SFX/
├── Fonts/
└── Tilesets/
```

> ✅ **Success Check:** All folders visible in FileSystem Dock.

---

### Step 4: Create Main Scene (Greenhouse)

1. In Scene Dock, click **"Other Node"**
2. Create: **Node2D**
3. Rename: `GreenhouseMain`
4. Save: **Scene → Save Scene** → `res://Scenes/Greenhouse/greenhouse_main.tscn`

**Set as Main Scene:**
- **Project → Project Settings → Application → Run → Main Scene** → Browse to `greenhouse_main.tscn`

**Add TileMap for Floor:**

1. In Scene Dock, click **"+" icon**
2. Search for: **TileMap**
3. Create as child of `GreenhouseMain`
4. Rename: `GroundTiles`

(We'll configure tiles later when you import tile sprites)

> ✅ **Success Check:** Main scene saved. Press F5—empty window runs.

---

### Step 5: Import Test Character Sprite (Placeholder)

**Create Placeholder Character:**

1. In image editor (Aseprite, GIMP, Photoshop):
   - Create **16x16 pixel** sprite
   - Draw simple character (stick figure is fine for now)
   - Save as: `player_down.png` (facing down—top-down perspective)

**Import to Godot:**

1. Drag `player_down.png` into `res://Sprites/Player/`
2. Click sprite in FileSystem Dock
3. **Import Tab:**
   - **Filter:** **Nearest**
   - **Compress:** Lossless
   - Click **Reimport**

**Create Player Scene:**

1. In Scene Dock, click **"+"** → Create **CharacterBody2D** (NOT CharacterBody2D with gravity!)
2. Rename: `Player`
3. Add child nodes:
   - **Sprite2D** (rename: `PlayerSprite`)
   - **CollisionShape2D** (rename: `PlayerCollision`)
4. Configure:
   - **PlayerSprite → Texture:** Drag `player_down.png`
   - **PlayerSprite → Transform → Scale:** `(2, 2)` (make sprite larger)
   - **PlayerCollision → Shape:** New **RectangleShape2D** → Resize to match sprite
5. Save scene: `res://Scenes/Characters/player.tscn`

**Add Player to Main Scene:**

1. Open `greenhouse_main.tscn`
2. In Scene Dock, click **"+ icon" → Instance Child Scene**
3. Select `player.tscn`
4. Position player at center: **Transform → Position:** `(320, 180)`

> ✅ **Success Check:** Player sprite visible in viewport. Press F5—character appears in game.

---

### Step 6: Configure Top-Down Camera

**Add Camera:**

1. In Scene Dock (with `GreenhouseMain` open), add: **Camera2D**
2. Make it a child of `Player` (drag Camera2D onto Player in Scene Dock)
3. In Inspector:
   - **Enabled:** ✓
   - **Zoom:** `(2, 2)` (closer view for cozy feel)
   - **Position Smoothing → Enabled:** ✓ (smooth camera follow)
   - **Position Smoothing → Speed:** `5` (adjust to taste)

> 💡 **Tip:** Making Camera a child of Player makes it auto-follow the player.

> ✅ **Success Check:** Camera centers on player. Moving player (later, with script) will pan camera.

---

### Step 7: Import Test Environment Tile

**Create Placeholder Tile:**

1. In image editor:
   - Create **16x16 pixel** tile
   - Fill with grass-green color: `#8BC34A`
   - Save as: `grass_tile.png`

**Import to Godot:**

1. Drag into `res://Tilesets/`
2. Set import **Filter: Nearest** → Reimport

**Create TileSet Resource:**

1. In Scene Dock (with `greenhouse_main.tscn` open), select `GroundTiles` TileMap node
2. In Inspector:
   - **Tile Set:** Click dropdown → **New TileSet**
   - Click the TileSet to edit it
   - **Bottom panel** opens (TileSet editor)
3. Drag `grass_tile.png` from FileSystem Dock into TileSet panel
4. Click the tile → Configure collision (if needed, add physics layer)
5. Close TileSet editor

**Paint Some Ground:**

1. Select `GroundTiles` TileMap
2. **Bottom panel** → TileMap editor opens
3. Select grass tile, click in viewport to paint floor
4. Paint a small area (5x5 tiles)

> ✅ **Success Check:** Green grass tiles appear in scene. Press F5—floor renders.

---

### Step 8: Set Up Git Version Control

**Initialize Git:**

```bash
cd ~/Documents/Godot\ Projects/GreenhouseGuardian
git init
```

**Create .gitignore:**

```
# Godot-specific
.import/
export.cfg
export_presets.cfg
.mono/
data_*/
*.translation

# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
*.swp
*~
```

**First Commit:**

```bash
git add .
git commit -m "Initial Greenhouse Guardian setup - Godot"
```

**Optional: Push to GitHub:**

```bash
git remote add origin https://github.com/YOUR_USERNAME/greenhouse-guardian.git
git branch -M main
git push -u origin main
```

> ✅ **Success Check:** Git initialized. Files committed.

---

### Step 9: Test the Project

**Run the Game:**
1. Press **F5**
2. You should see:
   - Player character sprite (facing down)
   - Green grass tiles as floor
   - Camera centered on player
3. (No movement yet—we need scripts for that)

**Verify Settings:**
- Sprites sharp (not blurry)
- Top-down perspective (no gravity pulling player)
- Camera follows player position

> ✅ **Success Check:** Game runs. No errors in Output panel.

---

### Godot Setup Complete!

**What You Have:**
- ✅ Greenhouse Guardian project created
- ✅ Top-down game settings (no gravity, 640x360 resolution)
- ✅ Organized folder structure
- ✅ Player character with sprite and collision
- ✅ Camera following player
- ✅ TileMap with grass floor tiles
- ✅ Git version control
- ✅ Test run successful

**Next Steps:**
1. Add player movement script (8-direction top-down movement)
2. Create watering mechanic (interact button)
3. Design plant growth system (seedling → mature)
4. Build first greenhouse room (TileMap walls, decorations)
5. Add cozy background music

---

## Greenhouse Guardian Setup in Unity

### Step 1: Create New Project

1. Launch **Unity Hub**
2. Click **"New Project"**
3. Select: **2D Core** template
4. Configure:
   - **Project Name:** `GreenhouseGuardian`
   - **Location:** `Documents/Unity Projects/`
   - **Unity Version:** LTS version installed
5. Click **"Create Project"**

> ✅ **Success Check:** Unity Editor opens.

---

### Step 2: Configure Project Settings for Top-Down Game

**Open Project Settings:**
- **Edit → Project Settings**

**Player Settings (Resolution):**

1. Select **Player** in left sidebar
2. **Resolution and Presentation:**
   - **Default Screen Width:** `640`
   - **Default Screen Height:** `360`
   - **Fullscreen Mode:** Windowed

**Quality Settings:**

1. Select **Quality**
2. **Anti Aliasing:** `Disabled`
3. **Texture Quality:** `Full Res`

**Physics 2D Settings (Critical for Top-Down):**

1. Select **Physics 2D**
2. **Gravity:** `0` ← IMPORTANT! (No gravity in top-down games)

> 💡 **Tip:** Gravity = 0 is essential. Top-down games don't have "up" or "down" in terms of physics.

Close Project Settings.

> ✅ **Success Check:** Gravity set to 0. Resolution configured.

---

### Step 3: Create Folder Structure

**In Project Window (Assets folder):**

Create:

- [ ] **Scenes/**
  - [ ] **Scenes/Greenhouse/**
  - [ ] **Scenes/UI/**

- [ ] **Scripts/**
  - [ ] **Scripts/Player/**
  - [ ] **Scripts/Plants/**
  - [ ] **Scripts/Puzzles/**
  - [ ] **Scripts/Managers/**

- [ ] **Sprites/**
  - [ ] **Sprites/Player/**
  - [ ] **Sprites/Plants/**
  - [ ] **Sprites/Environment/**
  - [ ] **Sprites/UI/**

- [ ] **Audio/**
  - [ ] **Audio/Music/**
  - [ ] **Audio/SFX/**

- [ ] **Prefabs/**
  - [ ] **Prefabs/Player/**
  - [ ] **Prefabs/Plants/**
  - [ ] **Prefabs/Environment/**

- [ ] **Materials/**

- [ ] **Fonts/**

- [ ] **Tilemaps/** (for tile palettes)

**Structure:**
```
Assets/
├── Scenes/
│   ├── Greenhouse/
│   └── UI/
├── Scripts/
│   ├── Player/
│   ├── Plants/
│   ├── Puzzles/
│   └── Managers/
├── Sprites/
│   ├── Player/
│   ├── Plants/
│   ├── Environment/
│   └── UI/
├── Audio/
│   ├── Music/
│   └── SFX/
├── Prefabs/
│   ├── Player/
│   ├── Plants/
│   └── Environment/
├── Materials/
├── Fonts/
└── Tilemaps/
```

> ✅ **Success Check:** Folders visible in Project Window.

---

### Step 4: Configure Main Camera

**Select Main Camera (in Hierarchy):**

1. In Inspector:
   - **Projection:** `Orthographic` (should be default for 2D)
   - **Size:** `3` (adjust for zoom level—smaller = closer)
   - **Background:** Solid Color → Choose warm color (e.g., `#E0C9A6` light beige)

> ✅ **Success Check:** Game View shows orthographic top-down perspective.

---

### Step 5: Save Main Scene

1. **File → Save As**
2. Navigate to `Assets/Scenes/Greenhouse/`
3. Name: `GreenhouseMain`
4. Click **Save**

**Add to Build:**
- **File → Build Settings → Add Open Scenes**

> ✅ **Success Check:** GreenhouseMain.unity saved.

---

### Step 6: Import Test Character Sprite

**Create Placeholder Character:**

1. In image editor:
   - Create **16x16 pixel** sprite
   - Draw simple character facing down
   - Save as: `player_down.png`

**Import to Unity:**

1. Drag into `Assets/Sprites/Player/`
2. Select sprite in Project Window
3. **Inspector → Import Settings:**
   - **Texture Type:** `Sprite (2D and UI)`
   - **Pixels Per Unit:** `16`
   - **Filter Mode:** **Point (no filter)**
   - **Compression:** `None`
4. Click **Apply**

**Create Player GameObject:**

1. Drag `player_down.png` into **Scene View** or **Hierarchy**
2. Unity creates GameObject with SpriteRenderer
3. Rename to: `Player`
4. In Inspector:
   - **Transform → Position:** `(0, 0, 0)`
   - **Transform → Scale:** `(2, 2, 1)` (make sprite larger)

**Add Components for Top-Down Movement:**

1. With `Player` selected, click **Add Component**:
   - **Rigidbody 2D**
     - **Gravity Scale:** `0` ← CRITICAL!
     - **Interpolate:** `Interpolate` (smoother movement)
     - **Collision Detection:** `Continuous`
     - **Constraints → Freeze Rotation Z:** ✓ (prevent spinning)
   - **Box Collider 2D** (auto-sized to sprite)

> 💡 **Tip:** Rigidbody2D with Gravity Scale = 0 allows physics-based movement without falling.

> ✅ **Success Check:** Player GameObject visible with Rigidbody2D and Collider.

---

### Step 7: Make Camera Follow Player

**Attach Camera to Player:**

1. In Hierarchy, **drag Main Camera** onto **Player** (makes it a child)
2. Set Camera **Transform → Position:** `(0, 0, -10)` (z must be negative to see 2D objects)

**Optional: Smoother Camera (Using Cinemachine):**

1. **Window → Package Manager**
2. Search: `Cinemachine`
3. Click **Install**
4. **GameObject → Cinemachine → 2D Camera**
5. In Inspector:
   - **Follow:** Drag `Player` GameObject
   - **Dead Zone/Soft Zone:** Adjust for smooth follow

(Basic parenting works fine for beginners—Cinemachine is advanced polish.)

> ✅ **Success Check:** Camera centered on player. Moving player (with scripts later) pans camera.

---

### Step 8: Import Test Environment Tile

**Create Placeholder Tile:**

1. In image editor:
   - Create **16x16 pixel** tile
   - Fill with grass green: `#8BC34A`
   - Save as: `grass_tile.png`

**Import to Unity:**

1. Drag into `Assets/Sprites/Environment/`
2. Import settings:
   - **Sprite Mode:** `Single`
   - **Pixels Per Unit:** `16`
   - **Filter Mode:** `Point (no filter)`
   - Click **Apply**

**Create Tilemap:**

1. **GameObject → 2D Object → Tilemap → Rectangular**
2. Unity creates hierarchy: `Grid` → `Tilemap`
3. Rename `Tilemap` to: `GroundTiles`

**Create Tile Palette:**

1. **Window → 2D → Tile Palette**
2. **Create New Palette** → Name: `GreenhouseTiles` → Save in `Assets/Tilemaps/`
3. Drag `grass_tile.png` from Project Window into Tile Palette
4. Save tile asset in `Assets/Tilemaps/`

**Paint Floor:**

1. In Tile Palette, select grass tile
2. Use **Brush** tool
3. Click in Scene View to paint tiles
4. Paint a 5x5 area around player

> ✅ **Success Check:** Green grass tiles appear in Scene. Game View shows floor.

---

### Step 9: Set Up Input (Legacy Input Manager)

**Verify Inputs:**

1. **Edit → Project Settings → Input Manager**
2. Expand **Axes**
3. Confirm these exist (default):
   - **Horizontal:** Left/Right, A/D
   - **Vertical:** Up/Down, W/S

**For "Interact" Action:**

1. Expand **Axes**
2. Duplicate an axis (right-click → Duplicate)
3. Rename to: `Interact`
4. Set **Positive Button:** `e`
5. Set **Alt Positive Button:** `space`

> ✅ **Success Check:** Input axes configured for top-down movement + interact.

---

### Step 10: Set Up Git Version Control

**Initialize Git:**

```bash
cd ~/Documents/Unity\ Projects/GreenhouseGuardian
git init
```

**Create .gitignore:**

```
# Unity
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/

# Visual Studio
.vs/
*.csproj
*.sln
*.suo

# OS
.DS_Store
Thumbs.db
```

**First Commit:**

```bash
git add .
git commit -m "Initial Greenhouse Guardian setup - Unity"
```

**Optional: GitHub:**

```bash
git remote add origin https://github.com/YOUR_USERNAME/greenhouse-guardian.git
git branch -M main
git push -u origin main
```

> ✅ **Success Check:** Git initialized. Project committed.

---

### Step 11: Test the Project

**Run the Game:**
1. Press **Ctrl+P** (or **Play button**)
2. Game View activates
3. You should see:
   - Player character sprite
   - Grass tile floor
   - Camera centered
4. (No movement yet—scripts needed)

**Verify Settings:**
- Sprites sharp (Point filter working)
- No "falling" (Gravity = 0)
- Top-down perspective

> ⚠️ **Warning:** Stop Play Mode before editing!

> ✅ **Success Check:** Game runs. No console errors.

---

### Unity Setup Complete!

**What You Have:**
- ✅ Greenhouse Guardian project in Unity
- ✅ Top-down settings (Gravity = 0, 640x360 resolution)
- ✅ Organized folder structure
- ✅ Player GameObject with Rigidbody2D and collision
- ✅ Camera following player
- ✅ Tilemap with grass tiles
- ✅ Input system ready
- ✅ Git version control
- ✅ Test run successful

**Next Steps:**
1. Write PlayerController script (top-down 8-direction movement)
2. Create plant prefab (with growth stages)
3. Implement watering interaction system
4. Design greenhouse interior (walls, decorations with Tilemap)
5. Add day/night cycle (lighting changes)

---

## Key Differences: Top-Down vs. Platformer Setup

**Why Greenhouse Guardian setup differs from Pixel Quest:**

| Aspect | Pixel Quest (Platformer) | Greenhouse Guardian (Top-Down) |
|--------|--------------------------|--------------------------------|
| **Gravity** | Enabled (9.8 or 980) | **Disabled (0)** |
| **Movement** | Horizontal + Jump | **4 or 8 directions (WASD)** |
| **Camera** | Side-scrolling follow | **Top-down centered** |
| **Physics** | Rigidbody2D with gravity | **Rigidbody2D, gravity = 0** |
| **Collisions** | Platforms, ground detection | **Walls, triggers (interact zones)** |
| **Perspective** | Side view | **Bird's eye view** |

> 💡 **Key Takeaway:** Top-down games need Gravity = 0 and different movement logic (no jumping!).

---

## Common Setup Issues (Top-Down Specific)

### Player "Falls" or Doesn't Move Correctly

**Cause:** Gravity not set to 0.

**Fix:**
- **Godot:** Project Settings → Physics → 2D → Default Gravity = 0
- **Unity:** Edit → Project Settings → Physics 2D → Gravity = 0
- **Also check player:** Rigidbody2D → Gravity Scale = 0 (Unity)

---

### Tiles Look Blurry

**Godot:**
- Import settings: Filter = Nearest

**Unity:**
- Import settings: Filter Mode = Point (no filter)

---

### Camera Too Zoomed Out

**Godot:**
- Camera2D → Zoom = `(2, 2)` or higher

**Unity:**
- Main Camera → Size = `3` or smaller (try 2-4 range)

---

## Next Steps for Greenhouse Guardian

**After setup:**

1. **Player Movement Script:**
   - Top-down 4-direction or 8-direction
   - Speed variable, smooth movement
   - Animation (walk cycles for each direction)

2. **Watering Mechanic:**
   - Detect nearby plants (Area2D/Trigger Collider)
   - "E" key interaction
   - Watering animation/particle effect

3. **Plant System:**
   - Plant growth stages (seedling → sprout → mature)
   - Timer-based growth
   - Water requirement tracking

4. **First Greenhouse Room:**
   - Tilemap walls, floor
   - Decorations (pots, shelves, windows)
   - Entry/exit doors

5. **Polish:**
   - Cozy background music (lo-fi, acoustic)
   - SFX (footsteps, watering, plant growth chime)
   - Day/night lighting (warm tones)

---

## Resources

**Cozy Game Inspiration:**
- **Stardew Valley** (farming sim, top-down)
- **A Short Hike** (exploration, cozy vibes)
- **Unpacking** (chill puzzle, no time pressure)

**Art Assets:**
- **Kenney.nl:** Free top-down tilesets
- **itch.io:** "Cozy game assets" tag
- **OpenGameArt.org:** Search "farm" or "garden"

**Tutorials:**
- **Godot:** Heartbeast's "Top-Down Movement" tutorial
- **Unity:** Brackeys' "Top-Down Shooting" (adapt for non-combat)

---

**Document Version:** 1.0
**Created for:** SLCC Game Development Workshop - Chapter 3
**Purpose:** First-project setup for Greenhouse Guardian (top-down cozy puzzle-sim)
**Engines Covered:** Godot 4.x, Unity 2022 LTS

**Your cozy greenhouse awaits! Start planting those virtual seeds.**
