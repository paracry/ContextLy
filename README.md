<p align="center">
  <img src="icon.png" width="96" alt="ContextLy icon">
</p>

<h1 align="center">ContextLy</h1>

<p align="center">
  Turn a project folder into one clean text file for AI.<br>
  <sub>by Ashu · part of the Ly tools</sub>
</p>

<p align="center">
  <a href="https://paracry.github.io/ContextLy/"><b>Open ContextLy →</b></a>
</p>

---

## What it does

ContextLy reads a project folder on your device and builds **`AI_Context.txt`**: the folder tree followed by the exact contents of the files you pick. Paste it into any AI chat or attach the file, and the AI sees your project the way it really is.

## How to use

1. **Open a project.** Drop a folder on the page or press **Choose folder**.
2. **Pick files.** Tick what the AI needs. Search, collapse folders, and check the **Ignored files** list.
3. **Generate.** Then **Copy text** or **Download file**.

Tick **Save in project folder** before generating to write `AI_Context.txt` straight into the project instead (Chrome and Edge on desktop). Your browser asks for permission the first time.

## Features

- **Respects `.gitignore`**, including nested files and `!` exceptions.
- **Skips noise automatically:** `node_modules`, `.git`, build and tool folders.
- **Keeps secrets out:** `.env`, private keys and similar files are skipped, and a warning appears if a selected file looks like it contains an API key.
- **Images and binary files** stay visible in the tree but are never included as content.
- **Size and token estimate** before you generate.
- **Remembers your selection** per project on this device.
- **Works on phones** with a regular folder upload.

## Privacy

Everything runs in your browser. No account, no server, no uploads. Selections are stored only in your browser's local storage.

## Browser support

| Feature | Chrome / Edge (desktop) | Firefox / Safari / phones |
|---|---|---|
| Open folder, pick files, copy, download | ✅ | ✅ (folder upload) |
| Drag and drop a folder | ✅ | — |
| Save in project folder | ✅ | — (download instead) |

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app. No build step, no dependencies. |
| `icon.svg`, `icon.png` | App icon, also used by HubLy. |
| `manifest.webmanifest` | Name, description, icon and color for HubLy. Not a PWA. |

## Run it yourself

Download `index.html` and open it in a browser, or fork the repo and turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).
