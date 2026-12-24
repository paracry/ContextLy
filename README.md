<p align="center">
  <img src="icon.png" alt="ContextLy logo" width="96" height="96">
</p>

<h1 align="center">ContextLy</h1>

<p align="center">
  <b>Turn a project folder into one AI-ready context file, right in your browser.</b><br>
  No install. No server. Your code never leaves your machine.
</p>

<p align="center">
  <a href="https://paracry.github.io/ContextLy/"><b>Open the live tool →</b></a>
</p>

<!-- Add a screenshot: save it as screenshot.png in the repo root, then remove this line's comment markers.
<p align="center"><img src="screenshot.png" alt="ContextLy showing a project tree and token meter" width="800"></p>
-->

> Not related to other projects named "Contextly". This one is a client-side web tool for packing local code projects for AI assistants.

---

## What it does

ContextLy scans a local code project, lets you choose which files to include, and produces **one clean file** with the folder tree and the contents of the selected files. Paste or upload that file into an AI assistant (ChatGPT, Copilot, Claude and others) so it sees your whole project at once, instead of one copied file at a time.

## Why

Sharing a codebase with an AI is tedious: you copy file by file, lose the folder structure, accidentally paste secrets or binaries, and run over the model's context limit. ContextLy does the packing for you, with sensible defaults and a clear view of what goes in and what stays out.

## Features

- **Pick a folder, get one file.** The output has a project tree plus the contents of every selected file.
- **Three output formats:** XML, Markdown and plain text.
- **Folder tree only mode:** a checkbox to share just the project structure, with no file contents.
- **Selectable file tree:** checkboxes, search, expand/collapse, and per-folder selection counts.
- **Smart exclusions by default:**
  - respects `.gitignore`
  - skips tool folders such as `node_modules` and `.git`
  - leaves out sensitive files such as `.env`, private keys and keystores
  - lists binary files (images, archives, executables, media, fonts and more) in the tree only, without their contents
- **"Not in your output" review:** a popup that groups every excluded file by reason. It has search, and you can bring back `.gitignore`d files with **Apply & rescan**.
- **Secret warning:** flags included files whose contents look like credentials or tokens.
- **Token estimate and size meter:** shows the approximate token count with a 128k marker and plain wording such as *Fits most AI chats*, *Large* or *Very large*.
- **Big-part hints:** highlights the folders and files that take up most of the project's size, so you know what to untick first.
- **Preview with Copy all:** check the result and copy the full output in one click.
- **Download or Save to folder:** the chosen save folder is remembered across sessions (permission is asked again when needed). The project folder itself is never stored.
- **Remembers your selections** for each project.

## How to use it

1. Open the [live tool](https://paracry.github.io/ContextLy/) in Chrome or Edge.
2. Pick your project folder.
3. Review the tree: untick what you don't need and check **Not in your output**.
4. Choose a format and, if you like, **Folder tree only**.
5. Click **Generate**, then **Copy all**, **Download** or **Save to folder**.

### Example output (XML)

```xml
<project name="my-app">
<directory_structure>
my-app/
├─ src/
│  ├─ main.js
│  └─ utils.js
└─ package.json
</directory_structure>
<files>
<file path="src/main.js">
...
</file>
</files>
</project>
```

## Privacy

Everything runs locally in the browser. Files are read with browser file APIs and never uploaded anywhere. No analytics, no accounts, no network requests.

## Browser support

| Browser | Support |
|---|---|
| Chrome / Edge (desktop) | Full, including Save to folder and drag-and-drop |
| Other browsers | Folder upload fallback. Save to folder and drag-and-drop may be unavailable |

## Tech

- Plain HTML, CSS and vanilla JavaScript in a single file (`index.html`), with no frameworks, build step or dependencies
- File System Access API (`showDirectoryPicker`), with a `webkitdirectory` fallback
- IndexedDB to remember the save folder; localStorage for per-project selections
- Token estimate: about 1 token per 4 bytes (a rough guide, not exact for any specific model)
- Hosted on GitHub Pages

## Author

Built by **Ashish Rai**.
