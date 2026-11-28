# V1 / V2 branching

V1 and V2 share this repository until V2 is ready to move to its own repo. These rules keep the two from interfering.

| Branch | What it holds | Who merges into it |
|---|---|---|
| `main` | **V1** (the live game). V1 work only. | V1 PRs |
| `v2` | **V2 integration branch**: `v2/` (code) and `docs/v2/` (design + spec). | PRs from `v2/*` branches |
| `v2/<topic>` (e.g. `v2/t-004-station-order`) | One V2 ticket or feature, branched from `v2` | — |

Rules:
1. Every V2 branch starts from `v2`, and every V2 PR targets `v2`, **never `main`**.
2. V2 work only touches `v2/` and `docs/v2/`. Never edit V1 files (repo root `src/`, `public/`, `netlify/`, `supabase/`, `index.html`, root `package.json`) from a V2 branch.
3. V1 fixes go to `main` in their own PR. If V2 needs them, merge `main` into `v2`. Never merge in the other direction.
4. Deployment: the V1 Netlify site builds `main` from the repo root. A separate V2 Netlify site builds `v2` with base directory `v2` (see `v2/netlify.toml`).
5. Agents follow the ticket workflow in `docs/v2/spec/10-backlog.md`, with branch name `v2/<ticket-id>-<slug>`.

## Moving V2 to its own repo later
When V2 no longer needs anything from V1, extract it with its history:
`git subtree split --prefix=v2 -b v2-only`, then push `v2-only` to the new repo as `main`, and copy `docs/v2/` into it as `docs/`. Until then, a single repo is simpler.
