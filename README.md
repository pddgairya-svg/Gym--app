# Iron Pulse Fitness

A complete, modern, mobile-responsive single-page static website for a fitness gym. Built with pure HTML5, CSS3, and Vanilla JavaScript.

## Features

- **No Build Tools:** Pure static files, ready to drop into GitHub Pages.
- **Mobile-First Responsive Design:** Looks great on phones, tablets, and desktops.
- **Vanilla JS Interactivity:** Smooth scrolling, mobile hamburger menu, testimonial slider, and animated number counters.
- **Scroll Reveal Animations:** Custom Intersection Observer implementation for performance.
- **SEO Optimized:** Meta tags, Open Graph tags, and LocalBusiness JSON-LD schema included.
- **PWA Ready:** Includes `manifest.json` and a scalable SVG favicon.

## Deployment to GitHub Pages

Since this project uses no build tools, deploying it to GitHub Pages is extremely simple:

1. Create a new repository on your GitHub account.
2. Upload all the files in this directory directly to the root of the repository.
3. Go to the repository **Settings** > **Pages**.
4. Under "Build and deployment", set the **Source** to "Deploy from a branch".
5. Select your `main` (or `master`) branch, keep the folder as `/ (root)`, and click **Save**.
6. Your site will be published at `https://<your-username>.github.io/<repository-name>/`.

## Customization

- **Colors & Typography:** All styling variables are located at the top of `style.css` in the `:root` block.
- **Images:** The project currently uses high-quality Unsplash placeholders. You can replace the image URLs in `index.html` with your own local assets (e.g., `images/hero.jpg`).
- **Form:** The contact form is currently set up to use Formspree. Replace the `action` attribute in the `<form>` tag with your own endpoint URL.

## File Structure

```text
/
├── index.html       # Main HTML entry point
├── style.css        # All custom styles
├── script.js        # Vanilla JS logic
├── favicon.svg      # Scalable vector logo/icon
├── manifest.json    # PWA manifest
├── robots.txt       # Search engine directives
├── sitemap.xml      # XML sitemap for SEO
├── .nojekyll        # Bypasses GitHub Pages Jekyll processing
└── README.md        # This file
```
