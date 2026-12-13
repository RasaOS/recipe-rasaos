# Changelog — recipe-rasaos

## 0.1.1 — 2026-12-12

- Pins moved to released tags: `rasa.core` v0.6.0, `rasa.tenant.core` v1.5.0, `rasa.tenant.base` v0.1.1. The kernel's `recipe.Parse` accepts it.

## 0.1.0 — 2026-12-12

First release: the base RasaOS vertical.
- Nine pinned parts: frontend.rasaos with its two domains, tenant.base as the project template at `/rasa/app`, tenant.core, modules tasks/notes/files, and rasa.core.
- `recipe.json` in kernel R24 schema 1. The kernel's `recipe.Parse` (kernel origin/main) accepts it: 9 pins, the vertical, 3 modules, the project, 3 checks.
- `project.template` names the tenant Element. The kernel does not apply `project` yet (R1), so the README gives the manual step.
- Canon/kernel recipe format divergence filed as canon triage SA-039.
