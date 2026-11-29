# MIC-80: Second Brain 2/3 (Import & Staging view): dedicated folder/file drag-and-drop staging area with per-file analysis and target folder selection

- Project: Second Brain
- Status: done
- Priority: high
- Agent: Apu
- Parent: MIC-15
- Updated: 2026-11-17

## Request

Michele asked to remove the basic inline "Upload to the top: drop files on a folder, or [Choose files]" from the Explorer sidebar (screenshot: /home/beedme/data/workspace/personal-assistant/data/uploads/61db1d08-b9bb-4bae-8390-ecf9bf65c77d/original.png
![Attached screenshot](/api/uploads/61db1d08-b9bb-4bae-8390-ecf9bf65c77d/file)) and replace it with a dedicated, modern Import & Staging section where he can drag & drop an entire folder or files from his computer/device, see an analysis/staging plan of what will happen to each file and where it will be imported, adjust if needed, and run the batch import.

Do in /home/beedme/data/workspace/second-brain-app:
1. Remove `<UploadPanel ... />` from inside the Explorer sidebar (`web/src/App.tsx` line 76) so the Explorer sidebar is a clean, uncluttered file tree.
2. Add a dedicated **Import & Staging** view in the left activity bar (`Upload` / `FolderUp` icon in `App.tsx`, opening a full-width Staging view in the main pane or a dedicated panel):
3. **Dropzone for Folders & Files**:
  - Supports dragging and dropping **entire folders** (recursively traversing directories via `DataTransferItem.webkitGetAsEntry()` to preserve relative folder paths like `my-notes/2026/scan.pdf`) as well as multiple files, plus two clear buttons: **Select Folder** (`webkitdirectory`) and **Select Files**.
4. **Smart Staging & Analysis Table (before uploading!)**:
  - When a folder or files are dropped/selected, do NOT upload immediately. Instead, analyze them and display a clean **Staging Plan Table** showing every file with:
    1. **File & relative path** (e.g. `project-docs/spec.pdf`, `notes/idea.md`, `scan.png`) and file size.
    2. **Detected kind** badge (`PDF Document`, `Word / EPUB`, `Image / Scan`, `Markdown`, `Data / Code`, `Ignored / System` for `.DS_Store`, `Thumbs.db`, `.git`, etc., which default to `Skip`).
    3. **Planned Action** dropdown per file (plus a bulk selector at the top):
      - `Convert to Markdown` (default for PDF, EPUB, DOCX, DOC, RTF)
      - `Import as-is` (default for `.md`, `.txt`, `.csv`, `.json`, images, code)
      - `Skip` (default for hidden/system files)
    4. **Target folder in Second Brain** (editable base target folder at the top, defaulting to the currently selected Explorer folder or `wiki/inbox`, with option `[x] Preserve subfolder structure`, plus per-row target path preview showing exactly what file will be created, e.g. `wiki/inbox/project-docs/spec.md`).
5. **Batch Execution & Progress**:
  - A primary **"Import N files"** button (and **"Clear staging"** button) that executes the staged actions one by one with a progress bar and per-row live status (`Waiting` -> `Converting / Uploading…` -> `Imported → <path>` or `Error`), then refreshes the file tree!
6. Add tests in `/home/beedme/data/workspace/second-brain-app/web/tests/` covering the staging analysis table, action selection (`Convert to Markdown`, `Import as-is`, `Skip`), target folder preview, and batch import execution.

Check: open Second Brain -> Import & Staging; drop a folder or select multiple files; verify the staging table lists each file with its proposed action and target folder, and clicking Import imports them cleanly.
Rules: English UI text only. Do NOT stop to ask questions. Run tests (`npm test`), build (`npm run build`), commit and push in `/home/beedme/data/workspace/second-brain-app`.

## Last report of the agent

(none)
