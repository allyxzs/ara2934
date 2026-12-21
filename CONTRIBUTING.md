# Contributing — ARA 2934 · Home Guardian · Rest

Thank you for helping homes feel safer at night. This project is local-first: the Home Guardian never sends household routines anywhere, and contributions must keep it that way.

## Principles

- **Local-first:** no analytics, no tracking, no network calls. Household lists live in the browser only.
- **Calm safety:** checks should soothe, never alarm. Avoid fear-based wording and red-alert styling for routine items.
- **Trilingual parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish (es). Mirror changes across `README.md`, `README.pt-BR.md` and `README.es.md`.
- **Accessible by default:** large tap targets, clear focus states, works with keyboard only, readable at 200% zoom.

## Getting started

1. Open `index.html` in a browser — no build step.
2. Run the tests before and after your change:

```bash
node tests/run.mjs
```

3. Keep changes small and specific; one concern per commit.

## Checks

- `node tests/run.mjs` passes locally.
- CI (`.github/workflows/ci.yml`) runs the same suite on push and pull request.
- New strings added in all three languages.
- `CHANGELOG.md` updated under Unreleased.

## Resumo (PT)
Contribuições devem ser local-first, calmas e trilíngues (EN/PT/ES). Rode `node tests/run.mjs` antes e depois, espelhe mudanças nos três READMEs e atualize o changelog.

## Resumen (ES)
Las contribuciones deben ser local-first, tranquilas y trilingües (EN/PT/ES). Ejecuta `node tests/run.mjs` antes y después, refleja los cambios en los tres README y actualiza el changelog.
