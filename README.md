# Yassine Lakhal — Portfolio

A static portfolio site for 3D art, animation, and video editing. It has no build step or runtime dependencies.

Live site: <https://ashend-raven.github.io/yassine-lakhal-portfolio/>

## Preview locally

From the project directory, run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

1. Push this project to a GitHub repository on the `main` branch.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. The included workflow deploys the site on every push to `main`. Its deployment URL appears in the workflow run and the Pages settings.

The workflow publishes only `index.html` and the three media folders; it leaves repository files and workflow configuration out of the deployed site.

The current media library is about 339 MiB total, with every file below GitHub's 100 MiB per-file limit. Git LFS is not required.

The 3D & Art gallery uses compact WebP previews and full-view images from `3D & Art/optimized/`, while the original PNG artwork is retained unchanged.
