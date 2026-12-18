# Chandan Mazumder — Creative Portfolio

A responsive, static portfolio website for GitHub Pages. Built with plain HTML, CSS and JavaScript — no build step, package manager or backend required.

## Preview locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

For a local development server, you can also run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `chandan-mazumder-portfolio`.
2. Upload all files and folders from this project. Keep `index.html` in the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages section. A project repository URL typically looks like `https://YOUR-USERNAME.github.io/chandan-mazumder-portfolio/`.

For a personal site at `https://YOUR-USERNAME.github.io/`, name the repository exactly `YOUR-USERNAME.github.io` and publish from the root of its `main` branch.

## Customize before publishing

- **Profile copy:** Edit the hero and About sections in `index.html`.
- **Contact email:** The contact button currently uses `chandanbdctg@gmail.com`, which appeared in the public Behance project description. Change it if you prefer another email address.
- **Project links:** Several work cards link to the Behance profile because a direct public project URL was not available during preparation. Replace those links with the exact Behance project URLs when ready.
- **Project thumbnails:** Replace the SVG files in `assets/` with exported portfolio images if you want to show the original project artwork. Keep the same filenames or update the `src` values in `index.html`.
- **Social links:** Check the LinkedIn and Behance URLs before launch.

## Included features

- Responsive desktop, tablet and mobile layouts
- Mobile navigation with keyboard Escape support
- Project filters for UI/UX, Graphic Design and Video
- Accessible landmarks, labels, skip link and reduced-motion support
- SEO description and Open Graph metadata
- Lightweight local SVG artwork and no external JavaScript dependencies

## Accuracy note

This first draft uses publicly visible information from the Behance profile `behance.net/chandanbdctg` and project listings. LinkedIn did not expose the profile content to the public web retrieval used for this draft. Collaborative projects are labelled as collaborative. Review all profile copy, links, project descriptions and contact details before publishing.
