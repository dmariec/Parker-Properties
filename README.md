# Parker Properties

Single-page website. No database, no plugins, nothing to update.

## Files
- `index.html` - the entire site (all text lives here)
- `style.css` - all colors, fonts, and layout
- `images/` - photos, logo, badges
- `.nojekyll` - empty file; leave it in place

## Deploying to GitHub Pages
1. Create a new repository.
2. Upload everything in this folder. Keep `images` as a folder - do not flatten it.
3. Settings > Pages > Source: Deploy from a branch, `main`, `/ (root)`.
4. Wait about a minute, then open the `username.github.io/reponame` URL.
5. Check every section and every photo.
6. Only then point the domain: Settings > Pages > Custom domain.
7. Cancel SiteGround last, after the domain is confirmed working.

## Editing later
Open `index.html` in any text editor, find the words you want to change, type
over them, save, and re-upload the file. Nothing else needed.

## Notes
- The 7-day Murrells Inlet forecast pulls from Open-Meteo (free, no account,
  no API key). If it ever stops, the section shows a link instead of breaking.
- Email links open a small menu offering Mail app, Gmail, Outlook, or copy,
  so they work for visitors who have no mail app configured.
- There is no contact form. A static page has no server to process one.
  Every call to action goes to the phone number and Susan's email.
