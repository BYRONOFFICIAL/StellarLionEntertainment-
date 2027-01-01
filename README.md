# SLE Network website

The whole site (SLE Network home page plus SLE Markets football statistics) is one file: `index.html`.

## Publish on GitHub Pages

1. On github.com click **New repository**, name it (for example `sle-network`), keep it **Public**, and create it.
2. Click **uploading an existing file**, drag in `index.html` (and `.nojekyll`), and click **Commit changes**. The file must be at the top level of the repository, not inside a folder.
3. Go to **Settings > Pages**. Set **Source** to *Deploy from a branch*, choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait a minute or two, then open `https://YOUR-USERNAME.github.io/sle-network/`.

## If you see a 404

- The address must match your repository name exactly, for example `https://YOUR-USERNAME.github.io/sle-network/`.
- The file must be named `index.html` in lower case and sit at the top level of the repository.
- Pages must be turned on (step 3), and the first publish can take a few minutes.

## Show it in Google Sites

**Insert > Embed > By URL**, paste the address (it must start with `https://`), then resize the block and publish.

The site loads Tailwind CSS, Lucide icons and IBM Plex Mono from public CDNs, so visitors need an internet connection.
