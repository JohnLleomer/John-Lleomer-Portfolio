# John Lleomer Palinsad — Portfolio

## IMPORTANT: Upload the complete website structure

The plain unstyled page appears when `style.css` or the `assets` folder is missing from the GitHub Pages publishing root.

Your repository root must look exactly like this:

```
(index.html)
(style.css)
README.md
assets/
  profile.jpg
  video-1.mp4
  video-2.mp4
  video-3.mp4
  photo-1.jpg
  photo-2.jpg
  photo-3.jpg
```

Do not upload the ZIP file itself as the website. Extract it first, then upload the files and the `assets` folder contents to the repository root. Do not put them inside an extra nested `john-lleomer-portfolio/` folder.

## GitHub Pages

1. Open your repository on github.com.
2. Go to **Add file → Upload files**.
3. Upload `index.html`, `style.css`, and `README.md`.
4. Upload all seven files inside `assets/` into a folder named `assets` in the repository root. If your mobile browser cannot upload a folder, create the `assets` folder by uploading a file with path `assets/profile.jpg`, then upload the remaining files into that same folder.
5. Commit the changes.
6. Open **Settings → Pages** and confirm the publishing source is `main` and `/ (root)`.
7. Refresh the published website. If the old version remains, wait a few minutes and refresh again.

The HTML references `style.css` and `assets/...` using relative paths, so the folder and file names must match exactly (including lowercase letters).
