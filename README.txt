CLEVER BOARD - files for the installable app
=============================================

These 6 files are the whole app. Upload all of them together to a website
(GitHub Pages is free). Do not rename them.

  index.html              the app itself (PDF tools are built in; works offline)
  manifest.webmanifest    tells Chrome the app's name and icon so it can be installed
  sw.js                   keeps the app on the board so it opens without internet
  icon-192.png, icon-512.png, icon-maskable-512.png   the app icon

Quick steps (GitHub Pages)
1. Sign in at github.com and create a new repository named  clever-board
   (Public, tick "Add a README file").
2. In the repository: Add file -> Upload files. Drag in all 6 files. Commit changes.
3. Settings -> Pages -> Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
4. After a minute or two the app is at:  https://YOUR-USERNAME.github.io/clever-board/
5. On the Cleartouch, open that address in Chrome, then Chrome menu (three dots)
   -> "Install app" (or "Add to Home screen" -> Install). The Clever Board icon appears.

Updating later: upload the new files over the old ones (same names). The board picks
up the new version the next time the app is opened with internet.

Note: the installed app keeps its own autosave, pens and class lists, separate from the
claude.ai version. Use File -> Save lesson file / Open lesson file to move lessons across.
