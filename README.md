# Catch Coordinates

## Publish on GitHub Pages

Do **not** upload `catch-coordinates-github.zip` as a single file. GitHub does not extract uploaded ZIP files.

1. Extract the ZIP on your computer.
2. Upload **all extracted contents** to the root of the repository. `index.html` must be visible on the repository's main page, alongside `assets`, `.github`, and `manifest.webmanifest`.
3. Commit the files to the `main` branch.
4. Open **Settings → Pages** in the repository.
5. Under **Build and deployment → Source**, select **GitHub Actions**.
6. Open the **Actions** tab and wait for “Deploy game to GitHub Pages” to finish.

Your game URL will normally be:

`https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

An educational Cartesian coordinate game for phones, tablets and computers.

## Publish with GitHub Pages

1. Upload every file in this folder to the root of your GitHub repository.
2. Open **Settings > Pages**.
3. Select **Deploy from a branch**, then choose the `main` branch and `/ (root)` folder.
4. Save and open the GitHub Pages link provided.

The game uses no CDN or external library. Its animation and game logic are contained in `index.html`, while music and iOS-compatible sound effects are stored in `assets/audio`. Browsers allow audio to begin after the player presses **START LEVEL**.

The game is designed for landscape orientation.

On Android and browsers that support the Fullscreen API, press **START LEVEL** to enter full screen. On iPhone, select **Share > Add to Home Screen**, then launch Catch Coordinates from its Home Screen icon to play without the Safari toolbar.
