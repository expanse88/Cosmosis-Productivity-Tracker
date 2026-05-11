# Cosmosis

Cosmosis is a single-file productivity web app for focused work sessions, lightweight task tracking, and local progress stats. It runs entirely in the browser from `index.html`.

## Overview

Cosmosis combines a Pomodoro-style timer with a mission log, session intent capture, ambient soundscapes, animated space visuals, and daily progress tracking. It is designed as a privacy-friendly focus workspace: tasks, settings, and stats are stored in the browser with `localStorage`.

## Features

- Focus timer with Focus, Short Break, and Long Break modes
- Session presets for 5, 15, 25, 45, 60, and 90 minutes
- Custom timer duration from 1 to 999 minutes
- Session intent field for naming the work before starting
- Play, pause, reset, and complete-session controls
- Animated circular progress ring
- Mission Log for adding, completing, deleting, and clearing tasks
- Daily stats for completed sessions, focus time, and tasks done
- Session goal progress in the sidebar
- Completion modal with session summary
- Browser notifications when permission is granted
- Auto-start short break option after focus sessions
- Toast notifications for app actions
- Canvas starfield, aurora background, shooting stars, and confetti
- Procedural ambient audio scenes:
  - Cosmos
  - Pulsar
  - Nebula
  - Void
  - Solar
- Volume control and completion chime
- Settings for session goal, audio preferences, and local data reset
- Responsive layout for desktop and mobile screens

## Getting Started

No build step is required.

1. Download or clone this project.
2. Open `index.html` in a modern browser.
3. Start a focus session, add tasks to the Mission Log, and track your progress.

You can also serve the folder locally:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

## How To Use

### Timer

Choose a timer mode or preset, then press the play button to start. Use reset to restart the current duration, or skip/complete to finish the current session immediately.

The Session Intent field lets you write what you are trying to finish before the timer starts.

Available modes:

| Mode | Duration |
| --- | ---: |
| Focus | 25 minutes |
| Short Break | 5 minutes |
| Long Break | 15 minutes |

Preset buttons also include 45, 60, and 90 minute sessions. The custom input accepts any value from 1 to 999 minutes.

### Mission Log

Use the Mission Log to track the tasks you want to complete during a session.

- Type a task and press Enter or the plus button to add it.
- Click a task to mark it complete.
- Use the delete button on a task to remove it.
- Use "Clear done" to remove completed tasks.

### Audio

Use the sound button to enable or mute ambient audio. Pick a soundscape from the scene buttons and adjust volume with the slider.

Audio is generated with the Web Audio API, so no audio files are required.

### Settings

The Settings view includes:

- Auto-start breaks
- Browser notifications
- Session goal: choose 2, 4, 6, or 8 sessions
- Ambient soundscapes toggle
- Completion chime toggle
- Reset today's stats
- Reset on close

Settings are saved in browser storage.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| Space | Start or pause timer |
| R | Reset timer |
| 1 | Open Focus view |
| 3 | Open Settings view |

Keyboard shortcuts are disabled while typing in inputs or selecting settings.

## Data Storage

Cosmosis stores data locally in the browser using keys prefixed with `cosmos-`.

Main stored values:

| Key | Purpose |
| --- | --- |
| `cosmos-sessions` | Completed sessions today |
| `cosmos-time` | Total focus minutes logged |
| `cosmos-tasks-done` | Number of completed tasks |
| `cosmos-streak` | Daily streak count |
| `cosmos-last-day` | Last recorded session date |
| `cosmos-tasks` | Mission Log task list |
| `cosmos-intent` | Current session intent |
| `cosmos-goal` | Daily session goal |
| `cosmos-resetOnClose` | Whether to clear tracking data on close |
| `cosmos-autobreak` | Saved auto-break setting |
| `cosmos-notif` | Saved notification setting |
| `cosmos-ambientSound` | Saved ambient sound setting |
| `cosmos-chime` | Completion chime setting |

No server, database, account, or external API is required for the app to work.

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API for the starfield background
- SVG for the timer progress ring
- Web Audio API for procedural soundscapes
- `localStorage` for browser-based persistence

## File Structure

```text
index.html
README.md
```

The HTML file contains the markup, styles, and JavaScript for the entire application.

## Browser Support

Cosmosis is intended for modern browsers with support for:

- ES6 JavaScript
- CSS Grid and Flexbox
- Canvas API
- SVG
- Web Audio API
- localStorage

Recommended browsers include current versions of Chrome, Edge, Firefox, and Safari.

## Privacy

Cosmosis keeps all app data in your browser. It does not require login, analytics, tracking scripts, or a backend service.

Note: the page imports Google Fonts, so opening it with an internet connection may request font files from Google. The productivity data itself remains local.
