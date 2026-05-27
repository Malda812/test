# Project Template

Standardní šablona pro nové projekty vyvíjené s Claude Code.

Cílem je mít vždy stejný workflow, řídicí soubory a konvence — bez ohledu na to, jestli stavíme webovou aplikaci, CLI nástroj nebo cokoliv jiného.

## Jak začít nový projekt

1. Vytvoř nové repo z této šablony (GitHub → **Use this template**), nebo `git clone` + smazat `.git` + `git init`.
2. Otevři repo v Claude Code.
3. Pošli zprávu: **„Začínáme nový projekt. Přečti `START_HERE.md` a proveď bootstrap.“**
4. Claude tě provede vyplněním placeholderů a inicializací.

## Co šablona obsahuje

| Soubor | Účel | Kdo aktualizuje |
|---|---|---|
| `CLAUDE.md` | Instrukce pro Claude — workflow, standardy, pravidla | Claude (na začátku), uživatel průběžně |
| `START_HERE.md` | Krokový bootstrap nového projektu | Smaže se po dokončení bootstrapu |
| `docs/PLAN.md` | Cíl projektu, milníky, úkoly | Společně |
| `docs/STATUS.md` | Živý dashboard — hotovo/probíhá/dál, dev/prod | Claude na začátku/konci každého úkolu |
| `docs/TIMESHEET.md` | Log času a token spotřeby | Claude na konci úkolu (uživatel poskytne `/cost`) |
| `docs/NOTES.md` | Otevřené otázky, rozhodnutí, scratchpad | Oba podle potřeby |
| `docs/workflow.md` | Detailní pracovní postup per session | Reference |
| `docs/conventions.md` | Konvence (git, commits, code style) | Reference |

## Filozofie

- **Jeden úkol = jedna session.** Po dokončení `/clear`.
- **Plan → Implement → Test → Commit → Review.** Žádné přeskakování.
- **Status a timesheet drží projekt pod kontrolou.** Aktualizují se vždycky.
- **Uživatel řídí, Claude implementuje.** Uživatel ověřuje pomocí `git diff`, ne podle slov.
