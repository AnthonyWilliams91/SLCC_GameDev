# Installation Troubleshooting Guide

**SLCC Game Development Workshop - Chapter 3: Development Tools**

Comprehensive solutions for common installation issues with Godot and Unity on Windows, macOS, and Linux.

---

## How to Use This Guide

**When things go wrong during installation:**

1. **Don't panic.** Installation issues are normal and fixable.
2. **Identify your problem** using the table of contents below
3. **Follow the solution step-by-step**
4. **Try one solution at a time** (don't skip ahead)
5. **If still stuck**, see "Still Can't Fix It?" section at the end

**This guide covers:**
- Godot installation issues
- Unity installation issues
- Operating system-specific problems
- Common error messages and fixes
- Alternative solutions if standard installation fails

---

## Quick Diagnostic: Which Engine and OS?

**Find your section:**

### Godot Issues
- [Godot - Windows Issues](#godot-windows-issues)
- [Godot - macOS Issues](#godot-macos-issues)
- [Godot - Linux Issues](#godot-linux-issues)

### Unity Issues
- [Unity - Windows Issues](#unity-windows-issues)
- [Unity - macOS Issues](#unity-macos-issues)
- [Unity - Linux Issues](#unity-linux-issues)

### General Issues
- [Slow Download Speeds](#slow-download-speeds)
- [Insufficient Disk Space](#insufficient-disk-space)
- [Antivirus/Firewall Blocking](#antivirusfirewall-blocking)

---

## Godot Windows Issues

### Problem: "Windows protected your PC" (SmartScreen Warning)

**What You See:**
Blue window saying "Windows protected your PC" with "Don't run" button.

**Why It Happens:**
Godot is open-source and not signed with a Microsoft certificate (which costs money). Windows flags unsigned executables as potentially unsafe.

**Solution:**
1. Click **"More info"** (small text link on the warning)
2. Click **"Run anyway"** button that appears
3. Godot will launch normally

**Is This Safe?**
Yes. Godot is trusted open-source software used by thousands. The warning is just about the lack of a paid certificate, not actual malware.

> ✅ **Success Check:** Godot Project Manager window opens. You won't see this warning again for this version.

---

### Problem: Antivirus Blocks or Deletes Godot

**What You See:**
- Godot won't launch
- Antivirus notification: "Threat detected and quarantined"
- Godot .exe file disappears after download

**Why It Happens:**
Some antivirus software (especially Norton, McAfee, AVG) flag unsigned executables as suspicious.

**Solution:**

**Option 1: Add Godot to Antivirus Exclusion List (Recommended)**

1. Open your antivirus software
2. Find **Settings** → **Exclusions** (or "Whitelist" or "Exceptions")
3. Add the Godot folder path (e.g., `C:\Godot\`)
4. Restore Godot from quarantine (check antivirus "Quarantine" or "Virus Chest")
5. Re-download Godot if needed
6. Launch Godot—should work now

**Option 2: Temporarily Disable Antivirus (Less Recommended)**

1. Right-click antivirus icon in system tray
2. Select **"Disable protection"** or **"Pause protection"**
3. Choose **15 minutes**
4. Launch Godot
5. Re-enable antivirus after first launch

> ⚠️ **Warning:** Only disable antivirus temporarily. Don't leave it off permanently.

> ✅ **Success Check:** Godot launches without being blocked. Antivirus shows Godot as excluded.

---

### Problem: Godot Won't Launch (Double-Click Does Nothing)

**What You See:**
Double-clicking Godot.exe does nothing. No window opens, no error message.

**Why It Happens:**
- Missing Visual C++ Redistributables
- Corrupted download
- Running 32-bit version on incompatible system

**Solution:**

**Step 1: Install Visual C++ Redistributables**
1. Go to: `https://aka.ms/vs/17/release/vc_redist.x64.exe`
2. Download and run the installer
3. Restart computer
4. Try launching Godot again

**Step 2: Verify Download Integrity**
1. Delete the current Godot download
2. Re-download from **godotengine.org/download**
3. Make sure you choose **64-bit** version (NOT 32-bit)
4. Extract the ZIP completely
5. Try launching again

**Step 3: Check Compatibility**
1. Right-click Godot.exe → **Properties**
2. Go to **Compatibility** tab
3. Check **"Run this program as an administrator"**
4. Click **Apply** → **OK**
5. Try launching

> ✅ **Success Check:** Godot Project Manager opens.

---

### Problem: "Failed to Initialize Graphics" Error

**What You See:**
Error message: "Unable to initialize graphics" or similar when launching Godot.

**Why It Happens:**
Outdated or incompatible graphics drivers.

**Solution:**

**Step 1: Update Graphics Drivers**

**For NVIDIA:**
1. Go to: `https://www.nvidia.com/Download/index.aspx`
2. Enter your GPU model (check Device Manager if unsure)
3. Download and install latest driver
4. Restart computer

**For AMD:**
1. Go to: `https://www.amd.com/en/support`
2. Auto-detect your GPU or manually select
3. Install latest driver
4. Restart computer

**For Intel Integrated Graphics:**
1. Go to: `https://www.intel.com/content/www/us/en/download-center/home.html`
2. Search for "graphics drivers"
3. Download for your Intel generation
4. Install and restart

**Step 2: Use Compatibility Renderer**
If drivers don't fix it:
1. Download Godot **"Compatibility"** renderer version instead of "Forward+" renderer
2. Or launch Godot with OpenGL flag (create shortcut, edit target, add `--rendering-driver opengl3`)

> ✅ **Success Check:** Godot launches without graphics errors.

---

## Godot macOS Issues

### Problem: "Godot cannot be opened because it is from an unidentified developer"

**What You See:**
macOS Gatekeeper dialog saying app is from unidentified developer.

**Why It Happens:**
macOS security blocks apps not downloaded from the App Store or signed by Apple-approved developers.

**Solution:**

**Method 1: Right-Click to Open (Easiest)**
1. Open **Finder** → **Applications** (or wherever you placed Godot.app)
2. **Right-click** (or Control + Click) **Godot.app**
3. Select **"Open"** from menu (don't double-click!)
4. Dialog appears: "macOS cannot verify..." → Click **"Open"**
5. Godot launches—you only need to do this once

**Method 2: System Preferences Override**
1. Try to open Godot normally (double-click)
2. It gets blocked
3. Go to **System Preferences** → **Security & Privacy**
4. At the bottom, you'll see: "Godot was blocked from opening"
5. Click **"Open Anyway"** button
6. Confirm in next dialog

> ✅ **Success Check:** Godot Project Manager opens. Future launches work normally.

---

### Problem: Godot Crashes Immediately on Launch (macOS)

**What You See:**
Godot icon bounces in dock, then disappears. Or crash report dialog.

**Why It Happens:**
Incompatible macOS version, corrupted download, or Rosetta issue (M1/M2 Macs).

**Solution:**

**Step 1: Check macOS Version**
1. **Apple menu** → **About This Mac**
2. Verify you have **macOS 10.14 (Mojave) or newer**
3. If older, update macOS or use an older Godot version (3.x)

**Step 2: Download Correct Version for Your Mac**

**For Apple Silicon (M1/M2/M3):**
- Download **"macOS Universal"** version (works on both Intel and Apple Silicon)

**For Intel Macs:**
- Download standard **"macOS"** version

**Step 3: Install Rosetta (M1/M2/M3 Macs Only)**
If using older Godot version (3.x) on Apple Silicon:
```bash
/usr/sbin/softwareupdate --install-rosetta --agree-to-license
```

**Step 4: Grant Permissions**
1. **System Preferences** → **Security & Privacy** → **Privacy**
2. Check **Accessibility**, **Files and Folders**, **Full Disk Access**
3. Add Godot to allowed apps if needed

> ✅ **Success Check:** Godot stays open without crashing.

---

### Problem: "Damaged and can't be opened" Error (macOS)

**What You See:**
"Godot.app is damaged and can't be opened. You should move it to the Trash."

**Why It Happens:**
macOS quarantine attribute on downloaded files.

**Solution:**

**Remove Quarantine Attribute:**
1. Open **Terminal** (Applications → Utilities → Terminal)
2. Type (don't press Enter yet):
   ```bash
   xattr -cr
   ```
3. Drag **Godot.app** from Finder into the Terminal window (path auto-fills)
4. Press **Enter**
5. Try opening Godot again

**Full Command Example:**
```bash
xattr -cr /Applications/Godot.app
```

> ✅ **Success Check:** "Damaged" error disappears, Godot opens.

---

## Godot Linux Issues

### Problem: "Permission Denied" When Running Godot

**What You See:**
```
bash: ./Godot_v4.x.x_stable_linux.x86_64: Permission denied
```

**Why It Happens:**
Downloaded file doesn't have execute permissions.

**Solution:**

1. Open terminal in the Godot folder
2. Run:
   ```bash
   chmod +x Godot_v4.x.x_stable_linux.x86_64
   ```
3. Launch:
   ```bash
   ./Godot_v4.x.x_stable_linux.x86_64
   ```

> ✅ **Success Check:** Godot launches without permission error.

---

### Problem: Missing Libraries Error

**What You See:**
```
error while loading shared libraries: libGL.so.1: cannot open shared object file
```
(Or similar for other .so files)

**Why It Happens:**
Your Linux distro is missing required system libraries.

**Solution:**

**For Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install libgl1-mesa-glx libxcursor1 libxinerama1 libxrandr2 libxi6 libasound2
```

**For Fedora:**
```bash
sudo dnf install mesa-libGL libXcursor libXinerama libXrandr libXi alsa-lib
```

**For Arch Linux:**
```bash
sudo pacman -S mesa libxcursor libxinerama libxrandr libxi alsa-lib
```

> ✅ **Success Check:** Godot launches without missing library errors.

---

### Problem: Godot Crashes on Launch (Linux)

**What You See:**
Segmentation fault or "Godot Engine Editor has stopped working."

**Why It Happens:**
Outdated graphics drivers, Wayland vs X11 issues, or incompatible GPU.

**Solution:**

**Step 1: Update Graphics Drivers**

**For NVIDIA:**
```bash
# Ubuntu
sudo ubuntu-drivers autoinstall
# Or manually install proprietary driver via Software & Updates
```

**For AMD:**
```bash
# Usually works out-of-box, but update mesa
sudo apt-get install mesa-vulkan-drivers
```

**Step 2: Force X11 (If Using Wayland)**
Godot works better on X11:
1. Log out
2. At login screen, click gear icon
3. Select **"Ubuntu on Xorg"** (or your distro's X11 session)
4. Log in and try Godot

**Step 3: Try Older Godot Version**
If GPU is very old:
- Download Godot 3.x instead of 4.x (lower requirements)

> ✅ **Success Check:** Godot runs without crashing.

---

## Unity Windows Issues

### Problem: Unity Hub Installation Fails

**What You See:**
Installer stops with error: "Installation failed" or "Could not write to directory."

**Why It Happens:**
Insufficient permissions or antivirus blocking.

**Solution:**

**Step 1: Run as Administrator**
1. **Right-click** `UnityHubSetup.exe`
2. Select **"Run as administrator"**
3. Click **"Yes"** on UAC prompt
4. Follow installation prompts

**Step 2: Disable Antivirus Temporarily**
1. Pause antivirus for 15 minutes
2. Run installer
3. Re-enable antivirus after installation

**Step 3: Install to Different Location**
If `C:\Program Files\` fails:
1. Run installer
2. Choose **Custom Installation**
3. Change path to `C:\Unity Hub\` (no Program Files)
4. Complete installation

> ✅ **Success Check:** Unity Hub opens successfully.

---

### Problem: Unity Editor Download is Extremely Slow or Stalls

**What You See:**
Download stuck at X%, or downloading at <100 KB/s (when your internet is faster).

**Why It Happens:**
Unity servers congested, firewall throttling, or interrupted connection.

**Solution:**

**Step 1: Pause and Resume Download**
1. In Unity Hub, click **Pause** on download
2. Wait 10 seconds
3. Click **Resume**
4. Often fixes slow speeds

**Step 2: Change Download Location**
Unity might be trying a slow server:
1. In Unity Hub, go to **Preferences** → **Downloads**
2. Change **Download Location** to a different drive (if available)
3. Retry download

**Step 3: Download During Off-Peak Hours**
Unity servers are slower during daytime (US/Europe):
- Try late night or early morning
- Weekends sometimes better than weekdays

**Step 4: Check Firewall**
1. **Windows Defender Firewall** → **Allow an app through firewall**
2. Find **Unity Hub** → Check both **Private** and **Public**
3. Retry download

> ✅ **Success Check:** Download completes at reasonable speed (300+ KB/s minimum).

---

### Problem: "Failed to Initialize Unity Graphics" on Launch

**What You See:**
Unity Editor won't open, error about graphics initialization.

**Why It Happens:**
Outdated GPU drivers or incompatible graphics hardware.

**Solution:**

**Step 1: Update Graphics Drivers** (Same as Godot section above)

**Step 2: Force DirectX 11 (If DX12 Fails)**
1. Create Unity shortcut
2. Right-click → **Properties**
3. In **Target** field, add `-force-d3d11` at end:
   ```
   "C:\Program Files\Unity\Hub\Editor\2022.3.x\Editor\Unity.exe" -force-d3d11
   ```
4. Click **OK**, launch from this shortcut

**Step 3: Launch in Safe Mode**
1. Hold **Alt** key while double-clicking Unity Hub
2. Select **Safe Mode** (skips project loading, uses basic graphics)
3. If this works, problem is project-specific or graphics settings

> ✅ **Success Check:** Unity Editor opens successfully.

---

### Problem: Visual Studio Installation Fails During Unity Setup

**What You See:**
Unity Hub says Visual Studio installation failed, or VS Code is missing.

**Why It Happens:**
Visual Studio installer encountered an error (separate from Unity).

**Solution:**

**Option 1: Retry Module Installation**
1. In Unity Hub, go to **Installs** tab
2. Click **gear icon** on your Unity version
3. Select **Add Modules**
4. Re-check **Microsoft Visual Studio Community**
5. Click **Done** → Reinstall

**Option 2: Install Visual Studio Code Separately (Lightweight Alternative)**
1. Go to: `https://code.visualstudio.com/`
2. Download and install VS Code
3. In Unity: **Edit** → **Preferences** → **External Tools**
4. Set **External Script Editor** → **Visual Studio Code**

**Option 3: Install Visual Studio 2022 Manually**
1. Go to: `https://visualstudio.microsoft.com/downloads/`
2. Download **Community** edition (free)
3. Install with **"Game development with Unity"** workload
4. Unity will auto-detect it

> ✅ **Success Check:** Unity opens scripts in Visual Studio or VS Code when double-clicked.

---

## Unity macOS Issues

### Problem: Unity Hub "Damaged" Error (macOS)

**What You See:**
"Unity Hub is damaged and can't be opened."

**Why It Happens:**
macOS quarantine attribute (same as Godot issue).

**Solution:**

Open Terminal and run:
```bash
xattr -cr /Applications/Unity\ Hub.app
```

Then launch Unity Hub normally.

> ✅ **Success Check:** Unity Hub opens without "damaged" error.

---

### Problem: Unity Editor Crashes on Launch (macOS)

**What You See:**
Unity Editor icon bounces, then crashes or hangs.

**Why It Happens:**
Incompatible macOS version, insufficient permissions, or M1/M2 compatibility issue.

**Solution:**

**Step 1: Check macOS Version**
- Unity requires **macOS 10.13 (High Sierra)** or newer
- Go to **Apple menu** → **About This Mac** to check

**Step 2: Grant Full Disk Access**
1. **System Preferences** → **Security & Privacy** → **Privacy**
2. Select **Full Disk Access**
3. Click **+** button, add **Unity Hub** and **Unity Editor**
4. Restart Unity Hub

**Step 3: For M1/M2 Macs: Install Rosetta (If Using Older Unity)**
```bash
/usr/sbin/softwareupdate --install-rosetta --agree-to-license
```

Modern Unity versions (2021.2+) have native Apple Silicon support.

> ✅ **Success Check:** Unity Editor opens and loads project.

---

## Unity Linux Issues

### Problem: Unity Hub Won't Launch (Linux)

**What You See:**
Double-clicking Unity Hub AppImage does nothing.

**Why It Happens:**
AppImage not marked as executable or missing FUSE.

**Solution:**

**Step 1: Make Executable**
```bash
chmod +x UnityHub.AppImage
./UnityHub.AppImage
```

**Step 2: Install FUSE (If Needed)**
```bash
# Ubuntu/Debian
sudo apt-get install fuse libfuse2

# Fedora
sudo dnf install fuse fuse-libs

# Arch
sudo pacman -S fuse2
```

**Step 3: Extract and Run (If AppImage Fails)**
```bash
./UnityHub.AppImage --appimage-extract
cd squashfs-root
./unityhub
```

> ✅ **Success Check:** Unity Hub opens successfully.

---

### Problem: Missing .NET Dependencies (Linux)

**What You See:**
Unity Editor fails to launch with missing library errors (libssl, libicu, etc.).

**Why It Happens:**
Unity on Linux needs specific library versions.

**Solution:**

**For Ubuntu 22.04+:**
```bash
sudo apt-get install libssl1.1 libicu70
```

**If those aren't available:**
```bash
# Add repository for older libssl
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb
```

**General Dependencies:**
```bash
sudo apt-get install libgconf-2-4 libglu1-mesa libxcursor1 libxinerama1
```

> ✅ **Success Check:** Unity Editor launches without library errors.

---

## General Issues (All Engines)

### Slow Download Speeds

**Solutions:**

1. **Pause and resume download** (sometimes resets to faster server)
2. **Use wired connection** instead of Wi-Fi
3. **Download during off-peak hours** (late night/early morning)
4. **Check firewall/antivirus** isn't throttling
5. **Try different network** (mobile hotspot, library, campus Wi-Fi)

---

### Insufficient Disk Space

**For Windows:**
1. **Disk Cleanup:** Search "Disk Cleanup" → Clean system files
2. **Uninstall unused programs:** Settings → Apps
3. **Move files:** Move documents/videos to external drive

**For macOS:**
1. **Apple menu** → **About This Mac** → **Storage** → **Manage**
2. Empty Trash, delete old downloads, offload unused apps

**For Linux:**
```bash
# Check disk space
df -h

# Clean package cache
sudo apt-get clean
sudo apt-get autoremove
```

---

### Antivirus/Firewall Blocking

**Whitelist These:**

**For Godot:**
- `Godot_v4.x.x_stable_win64.exe` (or macOS/Linux equivalent)
- Entire Godot folder

**For Unity:**
- `Unity Hub.exe` (entire Unity Hub folder)
- `Unity.exe` (Unity Editor installation folders)

**Windows Defender Firewall:**
1. **Control Panel** → **Windows Defender Firewall**
2. **Allow an app through firewall**
3. Click **Change settings** → **Allow another app**
4. Browse to executable, click **Add**

---

## Still Can't Fix It?

**If none of the above solutions work:**

### 1. Check Official Troubleshooting
- **Godot:** `https://docs.godotengine.org/en/stable/tutorials/troubleshooting.html`
- **Unity:** `https://support.unity.com/`

### 2. Search Specific Error Messages
- Copy the exact error message
- Google: `"[error message]" godot` or `"[error message]" unity`
- Check Stack Overflow, Reddit, official forums

### 3. Ask Community for Help

**Godot:**
- Reddit: r/godot
- Discord: Godot Engine official Discord
- Forum: forum.godotengine.org

**Unity:**
- Reddit: r/Unity3D
- Forum: forum.unity.com
- Unity Answers: answers.unity.com

### 4. Try Alternative Installation Methods

**Godot:**
- Try Snap or Flatpak version (Linux)
- Try older version (3.x instead of 4.x)

**Unity:**
- Try different Unity version (older LTS release)
- Install on different drive
- Use Unity Hub Beta (sometimes more stable)

### 5. Use School/Library Computers

If your personal computer won't work:
- Check if SLCC computer labs have engines pre-installed
- Public libraries often have dev tools
- Borrow a friend's computer temporarily

---

## Prevention: Avoiding Future Issues

**Before Installing:**
- [ ] Check system requirements
- [ ] Ensure 5+ GB free disk space (Unity) or 500 MB (Godot)
- [ ] Update operating system
- [ ] Update graphics drivers
- [ ] Disable antivirus temporarily (re-enable after)

**During Installation:**
- [ ] Download from official sites only (godotengine.org, unity.com)
- [ ] Don't interrupt downloads
- [ ] Run installers as administrator (Windows)
- [ ] Grant all requested permissions (macOS/Linux)

**After Installation:**
- [ ] Add engine to antivirus exclusions
- [ ] Create desktop shortcuts for easy access
- [ ] Verify installation with test project
- [ ] Bookmark official docs

---

## Quick Reference: Error Message Decoder

| Error Message | Likely Cause | Quick Fix |
|--------------|--------------|-----------|
| "Windows protected your PC" | Unsigned executable | Click "More info" → "Run anyway" |
| "Permission denied" | No execute permission (Linux) | `chmod +x filename` |
| "Damaged and can't be opened" | macOS quarantine | `xattr -cr /path/to/app` |
| "Failed to initialize graphics" | Outdated GPU drivers | Update drivers |
| "Missing libraries" | Missing system dependencies (Linux) | Install required packages |
| "Installation failed" | Insufficient permissions | Run as administrator |
| "License not found" (Unity) | License not activated | Unity Hub → Manage Licenses |

---

**Document Version:** 1.0
**Created for:** SLCC Game Development Workshop - Chapter 3
**Purpose:** Troubleshooting guide for Godot and Unity installation issues
**Last Updated:** 2024

**Remember: Every developer faces installation issues. You're not alone, and it's always fixable!**
