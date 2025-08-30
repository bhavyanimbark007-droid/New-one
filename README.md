# JEE Prep Tracker — GitHub Pages Ready (No Build)

This is a **single-file static web app** (React via CDN + Tailwind Play CDN) that requires **no build**.
It uses browser `localStorage` to save your chapters, tasks and weekly logs.

## 3 simple steps to publish (GitHub Pages, no phone):
1. Download the ZIP and upload the folder to a **new GitHub repository** (drag & drop).
2. In the GitHub repo: Settings → Pages → Branch: **main** and folder: **/ (root)** → Save.
3. Open the provided `https://<your-username>.github.io/<repo-name>/` link once GitHub finishes.

## How to use
- Use **Auto top 3** to pick today's chapters, then mark `notes/module/pyq/races` and click **Complete & Save**.
- Use **Import** to paste MARKS JSON (array of chapter objects) to load real data.
- Data is stored locally in your browser (`localStorage` key: `jee-tracker-data`).

If you want, I can:
- Add direct MARKS fetch (if you provide the public endpoint),
- Produce a ZIP with extra examples or a pre-filled `marks.json`.

