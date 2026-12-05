# Marine and Fisheries Consultancy – Website

A static, one-page website for Marine and Fisheries Consultancy (Somaliland), ready for GitHub Pages.

## Files
- `index.html` – the full site (styles and script included)
- `logo.png` – company logo (cropped from the LinkedIn profile; swap in the original high-resolution file if you have it)

## Publish on GitHub Pages
1. Create a new repository on GitHub, e.g. `mfc-somaliland` (or `<your-username>.github.io` for a root URL).
2. Upload `index.html`, `logo.png` and this README (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Before going live: replace these placeholders
In `index.html`, search for `TODO` and `example.com`:
- Email address (appears in the contact list and the form `action`)
- Phone number
- Office location (currently "Hargeisa, Somaliland")

## Optional
- **Working contact form:** create a free form at formspree.io and change the form to
  `<form action="https://formspree.io/f/YOUR_ID" method="POST">` (remove `enctype="text/plain"`).
- **Custom domain:** add a `CNAME` file containing your domain (e.g. `mfconsultancy.com`) and set the domain in Settings → Pages.
