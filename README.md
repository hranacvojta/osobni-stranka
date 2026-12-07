# Osobní stránka – Vojtěch Hranáč

Jednostránkové osobní portfolio vytvořené v sémantickém HTML5 a responzivním CSS3 s důrazem na přístupnost podle standardu WCAG 2.2 na úrovni AA. Stránka představuje moje studium na SPŠE Ječná, vybrané softwarové a 3D projekty, přehled dovedností a kontaktní údaje.

**Živá verze stránky:** [https://hranacvojta.github.io/osobni-stranka/](https://hranacvojta.github.io/osobni-stranka/)

## Media rules

| Pravidlo (`@media`) | Co se mění a proč |
| --- | --- |
| `(min-width: 40em)` / `60em` / `80em` | Postupně rozšiřuje rozvržení z jednoho sloupce na vícesloupcovou mřížku a mění rozbalovací menu na vodorovnou lištu, aby se stránka přizpůsobila od mobilu po široký monitor bez vodorovného posuvníku. |
| `(prefers-color-scheme: dark)` | Přepisuje CSS proměnné v `:root` na tmavě zelenou paletu a nastavuje `color-scheme: dark`, aby stránka i posuvník prohlížeče šetřily zrak v tmavém prostředí při zachování vysokého kontrastu. |
| `(prefers-contrast: more)` | Nastavuje barevný kontrast textu na úroveň WCAG AAA, zesiluje okraje prvků na `2px`, ruší stíny a podtrhává všechny odkazy pro maximální čitelnost. |
| `(prefers-reduced-motion: reduce)` | Vypíná plynulé rolování stránky, vstupní animace karet i přechody při najetí myší, aby pohyb na stránce nezpůsoboval nevolnost citlivým uživatelům. |
| `(prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí hlavičky a efekt `backdrop-filter: blur()` plnou neprůhlednou barvou, aby pod textem neprosvítal okolní obsah. |
| `(forced-colors: active)` | Převádí barvy na systémová klíčová slova (`Canvas`, `CanvasText`, `ButtonFace`, `Highlight`) a vykresluje pevné okraje i obrys fokusu, protože režim vysokého kontrastu ve Windows potlačuje stíny. |