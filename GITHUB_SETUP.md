# Setting Up FORTRESS on GitHub

## Quick Upload Guide

### 1. Initialize Repository

```bash
# Create local repository
git init
git add .
git commit -m "Initial commit: FORTRESS v1.0 - Fourth Amendment defense tool"

# Connect to GitHub
git remote add origin https://github.com/seveneyedlamb/fortress.git
git branch -M main
git push -u origin main
```

### 2. Required Files

✅ **Main Files:**
- `fortress.py` - Main application code
- `fortress_logo.png` - The Wise Wolf logo
- `fortress_images/` - Folder with 57 meme images

✅ **Documentation:**
- `README_GITHUB.md` → **Rename to `README.md`** (GitHub displays this on main page)
- `QUICK_START.md` - Quick start guide
- `BUILD_INSTRUCTIONS.md` - How to build the .exe
- `SUBSTACK_ANNOUNCEMENT.md` - Your announcement post
- `CONTRIBUTING.md` - Contribution guidelines
- `LICENSE` - MIT License

✅ **Build Files:**
- `build.bat` - Windows build script
- `.gitignore` - Ignores build artifacts

### 3. Create First Release

**On GitHub:**
1. Go to your repo
2. Click "Releases" → "Create a new release"
3. Tag: `v1.0.0`
4. Title: `FORTRESS v1.0 - Initial Release`
5. Description:
```
First public release of FORTRESS - Fourth Amendment defense tool for journalists.

**Features:**
- Customizable file generation (1,000-50,000 files)
- Suspicious images with incriminating filenames
- ZIP archives with protected speech
- Two deployment modes (scattered/contained)
- Built-in social media sharing

**Download:**
- Windows users: Download `FORTRESS.exe` below
- Python users: Clone the repo and run from source

See README for full documentation.
```

6. Upload `FORTRESS.exe` (build it first with build.bat)
7. Click "Publish release"

### 4. Rename README

**IMPORTANT:** On GitHub, rename `README_GITHUB.md` to `README.md`

This is your main repository README with badges and GitHub-optimized formatting.

### 5. Set Repository Topics

Add these topics to help people find it:
- `journalism`
- `fourth-amendment`
- `privacy`
- `security`
- `forensics`
- `windows`
- `python`
- `open-source`

### 6. Enable Issues and Discussions

**Settings → Features:**
- ✅ Issues (for bug reports)
- ✅ Discussions (for community Q&A)

### 7. Pin Repository Description

**About section (top right):**
```
🛡️ Fourth Amendment defense tool for journalists facing unlawful searches. 
Generates forensic noise to make searches prohibitively expensive. 
100% legal | Open source
```

**Website:** `https://thewisewolf.substack.com`

### 8. Share Links

**Once published, share:**
- https://github.com/seveneyedlamb/fortress
- https://github.com/seveneyedlamb/fortress/releases

**Built-in share buttons will use these URLs automatically.**

---

## Building the .exe for Release

```bash
# Install dependencies
pip install pyinstaller Pillow

# Run build script
python build.bat

# This creates FORTRESS.exe in dist/ folder
```

Upload `FORTRESS.exe` to your GitHub release.

---

## Viral Strategy

**Post on:**
1. Your Substack (use SUBSTACK_ANNOUNCEMENT.md)
2. X/Twitter with repo link
3. Reddit: r/journalism, r/privacy, r/programming
4. Hacker News
5. Journalist Signal/Telegram groups

**The repo will grow through:**
- GitHub stars (social proof)
- Built-in share buttons in the app
- Word of mouth in journalist circles
- Press coverage (hopefully)

---

**Your repository is ready to go viral. Upload and share!**
