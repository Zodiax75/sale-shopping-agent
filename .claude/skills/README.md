# Skills pro Claude Code

Skills jsou návody (soubory `SKILL.md`), které si Claude Code načte automaticky, když se úloha hodí k jejich popisu. Platí jen pro tento repozitář.

## Převzaté skills

| Skill | K čemu |
|-------|--------|
| `python-dev/` | psaní, kontrola a testování Pythonu, nastavení projektu (uv, ruff, mypy, pytest) |
| `python-refactor/` | úklid kódu bez změny chování: nejdřív testy, pak malé ověřené kroky |

- **Zdroj:** https://github.com/1y33/python-skills, commit `f49f3d379dfad341e795c9e21f033eb59b89690f` (8. 11. 2026)
- **Licence:** MIT, plné znění v `LICENSE-python-skills`
- Soubory jsou zkopírované beze změny. Při aktualizaci je zkopíruj znovu ze zdroje a uprav commit výše.

## Pořadí pravidel

Tyto skills jsou psané pro zkušené vývojáře a produkční kód (např. rozhraní přes ABC všude, kde může být víc variant, `mypy --strict`).
**Při rozporu má přednost `CLAUDE.md`**: Martin se Python teprve učí, takže platí malé kroky, vysvětlování a raději jednoduchý čitelný kód.
Pokročilé vzory ze skills zaváděj, až když je projekt opravdu potřebuje, a vždy je vysvětli.
