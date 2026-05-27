# Konvence

## Git

### Větve

- `main` — vždy buildovatelná, vždy odpovídá tomu co je na **dev**.
- `feat/<jméno>` — nová funkčnost. Příklad: `feat/login-flow`.
- `fix/<jméno>` — oprava bugu. Příklad: `fix/session-timeout`.
- `chore/<jméno>` — refaktor, závislosti, build, CI.
- `docs/<jméno>` — jen dokumentace.

Po mergi do `main` se feature branch maže.

### Commit zprávy

Formát (zjednodušený Conventional Commits):

```
<typ>: <stručný popis v imperativu, max 72 znaků>

<volitelný body — proč, ne co. Wrapnutý na 80 znaků.>
```

**Typy:**
- `feat` — nová funkčnost pro uživatele
- `fix` — oprava bugu
- `refactor` — změna kódu beze změny funkčnosti
- `chore` — build, závislosti, infra, formátování
- `docs` — pouze dokumentace
- `test` — pouze testy
- `style` — pouze formátování / kosmetika

**Příklady:**
```
feat: add password reset endpoint

Resets are valid for 1 hour. Tokens are single-use and stored
hashed in users.reset_token_hash.
```

```
fix: prevent session from being refreshed after logout
```

```
chore: bump axios to 1.7.0
```

**Pravidla:**
- Imperativ („add", ne „added" nebo „adding").
- Anglicky.
- První řádek max 72 znaků.
- Žádné emoji, žádné `[ticket-id]` prefixy (pokud projekt nevyžaduje).
- Body píšeme jen když je co dodat — krátké commity nepotřebují body.

### Tagy

- `vMAJOR.MINOR.PATCH` (semver).
- Tag = co je na **prod**.
- Tag se vytváří **až po** úspěšném deployi, ne před.

```bash
git tag -a v0.3.0 -m "Release v0.3.0"
git push origin v0.3.0
```

### Co necommitovat

- `.env`, `*.local`, credentials, klíče → patří do `.gitignore`.
- Velké binární soubory → LFS nebo externí storage.
- IDE-specifická nastavení → kromě sdílených pravidel (`.editorconfig`, `.vscode/settings.json` pokud tým souhlasí).
- Generované soubory (build outputy) → `.gitignore`.

## Code

### Jazyk

- **Kód, identifikátory, komentáře:** angličtina.
- **Dokumentace pro uživatele projektu:** dle dohody (typicky čeština pro lokální projekty).
- **Komunikace Claude ↔ uživatel:** čeština.

### Pojmenování

- **Soubory:** kebab-case (`user-service.ts`) pokud jazyk/framework nepředepisuje jinak.
- **Funkce, proměnné:** camelCase v JS/TS, snake_case v Pythonu, atd. — podle stack konvencí.
- **Třídy, typy:** PascalCase.
- **Konstanty:** SCREAMING_SNAKE_CASE.

### Komentáře

- **Defaultně žádné komentáře.** Jasná jména proměnných nahrazují většinu komentářů.
- Komentář píšeme jen když je nejasné **proč** — ne **co**.
- Žádné komentáře typu `// upraveno pro tiket X` nebo `// odstraněno`. Tyhle informace patří do commit zprávy a git historie.

### Formátování

- Per-jazyk formatter spuštěný před commitem (Prettier, Black, gofmt, …).
- Lint must pass before commit.
- Žádné mixování tabů a mezer.
- LF konce řádků (`.gitattributes` to zajistí).

## Závislosti

- **Přidat novou závislost** = napsat krátké zdůvodnění v commit zprávě.
- Preferovat **stabilní, udržované** balíčky (poslední release < 1 rok, > 1000 stars / aktivní maintainer).
- **Žádné** balíčky s 0 weekly downloads nebo neznámého autora bez ověření.
- Lock soubor (`package-lock.json`, `poetry.lock`, …) **vždy** commitujeme.

## Testy

- Nová funkčnost by měla mít test (pokud projekt testy má).
- Bugfix by měl mít regression test, který bez fixu selhával.
- Žádné `.skip` / `xfail` bez TODO komentáře s podmínkou kdy se má vrátit.
- Mock jen externí systémy (síť, externí API). DB v integration testech reálná.

## Bezpečnost

- **Žádné** secrets v kódu, ani v komentářích, ani v test fixtures.
- Vstupy z venku (HTTP, file, user input) **vždy** validovat.
- SQL injekce, XSS, CSRF — chránit se základními praktikami frameworku.
- Logy nesmí obsahovat hesla, tokeny, PII.
