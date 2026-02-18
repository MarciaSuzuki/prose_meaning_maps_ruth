# Prose Meaning Maps

**Tripod Method for AI-Assisted Oral Bible Translation**

OBT Lab · Shema Bible Translation · YWAM Kansas City · University of the Nations  
Contact: [marcia.suzuki@uofn.edu](mailto:marcia.suzuki@uofn.edu)

---

## What is this?

A web application for creating **Prose Meaning Maps** — structured descriptions of biblical passages that guide faithful oral Bible translation into low-resource languages without relying on bridge language word-for-word transfer.

The app supports the full three-level mapping workflow:

- **Level 1 — The Movement**: Arc, emotional trajectory, theological significance, pacing
- **Level 2 — The Scenes**: Exhaustive analysis of people, places, objects, actions, and communicative purpose for each episode
- **Level 3 — The Propositions**: Semantic slot-filler blocks for every verse — clean, labeled, no biblical sentences

Outputs are auto-generated as structured JSON, ready for the Tripod Method encoding pipeline.

---

## Features

- Instructions and methodology guide
- Complete worked example (Ruth 1:1–7)
- Editable form with dynamic scene and proposition blocks
- Auto-generated JSON output
- Download JSON / copy to clipboard
- Auto-save to browser localStorage
- Floating AI assistant for methodology questions
- Clickable final checklist

---

## Deploying to GitHub Pages

### Step 1 — Create a GitHub repository

1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it `prose-meaning-maps` (or anything you prefer)
4. Set visibility to **Public** (required for free GitHub Pages)
5. Click **Create repository**

### Step 2 — Upload the file

**Option A — GitHub web interface (simplest):**
1. In your new repository, click **Add file → Upload files**
2. Drag and drop `index.html`
3. Click **Commit changes**

**Option B — Git command line:**
```bash
git clone https://github.com/YOUR-USERNAME/prose-meaning-maps.git
cd prose-meaning-maps
cp /path/to/index.html .
git add index.html
git commit -m "Initial deployment"
git push origin main
```

### Step 3 — Enable GitHub Pages

1. In your repository, go to **Settings → Pages**
2. Under **Source**, select **Deploy from a branch**
3. Select branch: **main**, folder: **/ (root)**
4. Click **Save**

### Step 4 — Access your app

After 1–2 minutes, your app will be live at:
```
https://YOUR-USERNAME.github.io/prose-meaning-maps/
```

Share this URL with your team.

---

## AI Assistant

The floating assistant button uses the Anthropic API. The API key is handled server-side in the Claude.ai environment. If you are deploying this independently and want the assistant to work, you will need to add your own Anthropic API key. Contact marcia.suzuki@uofn.edu for guidance.

---

## Files

```
index.html          — Complete self-contained application (all HTML, CSS, JS embedded)
README.md           — This file
```

---

## Methodology

This tool implements the Prose Meaning Map component of the **Tripod Method**, developed by Marcia Suzuki at the OBT Lab, Shema Bible Translation, in partnership with the Ready Vessels Project at the University of the Nations / YWAM Kansas City.

The Tripod Method combines:
- **Meaning Maps** (semantic representations)
- **Language Archive** (tagged authentic speech)
- **Concept Bank** (validated biblical terms)

For methodology questions: [marcia.suzuki@uofn.edu](mailto:marcia.suzuki@uofn.edu)
