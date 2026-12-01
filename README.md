# Kantatiet 63 ja 86, liikennemääräkartta

Staattinen verkkosivu: `index.html`, `data.js` (Väyläviraston liikennemäärät), `leaflet.js` ja `leaflet.css`.

## Julkaisu GitHub Pagesissa

1. Luo GitHubiin uusi julkinen repo, esim. `kt63-86`.
2. Valitse *Add file → Upload files* ja vedä kaikki tämän kansion tiedostot (myös `.nojekyll`) repoon. Commit.
3. *Settings → Pages*: Source = *Deploy from a branch*, Branch = `main`, kansio `/ (root)`. Tallenna.
4. Sivu on noin minuutin päästä osoitteessa `https://<tili>.github.io/kt63-86/`.

## Datan päivitys

Lähde: avoinapi.vaylapilvi.fi, kokoelma `tiestotiedot:liikennemaarat`, suodatin `alkusijainti_tie=63` ja `=86`.
Kun Väylä julkaisee uudet luvut, `data.js` korvataan uudella haulla. Muuta sivua ei tarvitse muuttaa.
