# T-bana Stockholm

Interaktiv prototyp för en SL-app med fokus på Stockholms tunnelbana.

## Funktioner

- Fyrkantig (rätvinklig) schematisk karta över tunnelbanenätet med zoom (scroll/nyp) och pan (dra).
- Bläddra genom stationer per linje och se ungefärlig tid kvar till varje station.
- Timer med vibration när det är dags att gå av.
- Resplanering: tryck på två stationer, få rutt med kompassriktning, giltiga tågskyltar och restid.
- Helt offline: inga API-anrop, ungefärliga restider (2 min/station, 4 min per byte).

## Köra

Öppna `index.html` direkt, eller via GitHub Pages: https://vonbahr.github.io/tbana-stockholm/

## Teknik

React 18 (UMD) + Tailwind CSS via CDN, kompilerad i webbläsaren med Babel standalone. Inget build-steg krävs.
