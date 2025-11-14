# Chapter 3.3: Installation Guides
**Target Runtime:** 11-12 minutes
**Script Word Count:** ~1,700 words
**Key Topics:**
- System requirements for both engines
- Step-by-step Godot installation (Windows, macOS, Linux)
- Step-by-step Unity installation (Windows, macOS, Linux)
- Common troubleshooting issues and solutions

---

## HOOK (0:00-0:15)

[VISUAL: Progress bar showing "Installing..." with percentage climbing]

**[Empathetic, realistic tone]**

Software installation. Two words that can fill any developer with dread.

[VISUAL: Split-screen - smooth installation on left, error messages on right]

Sometimes it goes perfectly—download, click, done. Other times? Cryptic error messages. Permission issues. Missing dependencies. Antivirus conflicts.

**[Reassuring, confident]**

But here's the thing: **You're not doing this alone.**

[VISUAL: Presenter on camera with Godot and Unity logos]

Today, we're walking through **every single step** of installing Godot and Unity on Windows, macOS, and Linux. Plus troubleshooting for when things go wrong.

By the end of this video, you'll have your engine installed and ready. Let's do this!

---

## INTRO (0:15-0:45)

[VISUAL: Title card - "Chapter 3.3: Installation Guides"]

**[Setting expectations, honest]**

Quick reality check before we start: **This might take some time.**

Godot is super fast—we're talking minutes. Unity? Could be 30 minutes to an hour depending on your internet speed, because it's a much larger download.

[VISUAL: Download size comparison - Godot 50MB vs Unity 4GB]

Grab a coffee, stay patient, and follow each step carefully. We'll get through this together.

**[Organized, clear]**

We'll cover:
- System requirements for both engines
- Installation for **Godot** (all operating systems)
- Installation for **Unity** (all operating systems)
- Common problems and how to fix them

Let's start with system requirements!

---

## MAIN CONTENT (0:45-10:30)

### System Requirements (0:45-1:30)

[VISUAL: System requirements checklist appearing]

**[Clear, informative]**

Before you download anything, let's make sure your computer can run these engines.

**For Godot:**

[VISUAL: Godot system requirements]

- **Operating System:** Windows 10+, macOS 10.14+, Ubuntu 20.04+ (or equivalent Linux)
- **RAM:** 4 GB minimum (8 GB recommended)
- **Disk Space:** 200 MB (tiny!)
- **Graphics:** Any GPU from the last 10 years, integrated graphics are fine

If your computer is from 2015 or newer, you're almost certainly good to go.

**For Unity:**

[VISUAL: Unity system requirements]

- **Operating System:** Windows 10+, macOS 10.13+, Ubuntu 20.04+
- **RAM:** 4 GB minimum, **8 GB highly recommended**
- **Disk Space:** 4 GB for Unity Hub and Editor, plus 2-8 GB per additional module
- **Graphics:** DirectX 10 capable GPU (almost anything from 2010+)

Unity is heavier, so make sure you have the disk space before starting.

[VISUAL: Green checkmark if requirements met]

**Requirements met? Great! Let's install.**

---

### Installing Godot (1:30-4:30)

[VISUAL: Godot logo with "Installation Guide"]

**[Warm, encouraging tone - this is the easy one]**

Let's start with Godot because it's wonderfully simple. No complicated installers, no massive downloads.

**[Step-by-step, clear instructions]**

**Step 1: Download Godot**

[VISUAL: Screen recording - navigating to godotengine.org/download]

1. Open your web browser and go to **godotengine.org/download**
2. You'll see several download options

[VISUAL: Highlighting the correct download button]

