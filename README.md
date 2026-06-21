# Reint

Skann strekkoden på en dagligvare og finn ut med en gang om den er ultraprosessert, basert på NOVA-klassifisering fra Open Food Facts.

## Installere på iPhone

1. Pakk ut zip-filen og last opp alle filene til en gratis statisk vert, f.eks. **GitHub Pages**:
   - Lag et nytt repo på github.com
   - Last opp `index.html`, `manifest.json`, `sw.js` og `icons`-mappen (behold mappestrukturen)
   - Gå til repoets **Settings → Pages**, velg branch `main` og mappe `/ (root)`
   - Vent ett minutt, så får du en lenke som `https://dittbrukernavn.github.io/reint/`
2. Åpne lenken i **Safari** på iPhone (må være Safari, ikke Chrome, for at "Legg til på Hjem-skjerm" skal fungere som app)
3. Trykk på Del-ikonet (kvadrat med pil opp) → **Legg til på Hjem-skjerm**
4. Reint dukker nå opp som en egen app-ikon, uten Safari-rammer rundt

## Kameratilgang

Strekkodeskanning krever HTTPS (GitHub Pages gir dette automatisk) og kameratilgang. Safari spør om tillatelse første gang du trykker "Skann strekkode" — godkjenn dette.

## Hvordan det virker

- **Skanning**: bruker `BarcodeDetector`-API (innebygd i nyere iOS Safari). På eldre enheter faller appen automatisk tilbake til et JS-bibliotek (ZXing) for samme jobb.
- **Oppslag**: henter produktdata fra [Open Food Facts](https://world.openfoodfacts.org), en åpen, dugnadsdrevet matvaredatabase. Dekningen av norske varer er god for store kjeder, men ikke komplett — nye eller nisjeprodukter kan mangle.
- **Vurdering**: bruker produktets NOVA-gruppe (1–4) der vurdert. Mangler Open Food Facts NOVA-data, gjør appen et begrenset anslag basert på antall tilsetningsstoffer og nøkkelord i ingredienslisten — markert tydelig som "usikker vurdering" i appen.
- **Historikk**: lagres kun lokalt på telefonen din (`localStorage`), ingenting sendes til noen server bortsett fra selve oppslagene mot Open Food Facts.

## Filer

```
index.html       App-skall, all logikk og styling (én fil)
manifest.json    PWA-manifest (navn, ikoner, farger)
sw.js            Service worker for offline app-shell-cache
icons/           App-ikoner i ulike størrelser
```

## Begrensninger å være klar over

- Et negativt resultat ("fant ikke varen") betyr som regel at varen ikke er registrert i databasen ennå — ikke at den nødvendigvis er trygg eller ultraprosessert.
- Vurderingen er veiledende og er ikke ernæringsfaglig rådgivning.
