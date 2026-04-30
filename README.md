# NoteFlow — Integrated Note-Taking & Focus Timer

A full-stack productivity web application combining rich note-taking with a Pomodoro focus timer. Built with React and vanilla HTML/CSS/JS.

---

## Features

### Note Management
- **Create, Read, Update, Delete** notes with auto-save
- **Rich-text formatting** — Bold, Italic, Code, Bullet lists
- **Category organization** — Work, Personal, Ideas, Research, Tasks
- **Live word & character count**
- **Persistent storage** via localStorage

### Pomodoro Timer
- Animated circular countdown ring
- Three modes: **Focus** (25 min), **Short Break** (5 min), **Long Break** (15 min)
- Start / Pause / Reset controls
- Configurable durations (1–60 min per mode)
- Session dot tracker

### Stats Dashboard
- Today's completed sessions
- All-time session count
- Total notes
- Current run sessions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend Framework | React 18 / Vanilla JS |
| Styling | CSS3 with custom properties |
| Typography | Playfair Display, IBM Plex Mono, IBM Plex Sans |
| Storage | localStorage (persistent) |
| Build | Vite (React version) / None (HTML version) |

---

## Getting Started

### Option A — Open Directly in Chrome (no setup)

1. Download `noteflow.html`
2. Double-click the file to open it in Chrome
3. Everything works offline instantly

### Option B — Run with React + Vite

```bash
# 1. Scaffold a new Vite React project
npm create vite@latest noteflow -- --template react
cd noteflow

# 2. Install dependencies
npm install

# 3. Replace src/App.jsx with noteflow.jsx

# 4. Start the dev server
npm run dev
```

App runs at `http://localhost:5173`

### Option B — Build for Production

```bash
npm run build
npm run preview
```

---

## Project Structure

```
noteflow/
├── noteflow.html        # Standalone single-file version (Chrome ready)
├── noteflow.jsx         # React component version
├── README.md
└── src/                 # (Vite project structure)
    ├── App.jsx
    └── main.jsx
```

---

## Usage

### Notes
- Click **+** in the sidebar to create a new note
- Click any note card to open and edit it
- Use the **category filter tabs** to filter notes by type
- Hover a note card and click **✕** to delete it
- Changes are **auto-saved** after 700ms of inactivity

### Timer
- Select a mode: **Focus**, **Short**, or **Long**
- Click **Start** to begin the countdown
- Click **Pause** to pause, **Reset** to restart
- Completed Pomodoro sessions are tracked with session dots
- Adjust durations in the **Timer Settings** section

---

## Data Persistence

All notes and statistics are saved to **localStorage** under the key `noteflow_v1`. Data survives page refreshes and browser restarts. No backend or account required.

---

## Screenshots

> _Dark editorial theme with gold accent — Playfair Display headers, IBM Plex Mono for all monospaced data._

---

## License

MIT — free to use, modify, and distribute.