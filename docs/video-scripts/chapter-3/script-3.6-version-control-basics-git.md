# Chapter 3.6: Version Control Basics with Git
**Target Runtime:** 9-10 minutes
**Script Word Count:** ~1,350 words
**Key Topics:**
- What version control is and why it matters
- The five Git commands beginners need
- Setting up Git for Godot and Unity projects
- Pushing to GitHub for cloud backup

---

## HOOK (0:00-0:15)

[VISUAL: Computer screen with "FATAL ERROR" message, projects folder corrupted, work lost]

**[Dramatic, relatable horror story]**

Imagine: You've spent **three weeks** building your game. Player movement works. Five levels complete. You're proud.

[VISUAL: Blue screen of death, files disappearing]

Then your computer crashes. Hard drive failure. Or you accidentally delete your project folder. Or you break something and can't remember how it worked before.

**[Pause for effect]**

**All your work. Gone.**

[VISUAL: Git logo appearing, files being restored]

**Unless you used version control.**

Today, we're learning **Git**—the tool that protects you from these nightmares. Let's back up your hard work!

---

## INTRO (0:15-1:00)

[VISUAL: Title card - "Chapter 3.6: Version Control Basics with Git"]

**[Honest, setting expectations]**

Full disclosure: **This section is optional.**

If Git sounds intimidating, you can skip it for now and come back later. Your game will work fine without it.

[VISUAL: Presenter on camera, reassuring]

**But** if you have 20 minutes to spare, learning basic Git now could **save you from disaster** later.

Version control is like super-powered "Undo" that works across days, weeks, or months. It's a **safety net** for your project.

[VISUAL: Chapter roadmap with current section highlighted]

Today we're covering:
- What version control is and why it matters
- **The five Git commands** you actually need (just five!)
- Setting up Git for your project
- Pushing to GitHub for cloud backup
- GUI alternatives if you hate terminal commands

**[Encouraging]**

We'll keep this simple and practical. By the end, you'll have your project backed up safely. Let's do this!

---

## MAIN CONTENT (1:00-8:30)

### What Is Version Control? (1:00-2:00)

[VISUAL: Timeline showing save points/commits appearing]

**[Clear, foundational explanation]**

**Version control** is a system that tracks changes to your files over time, letting you:

[VISUAL: Icons appearing for each benefit]

- **Save "snapshots"** (called **commits**) of your project at any point
- **Rewind to any previous snapshot** if you break something
- **See exactly what changed** between snapshots
- **Back up your project to the cloud** (GitHub, GitLab)
- **Collaborate with teammates** (merge everyone's work safely)

**[Relatable analogy]**

Think of it like saving your progress in a video game. Except instead of one save file, you have **unlimited save points**, each with a description:
- "Added player movement"
- "Fixed jump bug"
- "Completed level 1"

[VISUAL: Save point list appearing]

If you mess up? Load any previous save.

**[Introducing Git]**

**Git** is the most popular version control system (created by Linus Torvalds, the Linux guy). It's free, open-source, and used by millions of developers.

**GitHub** is a cloud service that hosts your Git repositories online—think Dropbox, but designed for code.

---

### The Five Commands You Need (2:00-3:00)

[VISUAL: "5 Git Commands" title with commands appearing]

**[Practical, demystifying]**

Git has dozens of commands, but **95% of the time, you'll only use five**:

[VISUAL: Each command appearing with simple description]

1. **git init** – Turn your project folder into a Git repository (do this once)
2. **git add .** – Stage all changed files (prepare them for saving)
3. **git commit -m "message"** – Save a snapshot with a description
4. **git push** – Upload your commits to GitHub (cloud backup)
5. **git status** – Check what's changed (useful for seeing what you're about to commit)

**That's it.** Master these five, and you're 90% there.

Let's see them in action!

---

### Setting Up Git (3:00-4:00)

[VISUAL: Installation instructions appearing]

