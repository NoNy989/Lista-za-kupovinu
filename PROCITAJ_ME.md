# Lista za kupovinu — od web-aplikacije do Android aplikacije

U ovom folderu su svi fajlovi potrebni da vaša aplikacija postane instalabilna
Android (.apk) aplikacija. Fajlovi:

- `index.html` — sama aplikacija (radi samostalno, čuva podatke lokalno na uređaju)
- `manifest.json` — opis aplikacije za Android (ime, ikonica, boje)
- `service-worker.js` — omogućava rad aplikacije bez interneta
- `icons/` — ikonice aplikacije

## Korak 1 — Postavite fajlove online (besplatno)

Android/PWABuilder alatu je potreban pravi URL, ne fajl sa računara. Najlakše
je preko **GitHub Pages**:

1. Napravite besplatan nalog na [github.com](https://github.com) (ako ga nemate).
2. Napravite novi repozitorijum (New repository), npr. `lista-za-kupovinu`.
3. Otpremite (upload) sva 4 stavke iz ovog foldera (`index.html`, `manifest.json`,
   `service-worker.js`, folder `icons`) — dugme "Add file → Upload files".
4. Idite u **Settings → Pages**, pod "Branch" izaberite `main` i sačuvajte.
5. Za par minuta dobićete link tipa:
   `https://vaseime.github.io/lista-za-kupovinu/`

*Alternativa:* [Netlify Drop](https://app.netlify.com/drop) — samo prevučete
ceo folder u browser i odmah dobijete link, bez naloga na GitHub-u.

## Korak 2 — Proverite da radi

Otvorite dobijeni link na telefonu u Chrome-u. Aplikacija treba da radi
identično kao ovde, i Chrome će posle par sekundi ponuditi
**"Dodaj na početni ekran" / "Instaliraj aplikaciju"** — to je već instalabilna
web-aplikacija (PWA).

## Korak 3 — Napravite pravi .apk fajl

1. Idite na [www.pwabuilder.com](https://www.pwabuilder.com)
2. Unesite vaš link iz Koraka 1 i kliknite "Start"
3. PWABuilder će pročitati `manifest.json` i prepoznati aplikaciju
4. Izaberite **Android** paket → "Generate Package"
5. Preuzećete gotov `.apk` (ili `.aab` za Google Play) fajl

Taj `.apk` možete direktno instalirati na telefon (uz uključeno
"Instaliraj iz nepoznatih izvora" u podešavanjima), ili ga okačiti na
Google Play Console ako želite da bude javno dostupna aplikacija.

## Napomena o podacima

Aplikacija čuva listu i namirnice lokalno na telefonu (u memoriji browser-a/
aplikacije). To znači da su podaci vezani za taj uređaj i taj browser — ne
sinhronizuju se automatski na drugi telefon.
