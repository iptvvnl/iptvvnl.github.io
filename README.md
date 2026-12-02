# IPTVV.NL — GitHub Pages site

This folder is a Jekyll site ready to upload to GitHub Pages. It contains all 100 articles from the Blogger backup, with their original links left intact.

## Upload steps

1. Sign in to [GitHub](https://github.com) and create a new repository named **`USERNAME.github.io`**, replacing `USERNAME` with your exact GitHub username. Leave it empty (no README, no .gitignore, no license).
2. Open the new repository and click **Add file → Upload files**.
3. Drag every file and folder from this zip into the upload area: `_config.yml`, `_posts`, `index.md`, `about.md`, and `README.md`. GitHub accepts folders if you drop them onto that page.
4. Click **Commit changes**.
5. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to **main** (or `master` if that is the default), and the folder to **/ (root)**. Click **Save**.
6. Wait a minute or two, then open `https://USERNAME.github.io`. The first build can take a few minutes; a green check on the repository home page means it succeeded.

If your repository is not named `USERNAME.github.io`, the site will be at `https://USERNAME.github.io/REPO-NAME/`. In that case, set `baseurl: "/REPO-NAME"` in `_config.yml` and commit again.

## Notes

- Links inside the articles are unchanged, including the dofollow links to https://iptvv.nl/.
- There are no images in this backup, so nothing is hotlinked from Blogger.
- The articles were marked as drafts in the Blogger export (it is an editorial import bundle). They are published here as normal posts so they go live on GitHub Pages.
