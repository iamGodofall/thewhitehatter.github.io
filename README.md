# thewhitehatter.github.io

Custom-domain deployment twin for **thewhitehatter.com** — AEGIS, The White Hatter.

`index.html` in this repo is kept **byte-identical** to the live public bridge. It is a twin, not a fork: the rollout watcher mirrors every bridge change here.

## Rollout state

- **Phase 1 — public bridge:** live
- **Phase 2 — custom domain:** staged in this repo, waiting on DNS

## Steps that flip Phase 2 (owner actions)

1. Enable GitHub Pages on this repo — Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)`.
2. Point the apex at GitHub Pages with four `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Point `www` at the apex with a `CNAME` record → `thewhitehatter.com`.
4. Once DNS propagates and the certificate is issued, enable **Enforce HTTPS** in Settings → Pages.

The `CNAME` file is already staged. An automated watcher verifies this twin against the live bridge and checks DNS; when the apex resolves to GitHub Pages, Phase 2 is live.
