# csvzall Lite

<img src="https://raw.githubusercontent.com/vincentlaucsb/csvzall/refs/heads/master/assets/csvzall-logo-theme-safe.png" alt="csvzall logo: a reciprocating saw cutting through a spreadsheet" width="760">

Create, view, and edit CSV files directly inside Obsidian on desktop and mobile with the bundled
csvzall WASM viewer.

csvzall Lite is a lightweight alternative to
[csvzall for Obsidian](https://github.com/vincentlaucsb/obsidian-csvzall) for people
who need basic CSV viewing and editing. It works on computers, phones, and
tablets without installing a helper binary or running a local server.

![Editing an author's name in a reading list with csvzall Lite in Obsidian's dark theme.](https://raw.githubusercontent.com/vincentlaucsb/obsidian-csvzall/main/e2e/screenshots/lite-edit.png)

If csvzall Lite saves you time, please star this repository. It helps other
Obsidian users find the plugin and helps me gauge demand for continued support.

## What It Does

- Creates new CSV files from the command palette, ribbon, or folder menu.
- Opens `.csv` files in an Obsidian pane on desktop and mobile.
- Loads the bundled WASM viewer without installing a desktop helper binary.
- Refreshes when the open CSV changes elsewhere and alerts you if you have local edits.
- Turn on **AutoSave** in a CSV, TSV, or JSON pane to save after editing. Plugin settings let you start with it on, start with it off, or hide the switch.
- Edits JSON with syntax highlighting and displays compact files with indentation while preserving their compact format on save.
  To keep another viewer as your default, turn off **Use csvzall as the default JSON viewer** and reload Obsidian. Choose **Open in csvzall** from a JSON file’s menu to open it in Lite.
- Includes an Obsidian-style mobile toolbar button for opening navigation.

## Requirements

- Obsidian on desktop or mobile.
- A local or synced Obsidian vault.
- No external `csvzall` binary is required.

## Desktop Version

For desktop-native features such as chart generation, SQLite queries, large-file
viewing through the native helper process, and managed helper binary updates,
install [csvzall for Obsidian](https://github.com/vincentlaucsb/obsidian-csvzall).

On desktop, enable either csvzall Lite for the bundled basic editor or csvzall
for the native features. Keep only one enabled at a time because both register
as the CSV file handler. On phones and tablets, use csvzall Lite.

## Privacy and Network Use

csvzall Lite does not collect telemetry and does not download executable code
at runtime. The WASM viewer assets are embedded in `main.js` and materialized
into the plugin directory when the plugin loads.

## Limitations

- This plugin focuses on CSV creation, viewing, and editing on both platforms.
- Charts, SQLite queries, and desktop helper-process features live in the
  desktop plugin.
- Very large files may still exceed what a mobile device can comfortably hold in
  memory.

## Development

This repository is generated from
[vincentlaucsb/obsidian-csvzall](https://github.com/vincentlaucsb/obsidian-csvzall).
The TypeScript source snapshot used for review lives in `mobile-src/` and
`src/`. Do not edit generated plugin assets or source snapshots here by hand;
make source changes in the desktop/source repository and sync this distribution
repo.
