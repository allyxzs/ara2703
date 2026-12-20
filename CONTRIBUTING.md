# Contributing to ARA 2703 — Fauna Guide · Birds

Thank you for helping this local-first, trilingual fauna guide teach birds accurately and kindly.

## Ways to contribute
- **Correct a fact:** cite a reliable field guide or peer-reviewed source and name the trait that changes (bill, wing, tail, call, habitat, diet, season) for one of the six curated species or a proposed addition.
- **Add a fact, species or question:** choose species that teach a clear contrast (nocturnal/diurnal, hovering/soaring, colony/solitary) and traits observable without handling birds, approaching nests or colonies, or feeding wildlife. Explain the guiding scenario it enables.
- **Improve teaching wording:** clearer comparisons, better local bird names, or a correction in EN, PT or ES.
- **Report a bug:** browser, language, search term or quiz step, expected versus actual behaviour. Never include precise nest, roost or colony locations.

## Run it locally
Open `index.html` in a modern browser. No build step, dependencies or server.

## Run the tests
```bash
node tests/run.mjs
```
Use Node 20, as CI does. Tests must pass before and after your change; when adding facts, species or questions, update test expectations in the same pull request so counts and language parity remain verified.

## i18n rules: EN/PT/ES parity
- Every user-visible string, field fact and quiz question exists in English, Portuguese and Spanish; no language falls back to another.
- Change all three versions in the same commit, keeping measurements, dates and species meaning identical while adapting local names and idioms naturally.
- Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes, and mirror `docs/guide.md` across its EN/PT/ES sections.
- Verify search finds each fact from vocabulary in every language.

## Local-first principles
- No accounts, tracking, analytics, network calls or external runtime assets.
- Preferences live only in `localStorage` under the `ara2703:` namespace; never store sensitive wildlife locations.
- The page must work offline from a single `index.html` and degrade gracefully without storage.
- Honesty over completeness: a smaller correct guide beats a larger speculative one; label uncertain traits as uncertain.

## Pull requests
One topic per pull request. Describe the guiding or teaching scenario improved, state your testing (`node tests/run.mjs` plus manual EN/PT/ES checks), and cite sources for bird facts. Contributions are licensed under the repository's MIT license.
