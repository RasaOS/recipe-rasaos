# CLAUDE.md — recipe-rasaos

You are in **`rasa.recipe.rasaos`**, the base RasaOS vertical: a composition declaration, not code.

1. Every part in `requires.elements` is pinned by `tag` (or `commit`); the kernel refuses ranges.
2. Every name in `recipe.json` `parts` must be one of those pins.
3. Bump a pin, then re-run the kernel validator (README) and bump the version (`VERSION`, `rasa.json`, `CHANGELOG.md`, README).
4. No secret values anywhere; settings that are secrets name a Vault entry.
