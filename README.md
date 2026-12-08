# Wispr/Granola to Obsidian

Save Granola and Wispr Flow meeting notes as Obsidian notes from Raycast. Good for people on the free Granola plan, where notes expire after 30 days.

Copy the notes from Granola (the enhanced notes) or Wispr Flow, run the **Save Meeting Note** command, pick a date and folder, and press ⌘↵. The source is detected automatically and the note is converted to match Obsidian conventions.

Wispr Flow notes keep their Meeting Info and Summary; the Chat and Transcript sections are left out. Wispr notes have no date, so set the meeting date in the form (it defaults to today; for Granola notes it is filled in from the note).

## Install on a Mac

Requirements: [Raycast](https://www.raycast.com) and [Node.js](https://nodejs.org) 22 or newer.

```bash
git clone https://github.com/NavneetPra/wispr-granola-to-obsidian.git
cd wispr-granola-to-obsidian
npm install
npm run build
```

`npm run build` installs the extension into Raycast locally. The command appears as "Save Meeting Note." To update after new changes, run `npm run build` again.

The first time you run it, Raycast asks for your **Meetings Folder** (your Obsidian folder that hosts all subfolders with meeting notes in it). To change it later, open Raycast Settings, find Extensions, and select Wispr/Granola to Obsidian.

To uninstall, open Raycast Settings, find Extensions, find Wispr/Granola to Obsidian, and remove it.

## Development

```bash
npm run dev
```

This runs the extension in development mode to test changes on Raycast.
