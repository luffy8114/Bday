HER WORLD — BIRTHDAY QUEST

1. Open this folder in VS Code.
2. Edit CONFIG at the top of script.js:
   - herName and yourName
   - memories (titles, captions, image paths)
   - letters and chaos messages
   - secretWord
   - song title/reason/src
   - finalMessage and finalPhoto
3. Put photos in images/ and use matching filenames in CONFIG.
   Example: images/photo1.jpg
4. Optional music: place an audio file in music/ and set song.src to
   "music/your-song.mp3". Use audio you have permission to share.
5. Run index.html with Live Server in VS Code.

The quest progress and future memories use localStorage in the browser.
This means they are saved in that browser/device, not synced between devices.
When you deploy online, the site itself can be opened by anyone with the link.
For cross-device editing/sync, a database such as Firebase or Supabase is a later upgrade.

To reset progress while testing, open browser DevTools Console and run:
localStorage.removeItem("herWorldCompleted");
Then refresh.
