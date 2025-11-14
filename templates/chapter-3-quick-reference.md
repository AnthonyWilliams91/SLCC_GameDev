# Chapter 3 Quick Reference Sheet

**SLCC Game Development Workshop - Development Tools & Getting Started**

Print this page and keep it at your workstation! Essential shortcuts, settings, and quick fixes for Godot and Unity.

---

## Engine Comparison at a Glance

| Feature | Godot | Unity |
|---------|-------|-------|
| **Cost** | 100% free forever | Free <$200K/year revenue |
| **Download Size** | ~50 MB | ~3-4 GB |
| **Best For** | 2D games, beginners, indie devs | 3D games, career prospects, teams |
| **Scripting** | GDScript (Python-like) | C# |
| **Learning Curve** | Gentle | Moderate |
| **Community** | Medium (growing) | Huge (millions) |
| **2D Tools** | Excellent (2D-first design) | Excellent (strong but 3D-focused) |
| **3D Tools** | Good (improving) | Excellent (industry-standard) |

**Decision Rule:** 2D pixel-art game + beginner = **Godot**. 3D game + career goals = **Unity**. Still torn? Flip a coin.

---

## Installation Quick Steps

### Godot (Windows/macOS/Linux)
1. Download from **godotengine.org/download**
2. Extract ZIP (no installer needed)
3. Run executable
4. Bypass security warnings (SmartScreen/Gatekeeper)

**Total Time:** ~5 minutes

### Unity (Windows/macOS/Linux)
1. Download **Unity Hub** from **unity.com**
2. Install Unity Hub
3. Create Unity account (free)
4. Activate Personal license (free)
5. Install Unity Editor LTS version

**Total Time:** ~30-60 minutes (large download)

---

## Interface Layout Diagrams

### Godot Interface

```
┌─────────────────────────────────────────────────────┐
│  Menu Bar: File, Scene, Project, Debug, Editor, Help│
├──────────┬────────────────────────────┬─────────────┤
│          │                            │             │
│  Scene   │       2D Viewport          │  Inspector  │
│  Dock    │    (or 3D Viewport)        │  (Node      │
│          │                            │  Properties)│
│  [Nodes] │   [Your game visuals]      │             │
│          │                            │             │
├──────────┴────────────────────────────┴─────────────┤
│  FileSystem Dock          │  Output/Debugger        │
│  [Folder structure]       │  [Errors, logs]         │
└───────────────────────────┴─────────────────────────┘
```

**Key Panels:**
- **Scene Dock (left):** Node hierarchy
- **Viewport (center):** Visual editor
- **Inspector (right):** Selected node properties
- **FileSystem (bottom-left):** Project files
- **Output (bottom-right):** Errors and logs

---

### Unity Interface

```
┌─────────────────────────────────────────────────────┐
│  Menu Bar: File, Edit, Assets, GameObject, Component│
├──────────┬────────────────────────────┬─────────────┤
│          │                            │             │
│ Hierarchy│       Scene View           │  Inspector  │
│          │    (or Game View)          │  (Component │
│ [Objects]│                            │  Properties)│
│          │   [Your game visuals]      │             │
│          │                            │             │
├──────────┴────────────────────────────┴─────────────┤
│  Project Window           │  Console                │
│  [Assets folder]          │  [Errors, warnings]     │
└───────────────────────────┴─────────────────────────┘
```

**Key Panels:**
- **Hierarchy (left):** GameObject tree
- **Scene View (center):** Visual editor
- **Inspector (right):** Component properties
- **Project (bottom-left):** Asset files
- **Console (bottom-right):** Errors and logs

---

## Essential Keyboard Shortcuts

### Godot Shortcuts

| Action | Shortcut |
|--------|----------|
| **Run Project** | F5 |
| **Run Current Scene** | F6 |
| **Stop Running** | F8 |
| **Save Scene** | Ctrl+S (Cmd+S on Mac) |
| **Open Scene** | Ctrl+O |
| **Search Help** | F1 |
| **Add Node** | Ctrl+A |
| **Duplicate Node** | Ctrl+D |
| **Delete Node** | Delete |
| **Move Tool** | W |
| **Rotate Tool** | E |
| **Scale Tool** | S |
| **Toggle 2D/3D** | Ctrl+Tab |
| **Focus Selected** | F |

---

### Unity Shortcuts

