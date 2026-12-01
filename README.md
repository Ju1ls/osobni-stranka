# Julie Šefl – osobní stránka

Moje osobní portfolio, kde představuji své projekty, dovednosti v programování a kontaktní údaje. Stránka je responzivní a splňuje požadavky na přístupnost podle standardu WCAG 2.2 (úroveň AA).

**Nasazená verze:** <https://ju1ls.github.io/osobni-stranka/>

## Media rules

| Pravidlo (`@media`) | Co se mění a proč |
| :--- | :--- |
| `(min-width: 40em)` | Navigace se přepne do řádku a sekce projektů do dvou sloupců, aby se lépe využil prostor na tabletech a menších monitorech. |
| `(min-width: 60em)` | Hlavička se zarovná do jednoho řádku a projekty se rozdělí do tří sloupců pro přehlednější zobrazení na širších obrazovkách. |
| `(min-width: 80em)` | Rozšíří se maximální šířka obsahu a sekce Dovednosti s Kontaktem se umístí vedle sebe, aby na velkých monitorech nevznikaly zbytečně dlouhé řádky. |
| `(prefers-color-scheme: dark)` | Přepnou se barevné proměnné na tmavé pozadí a světlý text, aby stránka v noci nebo při nastaveném tmavém režimu systému neoslňovala. |
| `(prefers-contrast: more)` | Zvýší se kontrast barev na úroveň WCAG AAA, přidají se výrazné okraje, podtrhnou se odkazy a odstraní obrázky na pozadí pro maximální čitelnost. |
| `(prefers-contrast: more) and (prefers-color-scheme: dark)` | Kombinuje černé pozadí s čistě bílým textem a světle fialovými odkazy, aby byl zachován nejvyšší kontrast i v tmavém režimu. |
| `(prefers-reduced-motion: reduce)` | Vypne se plynulé rolování i všechny animace a přechody, aby pohyb na stránce nezpůsoboval nevolnost citlivým uživatelům. |
| `(prefers-reduced-transparency: reduce)` | Poloprůhledné pozadí karet a rozostření (`backdrop-filter`) se nahradí plnou neprůhlednou barvou pro lepší čitelnost textu. |
| `(forced-colors: active)` | Nastaví se okraje karet, tabulky i fokusu pomocí systémových barev (`CanvasText`, `ButtonText`, `Highlight`), aby prvky nezmizely při zapnutém kontrastním motivu Windows. |