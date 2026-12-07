# sast.sk

Statický web občianskeho združenia **Slovenská asociácia školských trénerov (SAŠT)**, IČO 57974195. Bez buildu, bez JavaScriptu, bez cookies – čisté HTML/CSS.

## Štruktúra
- `index.html` – O nás, Poslanie a ciele (podľa stanov), Čo robíme, Tréneri v škole, Kontakt (vrátane bankového spojenia – len EUR účet, bez údajov zo zmluvy o osobách), povinné identifikačné údaje
- `style.css` – vzhľad (systémové písma, neutrálne farby)
- `logo.png` (512 px), `favicon.png`, `apple-touch-icon.png` – logo schválené výborom (kruhové štvorfarebné logo Tréneri v škole); zdroj: trenerivskole.sk, vektor zatiaľ nemáme
- `CNAME` – vlastná doména pre GitHub Pages

## DNS (WEDOS)
- `A @` → 185.199.108.153 / .109.153 / .110.153 / .111.153
- `CNAME www` → janmachacek7.github.io.
- **MX, TXT/SPF/DKIM/DMARC nemeniť** – bežia na nich schránky @sast.sk.

## Zásady obsahu
- Program Tréneri v škole: SAŠT jeho metodiku **podporuje**, neprevádzkuje ho (prevádzkovateľ NIVAM).
- Žiadne fotky detí ani osôb, žiadne dátumy narodenia, súkromné adresy ani telefóny.
- Neoverené čísla (počty škôl, trénerov, detí) nepridávať.

## Správa
Zmeny sa robia v `main`; GitHub Pages web nasadí do ~1 minúty.
