# BLOOMÉ – The Art of Plants

Site static (HTML, CSS, JavaScript), fără build și fără dependențe.

## Structură
- `index.html` – întreaga pagină (stiluri și script incluse)
- `images/` – fotografiile plantelor (`lavender.jpg`, `peony.jpg` etc.)
- `.nojekyll` – spune GitHub Pages să servească fișierele ca atare

## Publicare pe GitHub Pages
1. Creează un repository nou pe github.com (ex. `bloome`), public.
2. Încarcă **conținutul** arhivei (nu folderul din jurul lui): `index.html`, `images/`, `.nojekyll`, `README.md`.
   Prin interfață: *Add file → Upload files*, trage fișierele și folderul `images`, apoi *Commit changes*.
3. Mergi la *Settings → Pages*. La *Build and deployment* alege *Deploy from a branch*, branch `main`, folder `/ (root)`, apoi *Save*.
4. După 1–2 minute, pagina apare la `https://NUME-UTILIZATOR.github.io/bloome/`.

## Schimbare fotografii
Înlocuiește fișierul din `images/` cu același nume (ideal pătrat, ~800 px, sub 250 KB).

## Note
- Fonturile (Cormorant Garamond, Jost) se încarcă de la Google Fonts; fără internet se folosesc fonturi de rezervă.
- Plantele favorite sunt salvate în browserul vizitatorului (localStorage).
- Asigură-te că ai dreptul să folosești fotografiile pe un site public.
