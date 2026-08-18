# Casino Hub — DigitalOcean App Platform

Static HTML/CSS/JS site prepared for deployment from GitHub to DigitalOcean App Platform.

## Deploy

1. Upload all files from this archive to the root of a GitHub repository.
2. In DigitalOcean, open **Create > App Platform**.
3. Select **GitHub**, choose the repository and the `main` branch.
4. DigitalOcean should detect the project as a **Static Site** because `index.html` is in the repository root.
5. Keep the source directory as `/`.
6. No build command is required.
7. Keep `index.html` as the index document and `404.html` as the error document.
8. Deploy the app.

The site uses root-relative internal URLs and does not require Node.js, PHP, a database, or environment variables.
