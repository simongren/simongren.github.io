# Sundet – danska för svenskar

Statisk webbplats för GitHub Pages. Den behöver ingen server, databas eller byggsteg.

## Innehåll
- `index.html` – startsidan med länkar till alla övningar och val av vem som övar
- `ord/` – 200 ordkort
- `meningar/` – 200 meningar, nivå B1–C2, med ljud (`meningar/a/`)
- `diktat/` – diktat som använder ljudet i `meningar/a/`
- `siffror/` – talen 0–100 med ljud (`siffror/a/`)
- `vardag/` – siffror i vardagen: priser, klockslag, telefonnummer, datum (`vardag/a/`)
- `manifest.webmanifest` och `icon-*.png` – gör att sidan kan läggas på hemskärmen som en app
- `.nojekyll` – gör att GitHub Pages publicerar filerna precis som de är

## Bra att veta
- Alla länkar är relativa, så mappen fungerar var den än ligger i repot.
- Framstegen sparas i webbläsarens localStorage, per enhet och per namn under "Vem övar?".
- `noindex` är satt så att sökmotorer inte listar sidan. Sidan är ändå öppen för alla som har adressen.
- Ljudet är syntetiskt (neural dansk röst, Piper/NST) och ligger som MP3, cirka 9 MB totalt.
