# Skills pro Claude Code

Skills jsou návody (soubory `SKILL.md`), které si Claude Code načte automaticky, když se úloha hodí k jejich popisu.
Projekt používá skills ze dvou zdrojů: jeden jako plugin, druhý jako kopii v této složce.

## Skills z pluginu

`python-dev` a `python-refactor` pocházejí z pluginu `python-skills@python-skills` ([1y33/python-skills](https://github.com/1y33/python-skills), licence MIT).
Plugin je nainstalovaný pro celý uživatelský účet, ale globálně vypnutý. Zapíná ho jen `.claude/settings.json` v tomto repozitáři.

| Skill | K čemu |
|-------|--------|
| `python-dev` | psaní, kontrola a testování Pythonu, nastavení projektu |
| `python-refactor` | úklid kódu bez změny chování: nejdřív testy, pak malé ověřené kroky |

Jednorázová instalace na novém počítači:

```bash
claude plugin marketplace add 1y33/python-skills
claude plugin install python-skills@python-skills --scope user
```

Pak v `~/.claude/settings.json` nastav `"python-skills@python-skills": false` v `enabledPlugins`, aby byl plugin zapnutý jen v projektech, které o to požádají.
Plugin se aktualizuje příkazem `/plugin`; verze tedy není zamčená na konkrétní commit.

## Skills zkopírované v této složce

Soubory jsou zkopírované beze změny. Při aktualizaci je zkopíruj znovu ze zdroje a uprav commit níže.

| Skill | K čemu |
|-------|--------|
| `coding-standards/` | konkrétní pravidla s příklady „špatně / dobře“ (chyby, návrh, výkon, OOP) |
| `testing/` | psaní testů v pytest (struktura, fixtures, parametrizace, mockování) |
| `tooling/` | nastavení ruff, mypy, pytest a uv |

Zdroj:

- **python-best-practices:** https://github.com/ludo-technologies/python-best-practices, commit `fa0d3f58afb8bf56c028bb559e0e7bc1538e079a` (21. 10. 2026), licence MIT v `LICENSE-python-best-practices`.
  Nepřevzaté skills: `data-science` (pandas/NumPy, projekt je nepoužívá) a `web-application` (FastAPI, projekt zatím nemá webové API).

## Pořadí pravidel

Skills jsou psané pro zkušené vývojáře a produkční kód. Martin se Python teprve učí, proto platí toto pořadí:

1. **`CLAUDE.md`** (malé kroky, vysvětlování, raději jednoduchý čitelný kód).
2. **`python-dev` a `python-refactor`**.
3. **`coding-standards`, `testing`, `tooling`**.

Pokročilé vzory ze skills zaváděj, až když je projekt opravdu potřebuje, a vždy je vysvětli.

### Známé rozpory mezi skills

| Téma | python-dev | python-best-practices | Platí |
|------|-----------|-----------------------|-------|
| Rozhraní | `abc.ABC`, `Protocol` jen pro cizí typy | preferuje `Protocol` | `abc.ABC` (dědičnost je pro začátečníka čitelnější) |
| Docstringy | jen tam, kde kód sám nestačí | Google styl u všech veřejných funkcí | krátký docstring u veřejných funkcí je v pořádku |
| Instalace nástrojů | `uv add --dev`, `uv sync --locked` | ukázky i s `uv pip install` a `optional-dependencies` | `uv add --dev` a `uv sync` (viz `CLAUDE.md`) |
| Analýza kódu | ruff, mypy, pytest | navíc `pyscn` | `pyscn` jen po schválení Martinem |
