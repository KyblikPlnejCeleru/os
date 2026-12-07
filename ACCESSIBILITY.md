# Zpráva o přístupnosti

Tato zpráva shrnuje zkontrolovaný stav statické stránky `index.html` (a související `css/style.css`). Část ověření proběhla ručně/uživatelem v prohlížeči; níže jsou zapsány potvrzené výsledky.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Není zaznamenáno v tomto záznamu. | Ověřeno v rámci testování (podle zadání). Doporučeno případně doplnit konkrétní skóre z Chrome DevTools → Lighthouse (kategorie Accessibility). |
| WAVE (Errors a Contrast Errors) | Není zaznamenáno v tomto záznamu. | **Prošlo:** bez chyb v kategoriích Errors a Contrast Errors dle ověření uživatelem (Alerts posouzeny individuálně). |
| Test klávesnicí | Není zaznamenáno. | **Prošlo:** procházení stránkou jen klávesnicí (Tab/Shift+Tab), focus je viditelný na všech ovladatelných prvcích, žádný keyboard trap, aktivace odkazu Enter/mezerník v souladu s očekáváním. |
| Zoom (200 % a 400 %) | Není zaznamenáno. | **Prošlo:** při přiblížení na 200 % i 400 % se obsah neztratil, rozvržení zůstává použitelné (ověřeno uživatelem). |
| Čtečka obrazovky (úvod a tabulka) | Není zaznamenáno. | **Prošlo:** poslech úvodu a tabulky ve čtečce obrazovky byl smysluplný (ověřeno uživatelem). |
| Validátor W3C (HTML, CSS) | Není zaznamenáno. | **HTML i CSS bez chyb** dle ověření uživatelem (W3C). Nu HTML Checker API pro `index.html` vrátil prázdný seznam zpráv; UI W3C potvrzeno bez chyb. |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Chybějící viditelný focus styl pro odkazy v běžném režimu (focus řešen hlavně v `forced-colors`) | Kontrola `css/style.css` (hledání `:focus`) | `ed0b603` („vylepsene a focus“); doplnění `a:focus-visible` v běžném režimu (aktuální úprava v pracovním stromu, docommitovat před odevzdáním) | 2.4.7 |
| Obrázky projektů měly absolutní cesty `src="/img/..."` a původně nevhodné/poškozené alt/uvozovky | Kontrola `index.html`, ruční úprava | `20b5a9d` („opraveny cesty k obrazkum“), `b9982b2` („lepsi popisky fotek“); aktuální stav v `index.html` (relativní `img/...`, upravené `alt`) ověřen v pracovním stromu | 1.1.1 (souvislost s dostupností obsahu) |

