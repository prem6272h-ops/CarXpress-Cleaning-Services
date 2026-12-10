CARXPRESS - VERCEL STATIC DEPLOY FIX

This package is a static HTML deployment. The original export included preview-only
hydration scripts and modulepreload references to missing /assets chunks. Those
scripts could start and then fail during hydration, resulting in a blank page.

Deploy instructions:
1. Extract this ZIP.
2. In Vercel, import the project or upload/deploy the extracted folder.
3. Set Framework Preset to Other.
4. Set Build Command to blank / None.
5. Set Output Directory to . (root).
6. Make sure index.html is at the project root (not inside another nested folder).
7. Redeploy.

All pages, images, CSS and font files are included. The site uses static HTML so it
does not depend on the missing preview React chunks at runtime.
