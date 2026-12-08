# Mansarda – 3D skica prenove

Samostojen pregledovalnik (3D model, tloris, napeljave, strop, renderji), **zaklenjen z geslom** (StatiCrypt, AES-256).

- `index.html` – zaklenjena stran. Vsebina je šifrirana; geslo NI zapisano v datoteki. Ob vpisu z obkljukanim »Zapomni si me« brskalnik na tej napravi shrani izpeljan ključ (ne gesla) za 365 dni.
- Objava: GitHub Pages iz veje `main`, mapa `/` (root).
- `robots.txt` + `<meta name="robots" content="noindex">` – iskalniki naj strani ne prikazujejo.
- `.nojekyll` – GitHub Pages naj datotek ne obdeluje.
- `.staticrypt.json` – sol za šifriranje (ni skrivnost; ostane ista, da »Zapomni si me« velja tudi po osvežitvi).
- Osvežitev: poženi `osvezi.bat` (rabi Node.js; geslo vpišeš ob zagonu), nato `index.html` naloži na GitHub. `osvezi.bat` ne nalagaj na GitHub.
- Velikost: zaklenjen `index.html` ima ~23 MB; prek brskalnika GitHub sprejme do 25 MiB na datoteko. Če zraste čez, ga naloži z GitHub Desktop ali git (do 100 MiB).
