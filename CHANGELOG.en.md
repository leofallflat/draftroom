# Changelog

<a href="CHANGELOG.md">简体中文</a> · <b>English</b>

## 1.0.1 · 2026-12-29

Everyone is strongly encouraged to update to this version: from 1.0.1 on, the app tells you when a new version is out. Version 1.0.0 cannot do that, so it will not hear about later updates.

**The editor can stay closed**

This release comes from a Windows user's suggestion: a single click on a card opened the editor, which took up a good part of the screen, when all they wanted while working on titles and synopses was to see the canvas.

- Once you close the editor, clicking a card only selects it, and the editor no longer opens by itself. There are three ways to close it: the close button at the top right of the editor, the editor button in the top bar, or `⌘J` (`Ctrl+J` on Windows). It is still closed the next time you open the app.
- With the editor closed, double-click a title or a synopsis to edit it right on the card.
- To write, double-click the bottom line of a card, and the editor comes back. Double-click again to close it. Anywhere on the card other than the title and the synopsis works the same way.
- You can also select a card and press Enter, or click the editor button in the top bar. Once the editor is back, clicking a card opens it as before.
- The first time you close the editor, a note at the bottom of the window says how to bring it back.

<p align="center">
  <img src="https://leofallflat.github.io/draftroom/assets/news/1.0.1-pane-en.png" alt="1.0.1: the editor can stay closed" width="100%">
</p>

**A note when a new version is out**

- When it starts, the app asks GitHub for the latest version number, at most once a day. If there is a newer version, a note appears once at the bottom of the window, and the status bar keeps showing it. Click it to open the download page. Nothing is downloaded or installed automatically.
- The request is read-only: it asks for the version number and uploads nothing about you or your writing.
- If you want no network use at all, turn it off: the Draftroom menu on a Mac, the Help menu on Windows, untick "Check for Updates Automatically". The app then does not use the network at all, and "Check for Updates…" in the same menu checks when you ask.
- When GitHub cannot be reached, nothing is shown and nothing else is affected.
- The Mac App Store version, once it is available, will not have this: the App Store updates it.

**Fixes**

- Double-clicking a card while the editor was closed: the first click opened the editor and the canvas shifted, so the second click could land on empty canvas and leave a blank card there, or land on another card. A double-click now belongs to the card its first click was on, wherever the second one lands.
- While you are typing a title or a synopsis on a card, clicking inside it to move the cursor no longer opens the editor.
- With the editor closed, selecting another card now moves the outline highlight to it, and the editor shows that card when it opens again.
- In the English interface, words in the note at the bottom of the window are no longer cut in the middle.

Download: [Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1.dmg) · [Windows (preview)](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1-win-x64.zip)

## 1.0.0 · 2026-12-28

First release: canvas, editor, Read Through, outline, export, autosave, light, sepia, and dark appearance, in English and Simplified Chinese.

Download: [Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0.dmg) · [Windows (preview)](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0-win-x64.zip)
