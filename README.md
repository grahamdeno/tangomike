# tangomike.app

The home page for Graham D.'s iPhone apps. Each app with a live site is linked from this page.

The main lineup is grouped as Everyday (Shoebox, Pop In, Overlap), Family & people (Held Dear, Zusammen, Sinew) and For yourself (Scales, Lineation). A quieter "Coming next" list names NVNTRY and Rep Bell.

The AI work page (`site/ai/`) writes up four private apps: Late Ice, Louie, Tolstoy and Recap Laps. It never links to the apps or their repos, and every picture and video uses invented or public-domain content. Evaluation numbers on it come from runs recorded in each app's repo; add a number only when there is a run behind it.

- `site/`: the static site. No build step, no scripts, strict CSP (`site/_headers`).
- `.github/workflows/site.yml`: deploys `site/` to the Cloudflare Pages project `tangomike-home` on pushes to main.

| App | Site | Source |
|---|---|---|
| Shoebox | inmyshoebox.com | grahamdeno/Shoebox |
| Pop In | popin.tangomike.app | grahamdeno/popin (`site/`) |
| Overlap | overlap.tangomike.app | grahamdeno/overlap (`site/`) |
| Held Dear | helddear.tangomike.app | grahamdeno/helddear (`site/`) |
| Zusammen | zusammen.tangomike.app | grahamdeno/zusammen |
| Sinew | — | — |
| Scales | scales.tangomike.app | grahamdeno/scales (`site/`) |
| Lineation | lineation.tangomike.app | grahamdeno/lineation (`site/`) |
| NVNTRY | — | — |
| Rep Bell | repbell.tangomike.app | grahamdeno/repbell (`site/`) |

Support for every app: support@tangomike.app.
