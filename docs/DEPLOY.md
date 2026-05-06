# Deploying michal-giza-site

The repo is on GitHub. Two paths to ship it on Cloudflare Pages — pick
whichever feels lower-friction tomorrow.

## Path A — Connect via dashboard (recommended, ~5 clicks, 2 min)

This is the same flow you used for `bike-news-room`. No CLI auth, no
tokens to manage; Cloudflare watches the repo and rebuilds on every push.

1. Go to https://dash.cloudflare.com → **Workers & Pages** → **Create**.
2. **Pages** tab → **Connect to Git** → select GitHub.
3. If you haven't already authorized Cloudflare to see your repos, click
   **Add an account** and grant access (you can scope it to just
   `michal-giza-site` for safety).
4. Pick `michal-giza/michal-giza-site` from the list.
5. Build configuration:

   | Setting | Value |
   |---|---|
   | Project name | `michal-giza` (URL becomes `michal-giza.pages.dev`) |
   | Production branch | `main` |
   | Framework preset | **None** |
   | Build command | (leave empty) |
   | Build output directory | `public` |
   | Root directory | (leave empty) |
   | Environment variables | (none) |

6. **Save and Deploy**. First build is ~10 seconds. The URL appears
   under the project page.

## Path B — Deploy from this machine via wrangler (one-time token setup)

If you'd rather push directly from `michal-giza-site/` without going
through GitHub each time, use Wrangler. Requires an API token created
on the Cloudflare dashboard.

1. https://dash.cloudflare.com → **My Profile** → **API Tokens** →
   **Create Token** → **Custom Token** with permissions:
   - Account → **Cloudflare Pages** → **Edit**
   Scope to **All accounts** (or just yours).
2. Copy the token. Save in `~/.zshrc`:
   ```bash
   export CLOUDFLARE_API_TOKEN=<your-token>
   ```
3. Reload shell, then from this repo:
   ```bash
   npx wrangler@latest pages deploy ./public --project-name=michal-giza
   ```
4. Subsequent deploys: same command. ~10 seconds end to end.

## Custom domain

After Path A or B, in **Pages → michal-giza → Custom domains**:

1. Add a domain you own (suggested: `michal-giza.com` or `flutterfactory.dev`).
2. Cloudflare auto-issues the SSL cert (usually within 60 s).
3. If the domain isn't already on Cloudflare DNS, add a CNAME:
   `@ → michal-giza.pages.dev`.

## Domain shopping

Pick before publishing — the canonical URL goes everywhere (articles,
GitHub bios, Substack profile). Suggestions, in priority order:

| Domain | Reason | Approx cost |
|---|---|---|
| `michal-giza.com` | Personal brand. Clean, durable. | ~$15/yr |
| `flutterfactory.dev` | Memorable; matches the article framing. | ~$15/yr |
| `mgiza.dev` | Short, devy. | ~$15/yr |

Buy via Cloudflare Registrar (no markup) for one-step DNS integration.

## After it's live

- Update the GitHub profile page (`michal-giza/michal-giza` repo, the
  one with the special README) so your profile picture has a link.
- Drop the URL into both project READMEs:
  - `flutter-dev-agents/README.md` — under "About" or top of the doc.
  - `rag-to-agents/README.md` — same.
- Tweet/post about it once article #1 publishes.