**[Quick, practical steps]**

**Step 1: Install Git**

[VISUAL: Download screens for each OS]

**Windows:**
- Go to **git-scm.com** → Download for Windows
- Run installer (accept defaults)
- Verify: Open Command Prompt, type `git --version`

**macOS:**
- Open Terminal, type `git --version`
- If not installed, macOS will prompt you to install Command Line Tools
- Or use Homebrew: `brew install git`

**Linux:**
```bash
# Debian/Ubuntu:
sudo apt-get install git

# Fedora:
sudo dnf install git

# Arch:
sudo pacman -S git
```

**Step 2: Configure Git (One-Time Setup)**

[VISUAL: Terminal showing config commands]

Tell Git who you are (this info appears in your commits):

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

**Example:**
```bash
git config --global user.name "Alex Developer"
git config --global user.email "alex@example.com"
```

You only do this once. Git remembers forever.

---

### Using Git with Your Project (4:00-6:30)

[VISUAL: Screen recording - terminal/command prompt]

**[Step-by-step, clear demonstration]**

Let's set up Git for your Godot or Unity project!

**Step 1: Initialize Git in Your Project**

[VISUAL: Terminal commands appearing]

1. Open Terminal (macOS/Linux) or Command Prompt (Windows)
2. Navigate to your project folder:
   ```bash
   cd "/path/to/your/Project"
   ```
   Example: `cd "C:\Users\YourName\Documents\GodotProjects\PixelQuest"`

3. Initialize Git:
   ```bash
   git init
   ```

You'll see: `Initialized empty Git repository in .../PixelQuest/.git/`

**Your project is now a Git repository!**

**Step 2: Create a .gitignore File (Critical!)**

[VISUAL: .gitignore file appearing in text editor]

Git will try to track **every file**. But some files shouldn't be tracked—like auto-generated temp files.

Create a file named **`.gitignore`** in your project folder and paste this:

**For Godot:**
```gitignore
# Godot-specific
.import/
export.cfg
export_presets.cfg

# OS-specific
.DS_Store
Thumbs.db
```

**For Unity:**
```gitignore
# Unity-specific
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Uu]ser[Ss]ettings/

# OS-specific
.DS_Store
Thumbs.db
```

[VISUAL: Note appearing - "GitHub has pre-made templates!"]

**Tip:** Search "GitHub gitignore Godot" or "GitHub gitignore Unity" for official templates.

**Step 3: Make Your First Commit**

[VISUAL: Terminal showing git commands executing]

Now let's save your first snapshot:

```bash
# Stage all files
git add .

# Commit with a message
git commit -m "Initial commit - project setup"
```

You'll see output like:
```
[main abc1234] Initial commit - project setup
 15 files changed, 243 insertions(+)
```

**You've created your first save point!**

**Step 4: Continue Working and Commit Regularly**

[VISUAL: Workflow diagram appearing]

As you develop:

1. Work on your game (add sprites, write scripts, build levels)
2. Every 30 minutes to 1 hour, commit:
   ```bash
   git add .
   git commit -m "Added player movement script"
   ```

[VISUAL: Examples of good vs bad commit messages]

**Good commit messages:**
- "Added player jump mechanic"
- "Imported level 1 tileset"
- "Fixed wall-cling bug"

**Bad commit messages:**
- "stuff" (tells you nothing)
- "asdfasdf" (lazy)

**Why commit often?** Smaller commits = more precise save points.

---

### Pushing to GitHub (Cloud Backup) (6:30-8:00)

[VISUAL: GitHub logo appearing]

**[Important, practical cloud backup]**

So far, Git only saves to your computer. If your hard drive dies, you still lose everything.

Let's back up to the cloud with **GitHub**!

**Step 1: Create a GitHub Account**

[VISUAL: GitHub signup page]

1. Go to **github.com**
2. Click **"Sign up"**
3. Create a free account
4. Verify your email

