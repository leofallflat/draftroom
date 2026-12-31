# Changelog

<a href="CHANGELOG.md">简体中文</a> · <b>English</b>

## 1.1.0 · 2026-12-31

**New**

- Automatic updates. Draftroom downloads new versions in the background, and you have the new one the next time you open it. To turn this off, uncheck "Update Automatically" in the Draftroom menu on Mac or the Help menu on Windows.
- Draftroom for Windows is now an installer: double-click it to install. After that, you can double-click a `.draftroom` project package to open it.
- You can give a line its own color. Click the line and choose one in the toolbar that appears.
- The minimap shows which part of the canvas you're looking at. When you select text, the status bar shows the count for the selection.

**Saving**

- If a project folder is moved or a file is damaged, you can still get your writing back.
- Draftroom keeps earlier versions of your text in the project's `backups` folder.

**Fixes**

- The window could go blank when something went wrong in the interface.
- On a smaller screen than last time, part of the window could be off the screen.
- Windows: You could see "Save failed" while sync or antivirus software was using a file.
- Other bug fixes and usability improvements.

1.0.1 and 1.0.0 can't update themselves yet, so you'll need to download and install this version yourself. Your settings carry over automatically.

Download: [Mac](https://github.com/leofallflat/draftroom/releases/download/v1.1.0/Draftroom-1.1.0.dmg) · [Windows](https://github.com/leofallflat/draftroom/releases/download/v1.1.0/Draftroom-1.1.0-win-x64.exe)

## 1.0.1 · 2026-12-29

I strongly recommend updating to 1.0.1. Draftroom can now let you know when a new version is available. If you stay on 1.0.0, you won't get those notifications.

**Working with the editor closed**

A Windows user asked if they could arrange cards on the canvas without opening the editor every time they clicked one.

Now, once you close the editor, clicking a card just selects it. The editor stays closed even after you restart Draftroom.

- Double-click a title or synopsis to edit it on the card.
- Double-click anywhere else on the card to open the editor. Double-click there again to close it.
- You can also use `⌘J` (`Ctrl+J` on Windows) to open or close the editor.

<p align="center">
  <img src="https://leofallflat.github.io/draftroom/assets/news/1.0.1-pane-en.png?v=2" alt="1.0.1: the editor can stay closed" width="100%">
</p>

**Update notifications**

The Mac and Windows versions you download here check GitHub for updates at startup, at most once a day. Click the notification in the status bar to open the download page. Draftroom doesn't download or install updates automatically.

Draftroom only checks the version number. It never uploads your writing or personal information.

To work entirely offline, uncheck "Check for Updates Automatically" in the Draftroom menu on Mac or the Help menu on Windows. You can still choose "Check for Updates…" from the same menu.

Once the Mac App Store version is available, the App Store will handle its updates.

**Fixes**

- Double-clicking a card sometimes created a blank card or opened the wrong one.
- Clicking in a title or synopsis while editing it opened the editor.
- With the editor closed, the outline sometimes highlighted the previous card.
- Messages at the bottom of the window sometimes split English words across lines.

Download: [Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1.dmg) · [Windows (preview)](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1-win-x64.zip)

## 1.0.0 · 2026-12-28

First release: canvas, editor, Read Through, outline, export, autosave, light, sepia, and dark appearance, in English and Simplified Chinese.

Download: [Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0.dmg) · [Windows (preview)](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0-win-x64.zip)
