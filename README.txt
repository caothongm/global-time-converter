LA INTERNATIONAL WORLD CLOCK — GITHUB PAGES

This is a static-hosting version of your Google Apps Script World Clock.
It keeps the 26 cities and uses the browser's built-in IANA time-zone database.
It does not need Code.gs, Google Apps Script, or google.script.run.

PUBLISH WITH GITHUB PAGES

1. Sign in to https://github.com
2. Create a new PUBLIC repository named:
   la-international-world-clock
3. Upload index.html and .nojekyll to the top level of the repository.
   (README.txt is optional.)
4. Open the repository's Settings tab.
5. Select Pages in the left menu.
6. Under Build and deployment, choose:
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
7. Click Save.
8. Wait for GitHub Pages to finish publishing. Then open the URL shown in
   Settings > Pages. It will normally look like:
   https://YOUR-GITHUB-USERNAME.github.io/la-international-world-clock/

TESTING

- Open the published link in Safari or Chrome.
- Change the Los Angeles date and time and confirm the 26 city rows update.
- Tap RESET TO CURRENT LA TIME.
- Test the link from a Facebook post and choose Open in external browser if needed.

NOTES

- Keep the existing Google Apps Script project as a backup; this package does
  not modify it.
- A GitHub Pages repository on GitHub Free must be public. Anything uploaded
  to a public repository can be viewed by others. Do not upload secrets or
  private information.
- GitHub Pages is static hosting. This clock is suitable because all conversion
  calculations happen in each visitor's browser. Review GitHub's Pages terms
  before using it for a site primarily intended to run a commercial business.