| Action | Shortcut |
|--------|----------|
| **Play Mode** | Ctrl+P (Cmd+P on Mac) |
| **Pause** | Ctrl+Shift+P |
| **Step Frame** | Ctrl+Alt+P |
| **Save** | Ctrl+S |
| **Build and Run** | Ctrl+B |
| **Select All** | Ctrl+A |
| **Duplicate** | Ctrl+D |
| **Delete** | Delete |
| **Move Tool** | W |
| **Rotate Tool** | E |
| **Scale Tool** | R |
| **Focus Selected** | F (double-tap to frame) |
| **Toggle Game/Scene** | Ctrl+1 / Ctrl+2 |
| **Open Console** | Ctrl+Shift+C |

---

## Project Settings for Pixel Art

### Godot - Pixel-Perfect Settings

**Project → Project Settings:**

| Setting | Location | Value |
|---------|----------|-------|
| **Viewport Size** | Display → Window | 640x360 (or 1920x1080) |
| **Stretch Mode** | Display → Window → Stretch | `canvas_items` |
| **Texture Filter** | Rendering → Textures | **Nearest** |
| **Snap to Pixel** | Rendering → 2D | ✓ Enabled |

**Per-Sprite Import:**
- Select sprite → Import tab → **Filter: Nearest** → Reimport

---

### Unity - Pixel-Perfect Settings

**Edit → Project Settings:**

| Setting | Location | Value |
|---------|----------|-------|
| **Screen Resolution** | Player → Resolution | 640x360 |
| **Anti-Aliasing** | Quality | **Disabled** |
| **Texture Quality** | Quality | Full Res |

**Per-Sprite Import:**
- Select sprite → Inspector:
  - **Texture Type:** Sprite (2D and UI)
  - **Filter Mode:** **Point (no filter)**
  - **Pixels Per Unit:** 16 (adjust per sprite)
  - **Compression:** None
  - Click **Apply**

---

## Common Error Messages & Quick Fixes

### Godot Errors

| Error | Cause | Fix |
|-------|-------|-----|
| **"No main scene defined"** | No main scene set | F5 → Select Current, or Project Settings → Application → Run → Main Scene |
| **Sprite looks blurry** | Linear filter enabled | Project Settings → Rendering → Textures → Filter = Nearest |
| **"Invalid get index"** | Accessing null node | Check node paths in script with `print()` statements |
| **Scene won't save** | File permission issue | Check folder isn't read-only; save as new file |
| **Can't find script** | Script not attached or wrong path | Right-click node → Attach Script, verify path |

---

### Unity Errors

| Error | Cause | Fix |
|-------|-------|-----|
| **Sprite is blurry** | Filter mode = Bilinear | Select sprite → Inspector → Filter Mode: Point → Apply |
| **"NullReferenceException"** | Accessing unassigned variable | Check Inspector: assign missing references |
| **Changes disappear** | Edited during Play Mode | ALWAYS stop Play Mode before editing! |
| **Script compilation failed** | Syntax error | Check Console → Double-click error → Fix in code editor |
| **Object not visible** | Wrong layer or camera | Check object Layer, Camera Culling Mask |
| **Physics not working** | Missing Rigidbody/Collider | Add Rigidbody2D + Collider2D components |

---

## Git Version Control Essentials

### Initial Setup (Both Engines)

```bash
# Navigate to project folder
cd /path/to/YourProject

# Initialize Git
git init

# Create .gitignore (use templates provided)
# Add Godot or Unity specific rules

# First commit
git add .
git commit -m "Initial project setup"
```

### Push to GitHub

```bash
# Create repo on GitHub first, then:
git remote add origin https://github.com/USERNAME/repo-name.git
git branch -M main
git push -u origin main
```

### Daily Workflow

```bash
# Before starting work
git pull

# After completing a feature
git add .
git commit -m "Descriptive message"
git push
```

---

## .gitignore Templates (Quick Copy)

### Godot .gitignore

