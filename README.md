# Osobní stránka (Roman Potocek)

Jednoduchá statická osobní stránka (`index.html`) s informacemi o mně, projektech, dovednostech a kontaktu. Styl je v `css/style.css`, přístupnost je dokumentována v `ACCESSIBILITY.md`.

## Nasazená verze

- GitHub Pages (projekt): https://kyblikplnejceleru.github.io/os/

> Pokud odkaz nefunguje hned po prvním nasazení, zkontrolujte v repozitáři **Settings → Pages**, že zdroj je nastavený na **GitHub Actions** a že workflow „Nasazení na GitHub Pages“ proběhl úspěšně.

## Media rules

| Pravidlo | Co se mění | Proč |
|---|---|---|
| `@media (min-width: 40em)` | Navigace se zarovná vodorovně a projekty se zobrazí ve dvou sloupcích. | Usnadňuje přehledný layout na středně velkých displejích. |
| `@media (min-width: 60em)` | Hlavička se rozdělí do dvou sloupců, zvětší se odsazení a projekty získají větší mezery. | Lépe využívá dostupný prostor větších obrazovek. |
| `@media (min-width: 80em)` | Maximální šířka stránky se zvýší a projekty se zobrazí ve třech sloupcích. | Zabraňuje přílišnému roztažení obsahu na širokých displejích. |
| `@media (prefers-color-scheme: dark)` | Přepne barvy textu, pozadí, odkazů a ohraničení na tmavé schéma. | Respektuje systémovou preferenci tmavého režimu a snižuje kontrast světla. |
| `@media (prefers-contrast: more)` | Nastaví černobílý nebo velmi výrazný kontrast a podtrhne odkazy. | Zlepšuje čitelnost pro uživatele, kteří potřebují vyšší kontrast. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje tmavé pozadí s bílým textem a zvýrazněnými světlejšími odkazy. | Zajišťuje maximálně výrazný kontrast při současném tmavém režimu a preferenci kontrastu. |
| `@media (prefers-reduced-motion: reduce)` | Vypne plynulé rolování a přechodové animace odkazů. | Snižuje pohyb pro uživatele citlivé na animace. |
| `@media (prefers-reduced-transparency: reduce)` | Nastaví kartám plné pozadí a vypne rozostření. | Odstraňuje průhlednost a rozostření, které mohou zhoršit čitelnost. |
| `@media (forced-colors: active)` | Použije systémové barvy pro okraje karet, odkazů a fokus. | Zachová viditelné rozhraní při vysokém kontrastu nebo vynucených barvách Windows.  |
