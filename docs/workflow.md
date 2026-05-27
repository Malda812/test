# Workflow

Detailní popis pracovního postupu. Zkrácená verze je v `CLAUDE.md`.

## Princip

**Jeden úkol = jedna session.** Mezi úkoly `/clear`.

**Pět fází úkolu:** Plan → Implement → Test → Commit → Review.

**Uživatel řídí, Claude implementuje, uživatel ověřuje.**

---

## Start session

1. **Uživatel** otevře Claude Code v adresáři projektu.
2. **Uživatel** napíše: *„Pokračujeme. Dnes řešíme úkol M\<X.Y\>."* nebo *„Co máme dál?"*
3. **Claude** přečte `CLAUDE.md`, `STATUS.md`, `PLAN.md`. Potvrdí kontext.
4. **Claude** ujasní rozsah úkolu — pokud něco není jasné, ptá se **dřív** než cokoliv mění.

## Fáze 1 — Plan

U netriviálního úkolu Claude napíše krátký plán:
- Které soubory bude měnit
- Jaká bude struktura změn
- Jaká rizika nebo nejasnosti vidí
- Jak otestuje výsledek

**Uživatel** plán schválí nebo upraví. **Teprve potom** Claude začne měnit kód.

U triviálního úkolu (změna textu, zjevný typo, doplnění configu) může Claude přeskočit a rovnou implementovat.

## Fáze 2 — Implement

Claude:
1. Přesune úkol v `STATUS.md` do „Probíhá" se začátečním časem.
2. Přidá řádek do `TIMESHEET.md` (datum, úkol, začátek).
3. Píše kód. **Drží se rozsahu úkolu.**
4. Průběžně dává krátké updaty co dělá (1 věta za milník — ne kompletní výstupy nástrojů).

**Co dělat když narazím na něco mimo rozsah:** Zapsat do `NOTES.md`, **neopravovat**, pokračovat v úkolu.

## Fáze 3 — Test

Podle povahy úkolu:
- **Backend / logika:** spustit unit testy, integration testy.
- **API:** otestovat endpoint (curl, httpie, test framework).
- **UI:** spustit dev server, projít golden path manuálně. Popsat uživateli co a jak ověřit.
- **DB migrace:** spustit migraci, ověřit schéma.
- **Build/lint:** vždycky před commitem.

Pokud Claude **nemůže** něco ověřit (typicky UI), říct to uživateli explicitně, ne tvrdit „funguje".

## Fáze 4 — Commit

1. `git status` — zkontrolovat co je staged.
2. `git diff` — projít diff. Pokud něco mimo rozsah, vrátit/zahodit.
3. `git add <konkrétní soubory>` — **ne** `git add .` (nechytíme tím náhodou secrety nebo nechtěný šum).
4. Commit zpráva podle `conventions.md`.
5. Push (pokud uživatel nemá pravidlo „push až ručně").

**Nikdy** `--no-verify` nebo `--amend` na zveřejněný commit.

## Fáze 5 — Review

1. **Uživatel** projde diff (`git show HEAD`, GitHub UI, IDE).
2. **Uživatel** ověří, že úkol řeší zadání.
3. Pokud OK:
   - Claude přesune úkol v `STATUS.md` z „Probíhá" do „Hotovo".
   - Aktualizuje `dev` commit hash v `STATUS.md`.
   - V `PLAN.md` označí úkol jako `[x]`.
4. Pokud ne:
   - Uživatel popíše co je špatně.
   - Claude opraví (nový commit, **ne** amend).
   - Zpět na review.

## Konec úkolu

1. Uživatel napíše `/cost` v Claude Code.
2. Zkopíruje výstup Claudovi.
3. Claude doplní finální řádek do `TIMESHEET.md` (konec, trvání, tokeny, cena, commits).
4. Claude aktualizuje souhrn ve `TIMESHEET.md`.
5. **Uživatel:** `/clear`. Další úkol = nová session.

## Deploy na prod

Když uživatel řekne „nasaď na prod":
1. Vytvořit git tag `vX.Y.Z` na aktuálním commitu.
2. Push tagu.
3. Spustit deploy (pokud automatizovaný) nebo dát uživateli kroky (pokud manuální).
4. V `STATUS.md` aktualizovat řádek `prod`.

## Konec dne / pauza

Před koncem dne nebo delší pauzou:
1. Commit + push všeho rozdělaného (nebo `git stash` pokud opravdu nelze).
2. `STATUS.md` — zapsat, kde jsme skončili a co je další krok.
3. `NOTES.md` — zapsat věci k zapamatování pro příští session.
4. `/clear`.

Začátek dalšího dne: nová session, „Pokračujeme. Přečti `STATUS.md` a řekni mi kde jsme skončili."

## Když se něco rozbije

- **Testy padají po mé změně:** Opravit, pokud souvisí s úkolem. Pokud nesouvisí (preexisting failure), zapsat do `NOTES.md` a říct uživateli.
- **Build se nepodaří:** Vrátit poslední změnu nebo opravit. Necommitovat rozbité.
- **Git problém (konflikt, detached head, …):** Ptát se uživatele, nedělat destruktivní akce.
- **Něco se mi nepovedlo víckrát po sobě:** Zastavit, popsat uživateli co jsem zkusil, zeptat se.

## Když jsem v pochybnostech

Spíš se zeptat než hádat. Levné je zeptat se, drahé je odimplementovat špatnou věc.
