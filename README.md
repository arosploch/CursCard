# Deck Builder Card Game

Unity desktop project for a Balatro-style deck-building card game. Free or open-licensed art should be tracked under `Assets/` with attribution documented in `CREDITS.md` (add that file when you import packs).

## Requirements

- [Unity Hub](https://unity.com/download)
- An **LTS** Unity Editor (install from Hub; use the latest LTS shown there for long-term support)

## First-time setup (Unity project files)

This repository ships **Git metadata and docs** only until Unity generates `Assets/`, `Packages/`, and `ProjectSettings/`. Pick **one** path:

### Option A — Create the Unity project first, then connect Git

1. In Unity Hub: **Projects** → **New project** → choose **2D (URP)** or **2D (Built-in)**.
2. Set **Location** to your `GitHub` folder and **Project name** to `deck-builder-card-game`.
3. After the editor opens once, close Unity.
4. In the project folder: `git init`, add this `.gitignore`, commit, and add your remote when ready.

### Option B — You already cloned this repo (folder exists but is not a Unity project yet)

1. In Unity Hub: **New project** → same 2D template → **Location** = `GitHub`, **Project name** = `deck-builder-card-game-temp` (or any unused name).
2. After Unity creates the project, **copy** these folders into your cloned repo root (merge/replace as needed):

   - `Assets/`
   - `Packages/`
   - `ProjectSettings/`

3. Delete the temporary project folder `deck-builder-card-game-temp`.
4. Open **Add project** in Hub and select your cloned `deck-builder-card-game` folder.

Unity may upgrade packages when you open the project with a different editor version; that is normal.

## Desktop builds

1. **File** → **Build Settings**
2. Select **PC, Mac & Linux Standalone**
3. Switch **Target Platform** (Windows, macOS, or Linux), then **Build** or **Build and Run**

## Assets

Import sprites (for example Kenney CC0 packs) under `Assets/`; set **Texture Type** to **Sprite (2D and UI)** and tune **Pixels Per Unit** consistently. Keep license text and links in `CREDITS.md`.

## Repository layout (after Unity generates files)

| Path | Purpose |
|------|---------|
| `Assets/` | Scenes, scripts, art, audio |
| `Packages/` | Package manifest and lock |
| `ProjectSettings/` | Unity project settings (commit this) |

Ignored locally (see `.gitignore`): `Library/`, `Logs/`, `Temp/`, `UserSettings/`, build output folders, etc.
