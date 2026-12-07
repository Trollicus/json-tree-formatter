# JSON Formatter & Tree Viewer

A standalone JSON formatter with an expandable, color-coded tree. JSON embedded inside strings can be explored as nested branches.

## Use

Open `index.html` in any modern browser. No build step, dependencies, account, or server is required. Paste JSON or open a local JSON file, then choose **Format JSON** (`Ctrl+Enter` / `Cmd+Enter`).

## Features

- Expandable objects and arrays, including recursively embedded JSON strings.
- The latest input is saved automatically in this browser, including unfinished or invalid JSON, and restored on the next visit. **Clear** removes the saved text and keeps the input blank after reload.
- Search keys and values; matching branches open automatically.
- Tree and formatted-text views, indentation options, expand/collapse all.
- Long strings collapse to a short preview by default. Use **Show full text / Hide text** per value, or turn off **Collapse long strings** to show everything. Search also finds hidden text and reveals the current match; copy and download always include the full value.
- Per-row **Copy key**, **Copy index**, and **Copy value** controls. Hover over a row or use keyboard focus to reveal them; touch layouts show them directly.
- **Copy decoded** for embedded JSON strings.
- Full-document copy and JSON download, preserving original string types.
- Numeric tokens preserved exactly, including large integers and precise decimals.
- Parse errors include line and column. Duplicate object keys are rejected instead of silently discarded.

### Copy behavior

| Control | Clipboard contents |
| --- | --- |
| Copy key | Property name without JSON quotes |
| Copy index | Array index |
| Copy value (string) | Actual string contents, without surrounding quotes or JSON escaping |
| Copy value (object/array) | Formatted JSON for the complete selected subtree |
| Copy value (number/boolean/null) | The exact JSON value |
| Copy decoded | Formatted JSON represented by an embedded string |
| Copy JSON / Download | Complete formatted document, preserving embedded strings as strings |

## Privacy and limits

JSON processing happens in the browser. The latest input is stored in this site's browser local storage on your device; it is not uploaded or synced between devices. **Clear** removes the saved text. Browser data cleanup also removes it. If browser storage is blocked or full, the input area displays a saving error and formatting still works. The app does not log pasted data and includes no analytics or third-party scripts. GitHub Pages serves the static page when hosted.

Input is limited to 5 MB. Parsing supports up to 150 nesting levels. Tree previews stop at 20,000 nodes or 100 levels; formatted-text output and download retain the complete parsed document. Up to eight successive string-encoding layers are decoded per embedded branch.

## GitHub Pages

Publish from the `main` branch and `/ (root)` under **Settings → Pages → Build and deployment → Deploy from a branch**. The `.nojekyll` file keeps hosting static. Later edits to `index.html` on `main` update the site automatically.

## Design reference

Inspired by [Curious Concept's JSON Formatter](https://jsonformatter.curiousconcept.com/). This is an independent implementation, not an affiliated or exact copy of that service.
