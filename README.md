# Minimalist Notes Web Application

A clean, responsive, and intuitive **Notes Web Application** designed for seamless thought-capture, organization, and formatting. The application provides an elegant user interface available in both **Light Mode** and **Dark Mode** to adapt to any environment.

---

## 🌓 Themes

### Light Mode
Optimized for high-contrast visibility and a crisp reading experience during daytime use.
![Light Mode](notes-app1.jpg)

### Dark Mode
Engineered with soft, low-light tones to prevent eye strain during late-night productivity sessions.
![Dark Mode](notes-app.jpg)

---

## ✨ Features

### 🗂️ Advanced Organization
* **Smart Filtering:** Quickly navigate using dedicated sections for **All Notes**, **Pinned Items**, and **Trash**.
* **Notebooks:** Categorize thoughts into dedicated notebooks (e.g., *Leonce*) with real-time note counts.
* **Tagging System:** Easily generate tags directly within the text area simply by typing `#idea`.

### 📝 Text Formatting Workspace
The built-in rich-text editor supports essential markdown and typographic layouts:
* **Text Styles:** Bold (`B`), Italic (`I`), Underline (`U`), Strikethrough (`S`), and Headers (`H`).
* **Lists:** Create structured ordered or bulleted lists.
* **Blocks & Elements:** Insert quotes (`❝`), inline code tags (`</>`), highlights, links, and horizontal dividers (`—`).

### 📊 Real-Time Metadata
* Monitors document analytics instantly with an integrated **word counter**.
* Keeps track of version history via auto-saved indicators (e.g., *Edited Oct 13*).


## Architecture

```mermaid
flowchart TD
 B[Browser] --> A[React App]
 A --> N[Sidebar and filters]
 A --> L[Derived note list]
 A --> E[Rich text Editor]
 E --> S[React notes state]
 S --> L
 S --> P[localStorage]
 P --> A
```

## Actual folder tree

```text
notes-app/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   ├── components/
│   │   └── style.css
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── notes-app.jpg
├── notes-app1.jpg
├── package-lock.json
├── package.json
├── vite.config.js
└── README.md
```

## Data flow and storage

```mermaid
flowchart LR
 A[Load notes-v2 or migrate legacy notes] --> B[React state]
 B --> C[Derive tags, search and sorting]
 C --> D[Select note]
 D --> E[Edit title or HTML]
 E --> B
 B --> F[Persist JSON to localStorage]
```

Note fields: id, title, html, notebook, pinned, trashed, createdAt and updatedAt. Storage keys: notes-v2, notebooks-v2 and notes-theme. No backend or cloud synchronization. Edited timestamp is not version history.

## Run locally

React 19 and Vite 8. Use a compatible Node.js version.

```powershell
npm.cmd ci
npm.cmd run dev
```

Open the Vite URL (normally http://localhost:5173). No verified public deployment URL.

## Build and release checks

```powershell
npm.cmd run lint
npm.cmd run build
npm.cmd run preview
```

Static hosting of dist is possible. Verify create/edit, pin, trash/restore, notebooks, tags, search, legacy migration, reload persistence and mobile layout.

## Engineering findings

- Sanitize stored rich HTML before assigning innerHTML; restrict link protocols.
- Replace deprecated document.execCommand with a maintained editor approach.
- Toolbar actions use mouse-down handlers; verify keyboard accessibility.
- Handle storage quota errors and validate parsed storage shape.
- Timestamp IDs can collide. Add export/backup and automated tests.
- Existing light/dark screenshot references are preserved; image contents and current runtime fidelity were not independently verified.

Source inspection and documentation only; no runtime tests, deployment verification or application code changes.
