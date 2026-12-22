# lovday.se

Landningssida för **Lovday** – appen som lägger semester och föräldradagar runt helger, röda dagar och barnens lov. (Repot heter fortfarande helgoapp.se efter appens tidigare namn.)

Statisk sida utan byggsteg. `index.html` innehåller all HTML, CSS och den enda raden
JavaScript (årtalet i sidfoten). Sidan fungerar utan JavaScript.

## Innehåll

```
index.html          hela sidan
integritet/         integritetspolicyn (krävs av App Store)
support/            supportsidan med vanliga frågor (krävs av App Store)
img/plan.*          planvyn (hero, framför kalendern)
img/kalender.*      kalendern, januari 2027 (hero, bakom planen)
img/strategi.*      arket Hur vill du vara ledig?
img/period.*        två ledighetsperioder, januari och sportlov
img/markera.*       markera flera dagar, föräldraledig halvtid
img/lon.*           lönen en månad med föräldradagar
                    Alla skärmbilder är 780 × 1688, tagna från appens webbversion
                    med en exempelfamilj i Helsingborg, december 2026.
img/appicon-1024.png, apple-touch-icon.png, icon-512.png, favicon.svg, favicon-64.png
img/og.jpg          delningsbild 1200 × 630
CNAME               lovday.se (läggs till när domänen är köpt och DNS pekar hit)
robots.txt, sitemap.xml
.nojekyll           hindrar Jekyll från att processa filerna
```

## Integritet och support

App Store kräver att `https://lovday.se/integritet/` och `https://lovday.se/support/`
går att nå när appen skickas in. Länkarna mellan sidorna är relativa, så de fungerar både
på `almirbabovic-bit.github.io/lovday.se/` och på domänen.

Fyll i `[org.nr]` och `[postadress]` i integritetspolicyn när Ilma Group AB är registrerat.
Ändras det som skickas från appen, uppdatera policyn och datumet högst upp. Svaren till
Apples integritetsformulär finns i `docs/app-store.md` i appens repo.

## Designkälla

Färgerna är appens egna, från `src/theme/tokens.ts` och `src/theme/brand.json` i repot
`almirbabovic-bit/helggo`: petrol och aprikos för varumärket och kalenderns egna färger
(semester blå, föräldradagar honung, röda dagar karmin). Ändras de i appen ska `:root` i
alla tre sidorna uppdateras med. Loggan är appikonen `assets/lovday/lovday-appicon-ios-1024.svg`,
återgiven som inline-SVG (`#lovday-mark`) med samma gradienter och skugga. Favicon är den
platta varianten `lovday-favicon.svg`, eftersom effekterna inte syns i 16–32 px.

## Skärmbilderna

Tagna ur appen via webbexporten, i telefonformat 390 × 844 @3x:

```sh
cd <helggo-repot>
npm install
npx expo export --platform web --output-dir dist-web
npx serve dist-web        # eller: python3 -m http.server
```

Fotografera sedan vyerna i 390 px bredd och beskär bort flikraden längst ned.
Byt ut filerna i `img/` och behåll filnamnen.

## Publicera

GitHub Pages, publicering från gren:

1. Pusha innehållet till `main`.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.
3. Settings → Pages → Custom domain: `lovday.se` → Save.
4. Kryssa i **Enforce HTTPS** när certifikatet är utfärdat.

## DNS hos domänleverantören

Apex-domänen `lovday.se`:

| Typ | Namn | Värde |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | almirbabovic-bit.github.io |

Kontroll: `dig lovday.se +noall +answer` och `dig www.lovday.se +noall +answer`.

## När appen släpps

I `index.html`, byt ut `<li class="store">` mot `<a class="store" href="...">` på båda
ställena (hjältesektionen och avslutet), ändra `Inte släppt än` till `Ladda ner på` och
ta bort stycket `Appen är under utveckling…`.
