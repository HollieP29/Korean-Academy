# Korean Academy — Version 3.3

A responsive beginner Korean learning web app.

## Version 3.3 update — Smart Writing feedback
- Adds stroke-by-stroke feedback after Smart Check.
- Checks approximate stroke shape, length, position, number of strokes and expected order.
- Gives a specific hint for missing/extra strokes, likely order mistakes, or a stroke that needs more practice.
- Keeps a local practice history for each character, including latest and best scores, and lists characters below 75 for extra practice.
- Keeps the animated stroke guide and touch/stylus writing canvas.
- Updates the service-worker cache to Version 3.3.

## Important scoring note
The checker compares drawn paths with built-in guide templates. It is an approximate practice aid, not a trained handwriting-recognition model or a formal assessment. Its results can be affected by drawing size, finger/stylus movement and the simplified templates. Practice history is stored locally in the browser on this device.

## Update your existing GitHub Pages website
1. Download and unzip this folder.
2. Open the `Korean_Academy` folder inside it.
3. In your existing repository, choose Add file → Upload files.
4. Upload `index.html`, `sw.js` and `README.md`, replacing the existing files. Keep `manifest.webmanifest` unchanged.
5. Commit the changes. After Pages finishes deploying, open `https://holliep29.github.io/Korean-Academy/?version=3-3` in Safari.

## Notes
This is a web app/PWA prototype, not a native App Store app. Speech features depend on browser and device support. Progress and writing practice history are stored locally in the browser on the device being used.
