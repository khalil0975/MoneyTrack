# MoneyTrack

Een Nederlandstalige persoonlijke geldplanner, klaar voor GitHub Pages en als installeerbare webapp (PWA).

## Bestanden
- `index.html` — de volledige app en openingsanimatie
- `manifest.webmanifest` — instellingen om de app te installeren
- `service-worker.js` — offline cache voor de app-shell
- `icon.svg` — MoneyTrack-appicoon
- `README.md` — deze handleiding

## Publiceren op GitHub Pages
1. Maak op GitHub een nieuwe repository, bijvoorbeeld `MoneyTrack`.
2. Upload **alle bestanden uit deze map** naar de hoofdmap van de repository. Niet alleen de ZIP uploaden: pak die eerst uit.
3. Open in GitHub **Settings → Pages**.
4. Bij **Build and deployment** kies je **Deploy from a branch**.
5. Selecteer branch `main` en map `/ (root)`, klik **Save**.
6. Wacht even en open de website-link die GitHub Pages toont.

## Installeren op je telefoon
- Open de GitHub Pages-link in je browser.
- Android/Chrome: open het browsermenu en kies **Install app** of **Add to Home screen**.
- iPhone/Safari: tik op **Deel** en kies **Zet op beginscherm**.

## Gegevens en privacy
- Je invoer wordt lokaal in de browser opgeslagen met LocalStorage.
- Er is geen bankkoppeling, account of cloud-synchronisatie.
- De gegevens worden niet automatisch overgezet naar een ander toestel of een andere browser.
- Gebruik in de app **Gegevens exporteren** om een reservekopie te bewaren.
- Wis browsergegevens niet voordat je een reservekopie hebt gemaakt.

## Aanpassen
Je kunt de startbedragen en standaard spaardoelen aanpassen in `index.html`, in de JavaScript-lijst `defaults`.
