# listify.com.sg — one-page site

Static page for GitHub Pages. The form posts to a Google Apps Script web app that writes rows into the
"Listify business sign-ups" Google Sheet.

## Files
- index.html — the whole page (styles and script inline). Set FORM_ENDPOINT near the bottom.
- favicon.svg — pixel checkmark logo
- apps-script/Code.gs — paste into the sheet's Apps Script editor (not served by the site)
- .nojekyll — tells GitHub Pages to serve files as-is

## Connect the form to the sheet
1. Open the "Listify business sign-ups" sheet > Extensions > Apps Script.
2. Replace the editor contents with apps-script/Code.gs and save.
3. Deploy > New deployment > type Web app. Execute as: Me. Who has access: Anyone. Deploy and allow access.
4. Copy the Web app URL (ends in /exec) and paste it into FORM_ENDPOINT in index.html.

## Put it on GitHub Pages
1. Create a public repo (e.g. listify-site) and upload these files to the main branch.
2. Settings > Pages > Source: Deploy from a branch > main / (root). Save.
3. The site appears at https://<username>.github.io/listify-site/ in a minute or two.

## Point listify.com.sg at it (at your domain registrar's DNS)
- A records for listify.com.sg: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- AAAA (optional): 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- CNAME for www: <username>.github.io
- Then in GitHub Settings > Pages > Custom domain, enter listify.com.sg, save, and tick Enforce HTTPS once offered.
