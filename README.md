# recipe-rasaos

**Version:** 0.1.0 · `rasa.recipe.rasaos` · public

The **base RasaOS vertical**. Installing it into a kernel container gives you
the RasaOS shell, a ready tenant at `/rasa/app`, and the everyday modules.
Every part is pinned.

| Part | Element | Pin |
|---|---|---|
| Vertical (frontend) | `rasa.frontend.rasaos` | v0.8.15 |
| Its domains | `rasa.domain.code`, `rasa.domain.canvas` | v0.60.1, v0.11.0 |
| **Tenant (project template)** | `rasa.tenant.base` → `/rasa/app` | v0.1.0 |
| Tenant brain | `rasa.tenant.core` | v1.4.1 |
| Modules | `rasa.module.tasks`, `rasa.module.notes`, `rasa.module.files` | v1.0.0, v0.2.0, v0.1.0 |
| Brain layer | `rasa.core` | `228275d` (→ v0.6.0 once tagged) |

## Files

- `rasa.json`: `kind: recipe`, `nature: code`. `requires.elements` is the pinned part list.
- `recipe.json` (kernel R24, schema 1): `parts` (vertical, modules), `project` (the tenant template and where it goes), `settings` (the install form), `checks` (post-install probes), `uninstall` (keep `/rasa/app`).

## Install

On a running kernel, as the owner: `POST /v1/recipes/install` with
`{"name": "rasa.recipe.rasaos"}` (or from the console). element-manager pulls
every pinned part into the kernel and runs the checks.

What should happen to `/rasa/app`: copy `rasa.tenant.base` there (the
`project` block), then run its `bin/setup` to install the tenant's brain into
the project. The kernel validates `project` but does not act on it yet (R1).
Until it does, do it by hand inside the container:

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/RasaOS/tenant-base /rasa/app
cd /rasa/app && rm -rf .git && git init -q && bin/setup
```

## Validate

`recipe.json` is checked by the kernel's own parser
(`element-manager/internal/recipe`). From a kernel checkout:
`go run ./element-manager/cmd/recipecheck rasa.json recipe.json`, a ten-line
harness around `recipe.Parse`; see this repo's CHANGELOG for the result. The
manifest also passes `RasaOS/schema` 0.4.0.

## Canon note

Canon's recipe format (doc 09: a signed JSON in `content/` with version
ranges, kernel and frontend image blocks, `first_run`) is not what the kernel
implements (R24: `recipe.json` beside `rasa.json`, exact pins). This recipe
follows the kernel, because that is what installs today. Canon triage
**SA-039** records the divergence and the missing "a recipe sets up a default
tenant" concept.
