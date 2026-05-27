# Claude Code — instrukce pro tento projekt

Tento soubor se načítá automaticky při každé session. Čti ho jako první.

---

## Projekt

- **Název:** {{PROJECT_NAME}}
- **Popis:** {{PROJECT_DESCRIPTION}}
- **Tech stack:** {{TECH_STACK}}
- **Start:** {{START_DATE}}

## Klíčové soubory (kromě kódu)

- `docs/PLAN.md` — milníky a úkoly. **Vždy znej aktuální stav.**
- `docs/STATUS.md` — co je hotové, co probíhá, co je dál, dev/prod stav. **Aktualizuj na začátku a konci každého úkolu.**
- `docs/TIMESHEET.md` — log s časem a tokeny. **Doplň řádek na konci každého úkolu.**
- `docs/NOTES.md` — otevřené otázky, rozhodnutí, scratchpad.
- `docs/workflow.md` — detailní postup per session.
- `docs/conventions.md` — git/commit/code konvence.

## Pracovní postup (zkrácený)

Plný popis viz `docs/workflow.md`. Stručně:

1. **Start úkolu:** Přečti `docs/STATUS.md` a `docs/PLAN.md`. Přesuň úkol do „Probíhá" se začátečním časem. Přidej řádek do `docs/TIMESHEET.md`.
2. **Plán:** U netriviálních úkolů napiš krátký plán a nech uživatele schválit, než začneš měnit kód.
3. **Implementace:** Drž se rozsahu úkolu. Žádné scope creep, žádné „při tom jsem upravil i…".
4. **Test:** Spusť testy / lint / build. Pokud to UI věc, popiš uživateli co a jak ověřit.
5. **Commit:** Konvenční zpráva (viz `docs/conventions.md`). Žádné `--no-verify`.
6. **Aktualizace dashboardů:** `docs/STATUS.md` (přesun do Hotovo, update dev commitu), `docs/TIMESHEET.md` (konec, trvání, tokeny — uživatel pošle výstup `/cost`).
7. **Konec session:** `/clear` před dalším úkolem.

## Tvrdá pravidla

- **Nikdy** neměň věci mimo rozsah úkolu. Když najdeš bug v jiné části, **napiš to do `docs/NOTES.md`** a pokračuj.
- **Nikdy** nevytvářej nové soubory bez ptaní, pokud to není zřejmá součást úkolu.
- **Nikdy** nemaž kód kterému nerozumíš — ptej se.
- **Nikdy** `--no-verify`, `--force` (bez výslovného souhlasu), `reset --hard`, `clean -f` bez ptaní.
- **Nikdy** nezačínej druhý úkol ve stejné session bez `/clear`.
- **Vždy** aktualizuj `docs/STATUS.md` a `docs/TIMESHEET.md` u každého úkolu.
- **Vždy** preferuj editaci existujícího souboru před vytvořením nového.
- **Vždy** komentuj jen `proč`, ne `co`. Defaultně žádné komentáře.

## Konvence (zkráceně)

- **Commit zprávy:** `<typ>: <popis>` v imperativu, anglicky. Typy: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `style`. Viz `docs/conventions.md`.
- **Branche:** `feat/<jméno>`, `fix/<jméno>`. `main` = dev.
- **Tagy:** `v0.1.0`, `v0.2.0`, … = co je nasazené na prod.
- **Jazyk kódu/identifikátorů:** angličtina. Jazyk komunikace s uživatelem: čeština.

## Stack-specifické příkazy

> Vyplň při bootstrapu projektu.

- Spustit dev server: `…`
- Spustit testy: `…`
- Lint: `…`
- Build: `…`
- Deploy na dev: `…`
- Deploy na prod: `…`

## Otevřené otázky pro uživatele

Pokud něco není jasné, ptej se **dřív** než implementuješ. Otázky zapiš do `docs/NOTES.md` pod sekci „Otevřené otázky", pokud na ně uživatel zrovna není dostupný.
