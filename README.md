# FocusFlow

A lightweight, self-contained task manager and Pomodoro focus suite built with vanilla HTML, CSS, and JavaScript. Designed to run cleanly in any modern browser with zero build tools or backend servers required.

**Live Demo:** `https://arcommtechnologies.github.io/FocusFlow/`

## Features

- **Quick Task Capture:** Add tasks with due dates, priority levels (`Low`, `Medium`, `High`), category tags (`Work`, `Personal`, `Focus`, `Errands`), and **My Day** pinning.
- **Smart Views & Filtering:** Filter tasks by **My Day**, **All Tasks**, **Important**, **Completed**, list tags, search keywords, and sort order.
- **Inline Editing & Subtasks:** Click task titles to edit inline, or expand any task card to add checklists and notes.
- **Built-In Pomodoro Timer:** Dock a task as your active focus target and run 25-minute focus sessions or 5-minute breaks with an audio chime and daily session counter.
- **Local Persistence & Theme Toggle:** Automatically saves tasks, timer progress, and light/dark mode preferences in `localStorage`.
- **Keyboard Shortcut:** Press `N` anywhere outside an input field to start adding a new task.

## Getting Started

### Option 1: Use the Live Version
Visit the GitHub Pages link above to start using FocusFlow immediately. Your data stays private inside your own browser's `localStorage`.

### Option 2: Run Locally
1. Clone or download this repository (`https://github.com/ArcommTechnologies/FocusFlow.git`).
2. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox, or Safari).

## Tech Stack

- **HTML5 & CSS3** (Custom properties for dark/light theming and responsive layout)
- **Vanilla JavaScript** (DOM state management, Web Audio API chime, and `localStorage` persistence)

## License

This project is licensed under Arcomm Technologies' proprietary License. See the [LICENSE](LICENSE) file for details.
