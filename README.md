# lovday.se

Webbplatsen för **Lovday**, appen som lägger semestern där den ger mest ledighet. Repot heter fortfarande helgoapp.se efter appens tidigare namn.

Statiska sidor utan byggsteg. Inga kakor, ingen statistik och inget som hämtas från andra.

```
index.html          startsidan
integritet/         integritetspolicyn (krävs av App Store)
support/            hjälp och kontakt (krävs av App Store)
css/lovday.css      all formgivning, för alla tre sidor. Höj ?v= i sidorna när den ändras
fonts/              Familjen Grotesk 600, samma som i appen (licens: OFL.txt)
img/app-*.webp      skärmbilder ur appen
film/               filmen (720 × 1280) och dess förstabild
img/og.jpg          bild när länken delas, 1200 × 630
```

## Innan sidan publiceras på lovday.se

- [ ] Fyll i `[org.nr]` och `[postadress]` i `integritet/index.html`.
- [ ] `support@lovday.se` finns och läses.
- [ ] Mejl raderas inom tolv månader, som policyn lovar. Ändra annars texten.
- [ ] I Sentry: *Prevent Storing of IP Addresses* och *Data Scrubber* är på.
- [ ] Personuppgiftsbiträdesavtal med Expo och Sentry är godkända.
- [ ] `CNAME` med `lovday.se` är tillagd och DNS pekar hit. Till dess fungerar inte bilden när länken delas.

## När appen finns i App Store

Filmen slutar med *Kommer till iPhone 2027*, så den behöver ett nytt slut. Byt raden *Kommer till iPhone 2027.* på startsidan mot Apples egen knapp *Hämta i App Store* med länk. Rita inte en egen knapp. Uppdatera också svaret om Android om det ändras.

## Integritetspolicyn ska följa appen

Ändras något av det här i appen måste policyn ändras samtidigt:

| I appens repo | I policyn |
|---|---|
| `updates` i `app.config.ts` (Expo) | När appen letar efter rättelser |
| `src/utils/crashReporting.ts`, `crashScrub.ts` (Sentry) | Om appen kraschar |
| `src/services/purchases.ts` (Apple) | När du köper Pro |
| `src/utils/planFile.ts` | Exporterad plan |

## Siffrorna i exemplet

Planerna för 25, 28, 30 och 32 dagar ligger i `#planer` i `index.html`. De är uträknade av appens motor (`strategyPreviews` och `utils/yearArc.ts`) för 2027 med appens standardval: måndag till fredag, lediga aftnar och tre veckors sommar. Räkna om dem när sidan ska visa ett nytt år eller när motorn ändras. Skriv dem inte för hand.

## Skärmbilderna

Tagna ur appens webbversion i 390 punkters bredd, i dubbel upplösning, med en exempelfamilj i Helsingborg. Statusraden och den flytande flikraden är tillagda för att likna iPhone. Byt gärna till riktiga skärmdumpar från en iPhone innan lansering, i samma proportioner.
