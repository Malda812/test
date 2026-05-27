# Timesheet — {{PROJECT_NAME}}

> Log času a token spotřeby per úkol. Claude doplňuje řádky průběžně, tokeny vyplní podle `/cost` výstupu od uživatele.

## Záznamy

| Datum | Úkol | Začátek | Konec | Trvání | Tokeny (in/out) | Cena (USD) | Commits | Poznámka |
|---|---|---|---|---|---|---|---|---|
| *(zatím žádné)* | | | | | | | | |

## Souhrn

**Doba projektu:** {{START_DATE}} → *(probíhá)*
**Celkem úkolů hotových:** 0
**Celkový čas:** 0h 0m
**Celkové tokeny:** 0 (0 in / 0 out)
**Celková cena:** $0.00

---

## Jak se vyplňuje

**Při startu úkolu** Claude přidá řádek:
```
| 2026-05-16 | M1.1 Login endpoint | 09:15 | — | — | — | — | — | |
```

**Po dokončení úkolu:**
1. Uživatel napíše `/cost` v Claude Code.
2. Zkopíruje výstup Claudovi.
3. Claude doplní řádek:
```
| 2026-05-16 | M1.1 Login endpoint | 09:15 | 10:40 | 1h 25m | 142k / 8.2k | $2.34 | e8d1f9a | |
```

**Souhrn** Claude přepočítá při každém doplnění (nebo na vyžádání).

## Kategorie úkolů (volitelné)

Pro detailnější reporting můžeš úkol rozdělit na fáze a vést je jako samostatné řádky:
- `M1.1a planning`
- `M1.1b implementation`
- `M1.1c testing`
- `M1.1d review`