```
# Godot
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

---

### Unity .gitignore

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

---

## Asset Import Settings Cheatsheet

### Sprite Import (Pixel Art)

**Godot:**
- **Filter:** Nearest
- **Compress:** Lossless
- **Mipmaps:** Off

**Unity:**
- **Texture Type:** Sprite (2D and UI)
- **Filter Mode:** Point (no filter)
- **Compression:** None
- **Pixels Per Unit:** 16 (adjust per art style)

---

### Audio Import

**Godot:**
- **Format:** .ogg (music), .wav (SFX)
- **Loop:** Enable for music tracks

**Unity:**
- **Format:** .mp3 (music), .wav (SFX)
- **Load Type:** Streaming (music), Decompress On Load (SFX)
- **Compression:** Vorbis (music), PCM (SFX)

---

### Font Import

**Godot:**
- Import .ttf or .otf → Use in Label nodes
- **Dynamic Font:** res://Fonts/yourfont.ttf

**Unity:**
- Import .ttf → Drag onto Text component
- **TextMeshPro** (recommended): Window → TextMeshPro → Font Asset Creator

---

## Troubleshooting Checklist

**Before Asking for Help, Try:**

- [ ] **Read the error message** (Console/Output panel)
- [ ] **Google the exact error** ("godot [error]" or "unity [error]")
- [ ] **Check file paths** (case-sensitive on Linux/Mac!)
- [ ] **Restart the engine** (sometimes fixes weird bugs)
- [ ] **Verify import settings** (Filter mode for sprites)
- [ ] **Check Git status** (`git status` to see changes)
- [ ] **Update engine** to latest stable version
- [ ] **Ask community:** Reddit (r/godot, r/Unity3D), Discord, Forums

---

## Essential Resources (Bookmark These!)

### Godot
- **Docs:** docs.godotengine.org
- **Reddit:** r/godot
- **Discord:** Official Godot Discord (link on godotengine.org)
- **YouTube:** GDQuest, Heartbeast

### Unity
- **Docs:** docs.unity3d.com
- **Learn:** learn.unity.com (official tutorials)
- **Reddit:** r/Unity3D
- **YouTube:** Brackeys, Code Monkey, Sebastian Lague

### Free Assets
- **Kenney.nl** (sprites, sounds, 3D models)
- **OpenGameArt.org** (community assets)
- **itch.io/game-assets** (free and paid)
- **Freesound.org** (sound effects)

### Version Control
- **GitHub Desktop:** desktop.github.com (easier than command-line)
- **Git Cheat Sheet:** education.github.com/git-cheat-sheet-education.pdf

---

## First Project Setup Checklist

**After installing your engine:**

- [ ] Create new project with clear name (no spaces!)
- [ ] Set resolution (640x360 for pixel art, or 1920x1080)
- [ ] Configure pixel-perfect rendering (Nearest/Point filter)
- [ ] Create organized folder structure (Scenes, Scripts, Sprites, Audio)
- [ ] Save main scene
- [ ] Import first test sprite
- [ ] Verify sprite is sharp (not blurry)
- [ ] Initialize Git repository
- [ ] Create .gitignore file (use templates)
- [ ] Make first commit
- [ ] (Optional) Push to GitHub
- [ ] Run test—game should launch without errors

---

## "I'm Stuck!" Decision Tree

```
Can't find a file?
 └─> Check FileSystem/Project Window
     └─> Use search bar (Ctrl+F in Unity Project Window)

Sprite is blurry?
 └─> Check import filter mode (Nearest/Point)
     └─> Check Project Settings texture filter

Game won't run?
 └─> Check Console/Output for errors
     └─> Read error message, Google it

Script error?
 └─> Double-click error in Console
     └─> Check for typos, missing semicolons (C#)

Git won't push?
 └─> Check .gitignore is correct
     └─> Verify remote URL: git remote -v

Still stuck after 15 minutes?
 └─> Ask for help! (Reddit, Discord, Forums)
```

---

## Motivation Reminder

**"Every expert was once a beginner who refused to give up."**

Installation and setup are the hardest parts—you're dealing with unfamiliar software, confusing settings, and cryptic errors. **This is normal.** Push through these first few hours, and game development becomes incredibly fun.

**Key Principles:**
- **Save often** (Ctrl+S is your friend)
- **Commit regularly** (Git is your safety net)
- **Test constantly** (Run your game every 15 minutes)
- **Ask for help** (Communities love helping beginners)
- **One feature at a time** (Don't try to build everything at once)

**You've got this!**

---

## Next Steps After Setup

**Once your project is ready:**

1. **Follow a beginner tutorial** (GDQuest for Godot, Unity Learn for Unity)
2. **Build one mechanic** (player movement first)
3. **Test it thoroughly** (does it feel good?)
4. **Add the next mechanic** (jumping, shooting, collecting)
5. **Repeat:** Build → Test → Polish → Commit → Repeat

**Finish something small.** A 5-minute game you complete is better than a 10-hour game you abandon.

---

**Document Version:** 1.0
**Created for:** SLCC Game Development Workshop - Chapter 3
**Purpose:** Quick-reference cheat sheet for development tools
**Print-Friendly:** Designed to fit on 2-3 printed pages

**Tape this to your wall, keep it in your backpack, or bookmark it. You'll use it constantly!**
