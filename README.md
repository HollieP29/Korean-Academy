# Korean Academy — Version 3.2

A responsive beginner Korean learning web app.

## Version 3.2 update
- Adds Lesson 5: Hangul writing practice with a touch- and stylus-friendly drawing canvas.
- Lets learners choose basic consonants, vowels and simple syllables to trace.
- Includes clear/reset and show/hide guide controls.
- Expands the Hangul pathway from four to five lessons while preserving previously saved lesson completion.
- Updates the service-worker cache so the browser can fetch the new version.

## Update your existing GitHub Pages website
1. Download and unzip this folder.
2. Open the `Korean_Academy` folder inside it.
3. In your existing GitHub repository, choose Add file → Upload files.
4. Upload `index.html` and `sw.js`, replacing the existing files. Keep `manifest.webmanifest` unchanged.
5. Commit the changes. After Pages finishes deploying, open `https://holliep29.github.io/Korean-Academy/?version=3-1` in Safari.

## Notes
This is a writing/drawing practice area, not automatic handwriting recognition or scoring. It is a web app/PWA prototype, not a native App Store app. Speech features depend on browser and device support. Progress is stored locally in the browser on the device being used.


Version 3.2 adds an animated Hangul stroke-order guide and an approximate handwriting shape-match score. Scores are learning feedback, not formal handwriting assessment.