Choose:
- **Godot Engine - Standard Version** (NOT the "Mono" version unless you specifically want C# support)
- **64-bit** (almost all modern computers are 64-bit)

3. Click the download button

[VISUAL: File downloading - Godot_v4.x.x_stable_win64.exe or equivalent]

A file named something like `Godot_v4.x_stable_win64.exe` will download. It's about **40-50 megabytes**. This should take seconds to a few minutes.

**[Key point about Godot's portability]**

Here's what makes Godot special: **It's portable.** No installer needed on Windows. Just download, extract, run. You can literally carry Godot on a USB stick.

**Step 2: Extract and Run (Windows)**

[VISUAL: Screen recording - extracting ZIP file]

1. The downloaded file is a **ZIP archive**. Right-click it
2. Select **Extract All...** → Choose a location (like `C:\Godot\`)
3. Open the extracted folder
4. You'll see `Godot_v4.x_stable_win64.exe`
5. **Double-click** to launch Godot

[VISUAL: Windows SmartScreen warning appearing]

**First Launch - Windows SmartScreen:**

Windows might show a warning: "Windows protected your PC." This is normal for unsigned software.

- Click **"More info"** → **"Run anyway"**

[VISUAL: Godot Project Manager opening]

Godot will open to the **Project Manager**—an empty window showing your projects list.

**Success!** Godot is installed.

**Step 2 Alternative: macOS Installation**

[VISUAL: Screen recording - macOS installation]

**[Same encouraging tone]**

On macOS:

1. Download the **macOS** version from godotengine.org/download
2. Double-click the .zip file to extract
3. You'll see **Godot.app**
4. Drag it to your **Applications** folder (optional but recommended)
5. **Right-click** Godot.app → **Open** (don't double-click the first time!)

[VISUAL: macOS Gatekeeper dialog]

6. macOS will ask "Are you sure?" → Click **"Open"**

You only have to do this bypass once. After that, you can open Godot normally.

**Step 2 Alternative: Linux Installation**

[VISUAL: Terminal commands appearing]

**[Slightly more technical but still clear]**

On Linux:

1. Download the **Linux/X11** version
2. Extract the ZIP:
   ```bash
   unzip Godot_v4.x_stable_linux.x86_64.zip
   ```
3. Make it executable:
   ```bash
   chmod +x Godot_v4.x_stable_linux.x86_64
   ```
4. Run Godot:
   ```bash
   ./Godot_v4.x_stable_linux.x86_64
   ```

**Alternative:** Use Snap, Flatpak, or your package manager (instructions in description).

**Step 3: Verify Godot Works**

[VISUAL: Godot Project Manager with "Create," "Import," "Scan" buttons visible]

If you see the **Godot Project Manager** window, congratulations! Godot is installed and ready.

We'll create a project in a later video. For now, you're all set!

---

### Installing Unity (4:30-8:30)

[VISUAL: Unity logo with "Installation Guide"]

**[Slightly more serious tone - this is more involved]**

Unity's installation is more complex than Godot's—larger download, installer required—but it's still straightforward. Let's walk through it step by step.

**Step 1: Download Unity Hub**

[VISUAL: Screen recording - navigating to unity.com]

Unity uses a two-step installation: First, **Unity Hub** (the launcher), then the **Unity Editor** itself.

1. Go to **unity.com**
2. Click **"Get Started"** or **"Download Unity"**
3. Click **"Download Unity Hub"** (Windows/macOS/Linux version)
4. A file named `UnityHubSetup.exe` (or .dmg on Mac) will download

This is just the **hub installer**, not the full editor—so it's only 1-2 MB. Quick download.

**Step 2: Install Unity Hub**

[VISUAL: Screen recording - running installer]

**On Windows:**

1. Double-click `UnityHubSetup.exe`
2. You'll see a **User Account Control** prompt → Click **Yes**
3. Follow the installer prompts:
   - Accept the license agreement
   - Choose installation location (default is fine)
   - Click **Install**
4. Wait 1-2 minutes
5. Click **Finish**

Unity Hub will open automatically.

[VISUAL: Unity Hub welcome screen]

**On macOS:**

1. Double-click the .dmg file
2. Drag **Unity Hub** to your **Applications** folder
3. Open Applications folder
4. **Right-click** Unity Hub → **Open** (bypass Gatekeeper)
5. Click **"Open"** in the security dialog

Unity Hub launches!

**On Linux:**

Download the AppImage or .deb file, then:

```bash
# For .deb:
sudo dpkg -i UnityHubSetup.deb

# For AppImage:
chmod +x UnityHub.AppImage
./UnityHub.AppImage
```

**Step 3: Create a Unity Account**

[VISUAL: Unity Hub sign-in screen]

**[Matter-of-fact, this is required]**

Unity requires an account, even for the free version. Don't worry, it's quick:

1. In Unity Hub, click **"Sign in"** (top-right corner)
2. Click **"Create account"**
3. Fill in:
   - Email address
   - Password
   - Accept terms
4. Click **"Create a Unity ID"**
5. Check your email for a verification link and click it
6. Return to Unity Hub and sign in

**Step 4: Activate Free License**

[VISUAL: Unity Hub license management screen]

1. Click your profile icon (top-right)
2. Select **"Manage Licenses"**
3. Click **"Add"** → **"Get a free personal license"**
4. Confirm you're using Unity for personal use (not earning over $200K/year)
5. Click **"Done"**

Your free license is now active!

**Step 5: Install Unity Editor (The Big Download)**

[VISUAL: Unity Hub Installs tab]

**[Warning about download size]**

Okay, here's where it gets **real**. The Unity Editor is a **3-4 GB download**. Depending on your internet speed, this could take 15 minutes to an hour.

**[Patient, encouraging tone]**

Grab that coffee I mentioned earlier. This is normal. Let's do it:

1. In Unity Hub, click the **"Installs"** tab (left sidebar)
2. Click **"Install Editor"**
3. You'll see a list of Unity versions

[VISUAL: LTS version highlighted]

Choose:
- **LTS (Long Term Support)** version (e.g., "2022.3 LTS")—this is the stable, recommended version
- **Avoid** "Alpha" or "Beta" versions

4. Click **"Install"**
5. Module selection screen appears

[VISUAL: Module checkboxes]

For beginners, select:
- ✅ **Microsoft Visual Studio Community** (code editor—needed for scripting)
- ✅ **Documentation** (offline help docs)
- ✅ **Windows/Mac Build Support** (already selected)
- Optional: Android/iOS Build Support (only if you plan mobile development)

6. Click **"Continue"**
7. Accept license terms → **"Done"**

[VISUAL: Download progress bar]

Unity will now download **3-4 GB** of files. **This will take 15-60 minutes.**

**[Encouraging, realistic]**

This is the hardest part—waiting. But once it's done, you're set. Unity will:
- Download the Editor
- Install Visual Studio Code
- Set up build modules
- Configure everything

**Step 6: Verify Installation**

[VISUAL: Unity Hub showing installed editor]

Once complete:

1. In Unity Hub's **"Installs"** tab, you'll see your Unity version listed with a green checkmark
2. Click **"Projects"** tab
3. Click **"New Project"**
4. Choose **"2D Core"** template

[VISUAL: Template loading]

If the template loads, **Unity is installed correctly!**

Don't create a project yet—we'll do that in a later video. Just verify it works, then close Unity.

---

### Troubleshooting Common Issues (8:30-10:00)

[VISUAL: "Troubleshooting" title card with wrench icon]

**[Empathetic, problem-solving tone]**

Installation didn't go smoothly? Don't panic. Here are solutions to common problems:

**Godot Issues:**

[VISUAL: Error examples with solutions]

**Problem: "Windows protected your PC" (SmartScreen)**

- **Solution:** Click **"More info"** → **"Run anyway"**
- This is safe—Godot is open-source and trusted

**Problem: Antivirus Blocks Godot**

- **Solution:** Add Godot to your antivirus **exclusion list**
- Or temporarily disable antivirus while launching the first time

**Problem: Godot Won't Launch (macOS Permission Error)**

- **Solution:** Right-click Godot.app → **"Open"** (don't double-click)
- Or: **System Preferences** → **Security & Privacy** → **"Open Anyway"**

**Problem: Missing Libraries on Linux**

- **Solution:** Install common dependencies:
  ```bash
  sudo apt-get install libgl1-mesa-glx libxcursor1 libxinerama1
  ```

**Unity Issues:**

[VISUAL: Unity error examples with solutions]

**Problem: Unity Editor Download is Extremely Slow**

- **Solution:** Pause and resume download (sometimes fixes slow speeds)
- Try downloading during off-peak hours (late night/early morning)
- Use a wired connection instead of Wi-Fi if possible

**Problem: "Unity Hub Requires Admin Rights" Error**

- **Solution:** Right-click Unity Hub → **"Run as administrator"**
- This is normal—Unity installs system-wide components

**Problem: Visual Studio Installation Fails**

- **Solution:** In Unity Hub, go to Installs → Click gear icon → **"Add Modules"**
- Re-check **Microsoft Visual Studio** → Install
- Or download Visual Studio Code separately (lightweight alternative)

**Problem: Unity Crashes on First Launch**

- **Solution:** Update graphics drivers (NVIDIA/AMD/Intel)
- Try launching in Safe Mode: Hold **Alt** while opening Unity
- Reinstall Unity Editor if corrupted

[VISUAL: Help resources appearing - forums, Discord, Reddit]

**Still stuck?** Check the description for links to:
- Godot community (Reddit r/godot, Discord)
- Unity community (Reddit r/Unity3D, Unity Forums)
- Full troubleshooting guides

**Remember:** Every developer has fought with installation issues. You're not alone!

---

## RECAP (10:00-10:45)

[VISUAL: Checklist with completed items]

**[Proud, congratulatory tone]**

Let's recap what you just accomplished:

- **System requirements checked** for both Godot and Unity
- **Godot installed**—lightweight, portable, 50 MB, ready in minutes
- **Unity installed**—Unity Hub plus Editor, 3-4 GB, requires account and license activation
- **Troubleshooting solutions** for common issues

[VISUAL: Green checkmarks appearing]

If you see the Godot Project Manager or Unity Hub with a working editor, **you did it!** Installation complete.

This is often the hardest part of getting started—technical, frustrating, out of your control. But you made it through.

**[Genuine encouragement]**

You should feel proud. You just cleared a major hurdle.

---

## CALL-TO-ACTION (10:45-11:30)

[VISUAL: Presenter on camera, excited]

**[Energetic, forward-looking]**

Your engine is installed! This is **huge progress.**

**Next up:** Engine Interface Tour! We're going to explore every panel, button, and menu in both Godot and Unity. You'll learn where everything is so you can navigate with confidence.

[VISUAL: Preview of engine interfaces - Godot and Unity side-by-side]

We'll cover:
- The viewport (where you build your game visually)
- The hierarchy/scene tree (organizing your game objects)
- The inspector (configuring properties)
- The file browser (managing your assets)
- Essential shortcuts and navigation tips

**[Call to action]**

**Your homework:** Open your engine! Just launch it and look around. Don't worry about creating a project yet—just get comfortable with seeing the interface.

Click some menus. Explore a bit. Get familiar.

[VISUAL: "Explore your engine" text with animated cursor]

And if you run into any installation issues we didn't cover, drop a comment below or join the Discord (link in description). The community is super helpful.

**[Encouraging, motivating]**

You're doing amazing. You've designed your game, chosen your engine, and installed your tools. You're **this close** to building something real.

See you in the next video where we tour the interface!

**[End screen with links to next video, troubleshooting resources, community Discord]**

---

**[END OF SCRIPT - Runtime: ~11-12 minutes]**
