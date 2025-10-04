# Teacher — Vercel-ready Static Project

This is a small static project (HTML / CSS / JS + placeholder assets) packaged so you can deploy it to Vercel as a static site.

## How to deploy

1. Unzip the project and push it to a GitHub repo.
2. In Vercel, choose "Import Project" → Select your GitHub repo → For framework preset choose "Other".
3. Build & Output Settings: leave the build command blank and the output directory blank (Vercel will serve static files).
4. Deploy.

## Notes

- The original files were preserved and updated so asset paths point to `assets/`.
- Placeholder images (`pic1.jpg` ... `pic8.jpg`) and `vid1.mp4` are included to avoid 404 console errors. Replace them with your real media files.
- If you see 404s in the browser console, ensure your assets are uploaded to the `assets/` folder at the project root.
- `vercel.json` is included with a small configuration for clean URLs.

Enjoy! — I created this for you so the project is Vercel-ready.