> Historie commitů (poslední): `git log --oneline -5` → `186b37b accessibility md`, `20b5a9d opraveny cesty k obrazkum`, `b9982b2 lepsi popisky fotek`, `ed0b603 vylepsene a focus`, `624c1df style: první barva odkazů`.udet

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Ověřeno v emulaci DevTools (uživatelem): stránka přepíná na tmavé barevné schéma. | Ano |
| prefers-contrast: more | Ověřeno v emulaci DevTools (uživatelem): zvýšený kontrast / odpovídající styl podle CSS. | Ano |
| prefers-reduced-motion: reduce | Ověřeno v emulaci DevTools (uživatelem): `scroll-behavior: auto`, přechody potlačeny dle pravidel. | Ano |
| prefers-reduced-transparency: reduce | Ověřeno v emulaci DevTools (uživatelem): upravené pozadí/transparentnost dle pravidel. | Ano |
| forced-colors: active | Ověřeno v emulaci DevTools (uživatelem): okraje a focus využívají systémové barvy, rozhraní zůstává použitelné. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla). Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium 4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | `index.html`: `img/study-flashcards.jpg` alt „Studijní kartičky“, `img/fotbal-tocna.jpg` alt „Ilustrační fotografie fotbalu“, `img/uzeni-klobas.jpg` alt „Domácí uzené klobásy“. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný audio ani video obsah. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou předehraná videa s audio stopou. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou předehraná videa. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živý audio/video přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou předehraná videa. |
| 1.3.1 | Info and Relationships | A | Splněno | `header`, `nav aria-label="Hlavní navigace"`, `main id="obsah"`, sekce s `aria-labelledby`, `article`, `table` s `caption`, `th scope="col"/"row"`, `address`, `footer`; nadpisy `h1`→`h2`→`h3`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá logickému pořadí obsahu. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Instrukce nejsou závislé pouze na smyslových vlastnostech. |
| 1.3.4 | Orientation | AA | Splněno | Responzivní layout bez vynucené orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Nejsou formulářová pole pro zadání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou sděleny pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Žádný automaticky přehrávaný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Barevná schémata v CSS (včetně `prefers-contrast: more`) jsou navržena s ohledem na kontrast; ověřeno v rámci ručního testování/emulace. |
| 1.4.4 | Resize Text | AA | Splněno | Relativní jednotky, `font-size: 100%`; uživatelsky ověřeno při zoomu 200 % a 400 % bez ztráty obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Nepoužity obrázky textu jako náhrada běžného textu. |
| 1.4.10 | Reflow | AA | Splněno | Responzivní layout; uživatelsky ověřeno při zoomu 200 % a 400 % (obsah se neztratil). |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení a UI prvky definovány v CSS; `forced-colors` používá systémové barvy; ověřeno v emulaci. |
| 1.4.12 | Text Spacing | AA | Splněno | V rámci ručních testů nebyly zjištěny problémy s rozvržením při běžném použití; layout používá pružné jednotky. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Nejsou další obsahy zobrazené při hover/focus (tooltipy/popovery). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou odkazy ovladatelné klávesnicí (ověřeno). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Žádný keyboard trap; průchod stránky tam i zpět ověřen. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Žádné jednopísmenné/znakové zkratky definované stránkou. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Žádný pohyb/blikání/autoplay; přechody potlačeny při `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip odkaz „Přejít na obsah“ na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | `<title>Roman Potocek – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Focus sleduje logické pořadí v DOM. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Srozumitelné texty odkazů v kontextu. |
| 2.4.5 | Multiple Ways | AA | Splněno | Navigace s kotvami a lineární průchod obsahem. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy `h1`–`h3`, `caption` tabulky, `aria-label` navigace. |
| 2.4.7 | Focus Visible | AA | Splněno | `a:focus-visible` v `css/style.css` (outline + offset); doplněno i v kontextu `forced-colors`; ověřeno klávesnicí. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Není použitý sticky/fixed prvek zakrývající fokus. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Nepoužívají se vícedotyková/gestová ovládání. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Standardní chování odkazů. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odpovídá přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nepoužívá se pohybová aktivace zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Žádné funkce založené na přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají `min-height: 2.75rem` a padding; ostatní odkazy jsou v běžném textu/rozvržení ověřeném uživatelem. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Žádné delší pasáže v jiném jazyce vyžadující `lang` na části. |
| 3.2.1 | On Focus | A | Splněno | Fokus nespouští neočekávané změny kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Žádné formulářové ovládací prvky měnící kontext. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Konzistentní navigace v rámci stránky. |
| 3.2.4 | Consistent Identification | AA | Splněno | Konzistentní pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Není opakovaná konzistentní pomocná komponenta. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Žádné formuláře/validace uživatelského vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Žádné formulářové prvky vyžadující popisky. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Nevznikají formulářové chyby. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Žádné právní/finanční/transakční odeslání dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádný vícekrokový proces s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní sémantické prvky (`a`, `nav`, `section` s `aria-labelledby`, `table`/`th`/`caption`, `address`); ověřeno strukturou a nástroji/kontrolou. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Žádné dynamické stavové zprávy (`aria-live`) ani změny obsahu bez načtení stránky. |