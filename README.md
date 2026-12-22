# FlySea 432 — Vue 3 + Vite

Run `npm install`, then `npm run dev`. Production: `npm run build` and `npm run preview`. Netlify: connect repository; build settings are included.

`src/markers.json` maps code to `[strip, position, box, hex]` from the existing sorter. `localStorage` key `flysea432done` stores completed codes as a JSON array, compatible with the previous sorter on the same origin. JSON export/import supports merging across devices. No server or accounts. Browser storage is origin-specific and may be cleared. Digital colors are approximate.
