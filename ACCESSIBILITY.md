# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors (0 Alerts) | 0 Errors, 0 Contrast Errors (0 Alerts) |
| Test klávesnicí | Fokus viditelný u všech prvků, skip-link funguje, bez klávesnicových pastí | Fokus viditelný u všech prvků, skip-link funguje, bez klávesnicových pastí |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Tři odkazy u projektů mají stejný text „Projekt lze najít na GitHubu.“ | WAVE (záložka Order) | `15d840e` | 2.4.4 |
| Odkazy v textu mají výšku menší než 24 px | DevTools (inspekce prvků) | `cb48761` | 2.5.8 |
| Po kliknutí na odkaz v navigaci je nadpis sekce nalepený na horní okraj okna | Test klávesnicí | `836c900` | 2.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavě fialové pozadí, tmavé karty, světlý text a tmavá varianta banneru. | Ano |
| prefers-contrast: more | Čistě bílé/černé pozadí, výrazné rámečky karet i tabulky, podtržené odkazy. | Ano |
| prefers-reduced-motion: reduce | Vypnuté plynulé rolování i animace karet, vše probíhá bez pohybu. | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné karty i rozostření se změnily na plnou neprůhlednou barvu. | Ano |
| forced-colors: active | Systémové ohraničení karet, tabulky i skip-linku a zvýrazněný fokus. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky projektů mají popisný alt, dekorativní banner (alt="") čtečka Narrator přeskočila. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvukový ani video záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Sémantické HTML a tabulka s `caption` a `scope`; čtečka Narrator přečetla úvod i hlavičky správně. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků 1–10 v záložce Order (WAVE) odpovídá čtení shora dolů. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn nespoléhá pouze na tvar, barvu, velikost nebo umístění. |
| 1.3.4 | Orientation | AA | Splněno | Stránka se plynule přizpůsobí zobrazení na výšku i na šířku bez omezení. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy pro osobní údaje. |
| 1.4.1 | Use of Color | A | Odkazy jsou odlišeny i podtržením a strukturou navigace, nejen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu vůči pozadí splňuje minimum 4.5:1 (WAVE hlásí 0 Contrast Errors). |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení na 200 % zůstává veškerý obsah čitelný a funkční bez ztráty textu. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsán jako skutečný HTML text, nikoli v obrázcích. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % (šířka 320 px) se layout plynule přeskládá do jednoho sloupce bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokusní obrysy i rámečky karet a tabulky mají dostatečný kontrast vůči okolí. |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě rozestupů textu (`line-height`, `letter-spacing`, `word-spacing`) se žádný text neořízne ani nepřekryje. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou žádné vyskakovací prvky při najetí myší nebo zaměření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jsou plně ovladatelné klávesnicí |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus lze klávesnicí plynule přesouvat vpřed i vzad po celé stránce bez zaseknutí. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednopísmenné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící nebo blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz „Přejít na obsah“ (`.skip-link`) vedoucí na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Element `<title>` obsahuje výstižný název stránky. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí zaměření 1–10 v záložce Order (WAVE) postupuje logicky od hlavičky po kontakt. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají jasný a jednoznačný popis cíle (včetně opravených odkazů na GitHub u jednotlivých projektů). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci (single-page), nikoli sadu více propojených stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy (`h1`–`h3`) výstižně popisují obsah jednotlivých sekcí a projektů. |
| 2.4.7 | Focus Visible | AA | Splněno | Každý zaměřený prvek má výrazný fialový rámeček. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Zaměřený prvek není zakrytý žádnou fixní lištou a sekce mají nastavený `scroll-margin-top`. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje žádná vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka myši/dotyku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu pro čtečky. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá žádné funkce ovládané pohybem nebo nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky vyžadující tažení myší (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy mají dostatečnou klikací plochu splňující minimum 24 × 24 px. |
### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | V elementu `<html>` je nastaven atribut `lang="cs"` (ověřeno přes WAVE). |
| 3.1.2 | Language of Parts | AA | Splněno | Cizojazyčné názvy projektů a technologií jsou běžně užívané v češtině, delší cizojazyčné pasáže na stránce nejsou. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku klávesnicí nevyvolá žádnou neočekávanou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy ani ovládací prvky měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jednostránkovou prezentaci (single-page), navigace se neopakuje napříč více stránkami. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné typy prvků (navigační odkazy, karty projektů, externí odkazy) mají jednotný styl i označení. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaje jsou umístěny na stálém místě v sekci Kontakt na konci stránky. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář, který by vyhodnocoval chyby vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky vyžadující popisky. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář s automatickou kontrolou chyb. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává žádné právní, finanční ani uživatelské transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový proces se zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Validní sémantické HTML5 ověřené validátorem W3C (0 chyb, 0 varování). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka negeneruje žádná dynamická stavová hlášení. |
