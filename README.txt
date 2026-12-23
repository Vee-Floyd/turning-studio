Turning studio, iPhone home screen version

What's in this folder
  index.html            the studio itself
  three.min.js          the 3D engine (three.js r128)
  jspdf.umd.min.js      makes the PDF design sheets (jsPDF 2.5.1)
  sw.js                 lets it work offline after the first visit
  manifest.webmanifest  app name, colors and icon
  *.png                 home screen icons

How to put it on your iPhone
  1. Put this folder on any website host (for example Netlify Drop or GitHub Pages). It needs https.
  2. Open that web address in Safari on the iPhone.
  3. Tap Share, then Add to Home Screen, then Add.
  4. Open it from the home screen icon. It runs full screen and works offline after the first open.

Moving your saved designs
  Designs are stored per app. In the claude.ai page, tap Back up designs under My designs,
  then in the home screen app tap Restore from a file and pick that file.

Changing it later
  Edit the files, bump VERSION at the top of sw.js, upload again, then open the app twice
  so it picks up the new copy.
