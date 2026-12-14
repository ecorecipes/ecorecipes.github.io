# ecorecipes.github.io

The landing page and ecosystem portal for the [ecorecipes](https://github.com/ecorecipes) organization: a 72-package Julia 1.13 guide organized by biological scale × management stage, family, task, and cross-package weak-dependency extensions.

It is a static site with no frontend build step. GitHub Pages serves the repository root as is.

## Layout

| File | Purpose |
|------|---------|
| `index.html` | Compact homepage: hero, eight family overview cards, portal links, and `EcorecipesRegistry` install guide |
| `packages.html` | Dedicated searchable/filterable package catalogue (supports `?family=`, `?role=`, `?q=`) and task guide |
| `matrix.html` | Dedicated matrices page: Biological Scale × Management Stage map and searchable Compatibility, CI & Weakdep Matrix |
| `assets/packages.js` | **The catalogue**: families, roles, packages, Scale × Stage map, and task guide |
| `assets/matrix.js` | Auto-generated metadata (versions, Julia compat, CI workflows, Lean 4 proofs, weakdep extensions) |
| `assets/app.js` | Shared multi-page renderer for `index.html`, `packages.html`, and `matrix.html`, filters, and hero CA animation |
| `assets/style.css` | Styles, including light and dark themes |
| `scripts/build_matrix.py` | Regenerates `assets/matrix.js` directly from local `*.jl/Project.toml` checkouts |

## Refreshing the compatibility & extension matrix

From a workspace containing local clones of the `ecorecipes` Julia repositories:

```sh
python3 scripts/build_matrix.py /path/to/workspace
```

## Adding or editing a package

Edit `assets/packages.js` and add an entry to `PACKAGES`:

```js
{
  name: "MyPackage.jl",      // repository name under github.com/ecorecipes
  family: "population",      // an id from FAMILIES
  role: "method",            // an id from ROLES
  docs: true,                // true once https://ecorecipes.github.io/MyPackage.jl/ is live
  blurb: "One or two sentences for someone deciding whether this is the package they need.",
  tags: "extra search keywords",
},
```

Optionally add entries to `SCALE_MAP` and `TASKS`, then re-run `scripts/build_matrix.py`. Counts, filter chips, CI badges, and weakdep extension tables update automatically.

Public repositories that exist in the organization but are missing from the catalogue are detected in the browser and listed under "New on GitHub" at the bottom of the page. To keep a public repository off the page, add its name to `HIDDEN` in `assets/packages.js`.

## Previewing locally

```sh
python3 -m http.server 8000
```

then open <http://localhost:8000>.

## Deploying

GitHub Pages serves `main` / root at <https://ecorecipes.github.io/>.
