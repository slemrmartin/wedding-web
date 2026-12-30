# Svatební web

Jana Crhová a Martin Šlemr · 1. 5. 2027

Statický český web bez závislostí a bez sestavení.

## Struktura projektu

- `index.html` – obsah, navigace, SVG ilustrace a vložená mapa.
- `styles.css` – responzivní vzhled.
- `assets/photos/` – optimalizované fotografie v záhlaví.
- `SPEC.md` – funkční a vizuální specifikace.
- `AGENTS.md` – vývojové pokyny.
- `.github/workflows/pages.yml` – nasazení na GitHub Pages.

## Lokální náhled

V kořeni repozitáře spusť:

```sh
python -m http.server 8000
```

Otevři http://localhost:8000/ v prohlížeči. Pro kontrolu projektové cesty spusť server v nadřazeném adresáři, ve kterém je repozitář pojmenovaný `wedding-web`, a otevři http://localhost:8000/wedding-web/.

Mapa i externí odkazy vyžadují připojení k internetu.

## Nasazení

Existující GitHub Actions workflow nasazuje obsah na GitHub Pages při push do `main` (případně ručním spuštěním na `main`). Do artefaktu kopíruje HTML, CSS a adresář `assets/`. Sestavení není potřeba.

Výchozí projektová adresa: https://slemrmartin.github.io/wedding-web/ (případná vlastní doména se řídí stávajícím nastavením Pages). Změny v pracovní větvi se samy nenasazují. Po schválení pull requestu a sloučení zkontroluj výsledek workflow v Actions.
