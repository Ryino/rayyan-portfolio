# Rayyan Hassan, portfolio

A static site: no build step and no dependencies.

## Deploy on GitHub Pages

1. Create a public repository named `rayyan-portfolio`.
2. Upload everything in this folder to the top level of the repository.
3. Open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`.
4. After a minute or two the site is live at https://ryino.github.io/rayyan-portfolio/.

If you use another address, update the `og:url` and `og:image` lines near the top of `index.html`, or link previews won't show the image.

## Preview locally

Open `index.html` in a browser, or double-click `preview.bat` on Windows.

## Files

- `index.html`: the page, its styles and its code
- `data.js`: precomputed project results behind the demos
- `img/`: images and the race recording

## Credits

Satellite imagery contains modified Copernicus Sentinel data 2023. X-rays are from Kaggle's Bone Fracture Detection: Computer Vision Project dataset. Activity data is from the UCI HAR dataset (Anguita et al., 2013), CC BY 4.0. The race recording shows map data © OpenStreetMap contributors. The Archivo typeface is under the SIL Open Font License (`archivo-license.txt`).
