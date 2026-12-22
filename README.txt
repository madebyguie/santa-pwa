Operation Save Santa - PWA package

Files
  index.html            the game (everything, including the pictures, is inside this one file)
  manifest.webmanifest  PWA manifest (name, icons, fullscreen, landscape)
  sw.js                 service worker (offline cache)
  icons/                192, 512 and 180 px icons

How to use
  1. Upload the whole folder to any HTTPS host (GitHub Pages, Netlify, Cloudflare Pages...).
     A service worker only runs on HTTPS (or localhost), not from a file on the phone.
  2. Open the address once in Safari, tap Share, then "Add to Home Screen".
  3. Open it once with internet so the fonts are cached. After that it works offline.

When you change index.html, bump CACHE in sw.js (save-santa-v1 -> v2).
Keep the host private if you do not want the Pokemon and dinosaur pictures to be public.
