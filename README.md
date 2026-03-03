# NS Card – végleges, Git-re kész flat webshop

Ez a csomag teljesen lapos szerkezetű: minden fájl a gyökérben van, nincs benne mappa.

## Mi működik benne
- publikus webshop (kezdőlap / termékek / pénztár)
- külön admin felület az `admin.html` oldalon
- admin belépés:
  - felhasználónév: `NSadmin`
  - jelszó: `123321rewREW!`
- több képes termékfeltöltés (max. 5 kép)
- fő kép kiválasztása feltöltés előtt
- szerkesztés / duplikálás / törlés
- JSON export / import
- GitHub publikus katalógus alapból előre beállítva:
  - owner: `cyberdepokft-create`
  - repo: `nscardshoop`
  - branch: `main`
  - fájl: `catalog.json`
- a publikus oldal közvetlenül a GitHub-on lévő `catalog.json` fájlt is figyeli, ezért a frissítések gyorsabban megjelennek minden eszközön

## Fontos tudnivaló
A GitHub íráshoz hitelesítés kell, ezért az első publikus mentéskor az admin egyszer bekéri a GitHub tokenedet ebben a böngészőben.
Utána a `Termék mentése` gomb már háttérben automatikusan próbál publikálni.

Ajánlott jogosultság: fine-grained token, `Contents: write` a repóra.

## Netlify
- a `netlify.toml` a gyökérben van
- a publish gyökér (`.`)
- az `/admin` útvonal az `admin.html` oldalra mutat


## Javított viselkedés
- az admin most alapból a publikus (szinkronizált) katalógust tölti be, ha elérhető
- a statikus admin config már képes tokent és build hookot is automatikusan betölteni
- a kezdőlapon a gördülő információs sáv közvetlenül a kiemelt termékek címe fölött jelenik meg

- az admin listában külön „Kezdőlapra” gombbal állítható, melyik legfeljebb 4 pakk jelenjen meg a főoldalon
- a külső gördülő szövegsáv külön blokkba került, így mobilon nem lóg rá a hero kártyás részére
