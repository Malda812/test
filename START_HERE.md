# START HERE — Bootstrap nového projektu

> Tento soubor se používá **jen jednou**, při inicializaci nového projektu z šablony.
> Po dokončení všech kroků smaž tento soubor.

## Krok 1 — Základní informace o projektu

Claude se zeptá uživatele na:

1. **Název projektu** (kebab-case, např. `klient-portal`)
2. **Krátký popis** (1–2 věty co projekt dělá)
3. **Cíl projektu** (jaký problém řeší, kdo je uživatel)
4. **Tech stack** (jazyk, framework, databáze, frontend)
5. **Cílová platforma** (web/desktop/mobile/CLI/server)
6. **Prostředí** (jen lokál / dev+prod / dev+staging+prod)
7. **Časový horizont** (deadline, milníky)
8. **Omezení** (rozpočet tokenů, hosting, integrace, jazyk UI)

## Krok 2 — Vyplnit placeholdery

Najít a nahradit ve všech souborech:

- `{{PROJECT_NAME}}` → název projektu
- `{{PROJECT_DESCRIPTION}}` → popis
- `{{TECH_STACK}}` → tech stack
- `{{START_DATE}}` → dnešní datum (YYYY-MM-DD)

Soubory k aktualizaci:
- `README.md` — přepsat na popis konkrétního projektu (ne šablony)
- `CLAUDE.md` — doplnit sekce „Stack", „Konvence", „Příkazy"
- `docs/PLAN.md` — naplnit cíl, milníky, první úkoly
- `docs/STATUS.md` — nastavit počáteční stav
- `docs/TIMESHEET.md` — vyprázdnit, ponechat hlavičku

## Krok 3 — Vytvořit první milníky

Společně s uživatelem rozdělit projekt na 3–7 milníků (např. M1 až M5), každý milník na 3–8 úkolů. Zapsat do `docs/PLAN.md`.

## Krok 4 — Inicializovat technickou základnu

Podle tech stacku:
- Inicializovat balíčkovací systém (`package.json`, `pyproject.toml`, `go.mod`, atd.)
- Přidat `.gitignore` specifické pro stack (případně rozšířit existující)
- Nastavit lint, formátování, testovací framework
- Vytvořit minimální „hello world" který běží
- Commit: `chore: initial project setup`

## Krok 5 — Smazat tento soubor

```bash
git rm START_HERE.md
git commit -m "chore: remove bootstrap file"
```

## Krok 6 — První skutečný úkol

Uživatel vybere první úkol z `docs/PLAN.md`. Claude přepne `docs/STATUS.md` na „Probíhá", přidá řádek do `docs/TIMESHEET.md` a začne pracovat podle `docs/workflow.md`.
