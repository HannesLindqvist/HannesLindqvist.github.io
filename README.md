# HannesLindqvist.github.io
Simple website repo
# Your Company — GitHub Pages starter

This is a minimal static site intended for a business website (company info, services, contact). It works with GitHub Pages.

How to publish
1. Create a repository on GitHub.
   - For a user/organization site name the repository exactly: `HannesLindqvist.github.io`
   - For a project site you can use any name (the site will be at `https://<username>.github.io/<repo>/`).
2. Push these files to the `main` branch (or another branch you prefer).
3. In GitHub: Settings → Pages → Source, select the branch and folder (`/ (root)` if files are at repository root). Save.
4. After a minute the site will be available at the URL shown in that settings page.

Notes & optional setup
- Contact form: GitHub Pages hosts static sites only. To accept form submissions use a service like Formspree, Netlify Forms, or a serverless endpoint. Replace the `action` in `contact.html` with your provider's endpoint.
- Custom domain: Add a `CNAME` file with your domain or configure the custom domain area in Settings → Pages and follow DNS instructions. GitHub can provision HTTPS for many custom domains.
- Disable Jekyll: `.nojekyll` is included so files/folders starting with an underscore will be served as-is.
- Static site generators: If you prefer Jekyll, Hugo, Next.js (export), etc., you can keep the source in the repo and use GitHub Actions to build and publish the generated `public/` or `gh-pages` branch. I can provide a sample workflow if you want automated builds.

Need help?
If you want I can:
- Create the repository for you and push these files (tell me the repo name and whether you want a user site).
- Add a GitHub Actions workflow to build and deploy a static generator (Hugo/Next.js/etc.).
- Customize branding, copy, or visuals (colors, logo, additional pages).