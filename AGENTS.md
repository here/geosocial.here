# geosocial.here

A collection of links and notes on geosocial protocols and examples (`index.md`, `resources.md`), plus a minimal site.

## Working in parallel

Other people and agents may be working in this repo at the same time.

- Run `git pull --rebase` before you start and again before you push.
- Keep commits small and focused, and stage only the files you changed. Do not use `git add -A` or `git add .`.
- Do not reset, force-push, or rewrite shared history. Do not revert changes you did not make.
- If a file changed under you, re-read it and merge. Do not overwrite it.
- If a push is rejected, rebase onto the remote and resolve the conflicts. Never force-push.

## Site

- `docs/` is the site root. It is the single source for two hosts:
  - **GitHub Pages** serves from `main:/docs` at https://here.github.io/geosocial.here/
  - **Cloudflare** serves `docs/` as Worker static assets at https://geosocial.here (see `wrangler.jsonc`, worker `geosocial-here`, custom domain route)
- Deploy to Cloudflare with `set -a; . ~/.config/cloudflare/cf.env; set +a; npx wrangler deploy`. Use the credentials in that file: the `CLOUDFLARE_API_TOKEN` already set in the shell environment is invalid. GitHub Pages rebuilds when you push to `main`.
- Do not add `docs/CNAME`. The custom domain is served by Cloudflare, not GitHub Pages.
- Reference pattern: `../also.here`, which uses the same layout.
