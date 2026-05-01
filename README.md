# NIMS – statisk webbplats

Det här är en enkel statisk sajt för nims.se, redo att publiceras på Cloudflare Pages.

## Filer

- `index.html` – startsidan
- `styles.css` – all styling
- `assets/nims-logo.png` – logotyp

## Publicera på Cloudflare Pages

1. Packa upp zip-filen.
2. Lägg filerna i ett GitHub-repo, till exempel `nims-site`.
3. Gå till Cloudflare Dashboard → Workers & Pages → Create application → Pages.
4. Koppla GitHub-repot.
5. Använd dessa inställningar:
   - Framework preset: None
   - Build command: lämna tomt
   - Build output directory: `/`
6. Publicera.

Om du hellre laddar upp direkt kan du dra in den uppackade mappen i Cloudflare Pages via Direct Upload.