**Step 2: Create a New Repository on GitHub**

[VISUAL: GitHub new repository page]

1. Log in to GitHub
2. Click **"+"** icon (top-right) → **"New repository"**
3. Fill in:
   - **Repository name:** PixelQuest (or your game name)
   - **Description:** (optional) "A 2D platformer about a sentient pixel"
   - **Public or Private:** Choose **Private** (keeps your project secret)
   - **DO NOT** check "Initialize with README"
4. Click **"Create repository"**

**Step 3: Connect Your Local Project to GitHub**

[VISUAL: Terminal showing GitHub connection commands]

GitHub will show you setup instructions. Run these commands in your project folder:

```bash
git remote add origin https://github.com/YourUsername/PixelQuest.git
git branch -M main
git push -u origin main
```

**What these do:**
- **git remote add origin [URL]:** "This is my cloud backup location"
- **git branch -M main:** Rename branch to "main"
- **git push -u origin main:** Upload commits to GitHub

You'll be prompted for your GitHub username and password. Enter them.

[VISUAL: GitHub repository page showing uploaded files]

**Your project is on GitHub!** Refresh the page—you'll see your files.

**Step 4: Push Future Commits**

[VISUAL: Regular workflow appearing]

From now on, after committing locally, push to GitHub:

```bash
git add .
git commit -m "Added level 2 design"
git push
```

**Workflow:**
1. Work on game
2. `git add .`
3. `git commit -m "what you did"`
4. `git push` (upload to GitHub)

**Your project is now backed up in the cloud!**

---

### GUI Alternative: GitHub Desktop (8:00-8:30)

[VISUAL: GitHub Desktop interface]

**[Offering an easier option]**

Hate typing commands? Use **GitHub Desktop**!

[VISUAL: Screen recording showing GitHub Desktop workflow]

1. Download **GitHub Desktop** from **desktop.github.com**
2. Install and sign in with your GitHub account
3. **File → Add Local Repository** → Select your project folder
4. You'll see changed files in the left panel
5. Write a commit message (bottom-left)
6. Click **"Commit to main"**
7. Click **"Push origin"** (top-right) to upload to GitHub

**No terminal needed!** Visual interface for commits and pushes.

---

## RECAP (8:30-9:00)

[VISUAL: Summary with key points]

**[Confident, consolidating]**

Let's recap:

- **Version control (Git)** tracks changes, creates save points, backs up your project
- **Five essential commands:** `git init`, `git add .`, `git commit -m "message"`, `git push`, `git status`
- **`.gitignore` files** tell Git what to ignore (engine temp files)
- **GitHub** provides cloud backup—push commits to avoid losing work
- **GitHub Desktop** is a GUI alternative if you dislike terminal

[VISUAL: Green checkmark appearing]

Version control isn't required, but it's a **lifesaver** if disaster strikes.

---

## CALL-TO-ACTION (9:00-9:45)

[VISUAL: Presenter on camera, encouraging]

**[Motivational, clear next steps]**

**Your homework:** Set up Git for your project!

[VISUAL: Homework checklist]

1. Install Git
2. Navigate to your project folder
3. Run `git init`
4. Create `.gitignore` file (use templates!)
5. Make your first commit: `git add .` → `git commit -m "Initial commit"`
6. **Bonus:** Set up GitHub and push for cloud backup

**Even if you only commit once a day, that's infinitely better than losing weeks of work.**

**Next up—the final video of Chapter 3:** Creating Your First Project and Troubleshooting! We'll walk through setting up an empty Pixel Quest project, configuring settings, and fixing common issues.

[VISUAL: Next video preview - project creation screens]

By the end, you'll have a **working project ready for development**. This is the moment everything comes together.

**You're almost there!** See you in the final video!

**[End screen with links to Git documentation, GitHub Desktop, next video, community Discord]**

---

**[END OF SCRIPT - Runtime: ~9-10 minutes]**
