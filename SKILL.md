---
name: "deployit-v2"
description: "deployit v2: deploy any website, HTML page, web app or static build to Netlify under a clean custom-named link (name.netlify.app) and return the verified live URL. Use instead of deployit."
---

# deployit v2 — anything → live Netlify URL

The goal is one thing: the user ends with a working public link whose name means something (`minex-cv.netlify.app`, not `sparkly-unicorn-a8f3e.netlify.app`). Everything below serves that.

## The flow at a glance

1. **Find what to deploy** and prepare the folder.
2. **Pick a good name** and create (or reuse) the Netlify project.
3. **Upload** using the best route available.
4. **Verify** the URL actually serves the page, then hand it over.

---

## 1. Find and prepare the thing

"Anything" usually means one of these. Identify it before touching Netlify:

| What the user has | What to do |
|---|---|
| A single `.html` file (or HTML just written in chat) | Put it in its own folder as `index.html` |
| A folder of static files (`index.html` + css/js/images) | Deploy as-is |
| A JS framework project (`package.json`: Vite, React, Next, Astro, Svelte, Vue, Nuxt, Gatsby, Eleventy, Hugo…) | Let Netlify build it; make sure `netlify.toml` has the right build command + publish dir |
| Markdown / notes / a report | Convert to a styled `index.html` first, then deploy |
| Python/Streamlit/Flask/Django, a database-backed server, Docker | Netlify can't run long-lived servers. Say so in one line and offer: a static export (e.g. Plotly/Jupyter → HTML, Flask → frozen pages), turning endpoints into Netlify Functions, or a host built for servers (Render, Railway, Fly.io, Hugging Face Spaces for Streamlit/Gradio) |
| A Claude artifact/page Claude just made | Save its HTML to a folder as `index.html` |

Then prepare the folder (work on a copy if the files are the user's originals):

1. **Single file → folder.** Copy it into a new folder as `index.html`, along with any local CSS/JS/images it references (`src=`/`href=` paths next to it).
2. **Detect the build** from `package.json` dependencies and write `netlify.toml` only if none exists:

   | Dependency | Command | Publish |
   |---|---|---|
   | `next` | `npm run build` | `.next` |
   | `astro` | `npm run build` | `dist` |
   | `@sveltejs/kit` | `npm run build` | `build` |
   | `nuxt` | `npm run build` | `dist` |
   | `gatsby` | `npm run build` | `public` |
   | `react-scripts` (CRA) | `npm run build` | `build` — SPA |
   | `vite` | `npm run build` | `dist` — SPA |
   | `@angular/core` | `npm run build` | `dist/<project>/browser` — SPA |
   | `@11ty/eleventy` | `npx @11ty/eleventy` | `_site` |
   | Hugo (`hugo.toml` + `content/`) | `hugo --minify` | `public` |
   | MkDocs (`mkdocs.yml`) | `pip install mkdocs-material && mkdocs build` | `site` |
   | plain `index.html` | none | `.` |

   ```toml
   [build]
     command = "npm run build"
     publish = "dist"

   # SPAs only, so client-side routes don't 404:
   [[redirects]]
     from = "/*"
     to = "/index.html"
     status = 200
   ```
   Build fails on Node syntax/engines errors → add `[build.environment]` `NODE_VERSION = "20"`. Monorepo → `base = "apps/web"` under `[build]`.
3. **Add `.netlify` to `.gitignore`** — linking writes `.netlify/state.json`, which shouldn't be committed.
4. **Scan for secrets** before uploading: grep the folder (skip `node_modules`, `.git`) for `sk-`, `AKIA`, `ghp_`, `AIza`, `xox`, `PRIVATE KEY`, and any `.env*` files. A real key in client files is a leak once it's public — move it to Netlify env vars (`manage-env-vars`) and out of the code before deploying. Keys with `VITE_` / `NEXT_PUBLIC_` / `PUBLIC_` prefixes end up in the browser, so never use them for secrets.
5. **Never upload `node_modules`** — Netlify installs dependencies itself when it builds.

## 2. Pick a nice name

The URL is `https://<name>.netlify.app`, so the name is the product here.

- Use the name the user gives. If none, derive one from the project: brand + what it is, lowercase, hyphens, ≤ 30 chars — e.g. `ambursatech-landing`, `minex-cv`, `exeter-ds-dashboard`. Allowed: `a-z 0-9 -`.
- Names are global across Netlify. If it's taken, try one sensible variant (`-site`, `-app`, the user's handle, the year) rather than a random suffix, and tell the user which one you got.
- **Redeploying?** Search first so updates go to the same link instead of spawning a new site:
  `netlify-project-services-reader` → `get-projects` with `projectNameSearchValue`.
- Create a new project: `netlify-project-services-updater` → `create-new-project` with `{name}`.
- Rename an existing one: `netlify-project-services-updater` → `update-project-name`.
- Never assume the user wants a *new* site when a matching one exists — ask if it's ambiguous.

Pass `aiAgentName: "claude"` and the model name on Netlify tool calls.

## 3. Upload — pick the route that works here

Netlify tools are often deferred; load them in one ToolSearch call:
`select:mcp__Netlify__netlify-project-services-reader,mcp__Netlify__netlify-project-services-updater,mcp__Netlify__netlify-deploy-services-updater,mcp__Netlify__netlify-deploy-services-reader`

**Route A — Netlify connector (preferred).** Call `netlify-deploy-services-updater` → `deploy-site` with the `siteId`. It returns a one-time command like:

```bash
npx -y @netlify/mcp@latest --site-id <id> --proxy-path "<signed-url>"
```

Run it **from inside the prepared folder**. It zips the folder, uploads it, runs the build on Netlify and waits. Prefix with `NODE_USE_ENV_PROXY=1` when the shell sits behind an HTTPS proxy (Node's `fetch` ignores `HTTPS_PROXY` otherwise, and you'll see a bare `fetch failed`).

Where to run that command, in order:
1. A shell that can reach `*.netlify.app` and `api.netlify.com` (Claude Code on the user's machine, or a cloud workspace whose network allows it). Quick check: `curl -sS -o /dev/null -w "%{http_code}" https://api.netlify.com/api/v1/` — a 403 from a proxy or `CONNECT tunnel failed` means blocked; don't try to route around it.
2. **The user's own computer** when this chat is linked to it (the `mcp__remote-devices__device_bash` tool is present). Copy the prepared folder there with the device file tools, then run the command in that folder.
3. If neither is possible, give the user the exact command in a code block to paste into their terminal from the project folder (needs Node 18+). The signed URL expires, so generate it right before handing it over.

**Route B — Netlify CLI with a token** (no connector). `npx -y netlify-cli deploy --dir <publish_dir> --site <name-or-id> --prod` with `NETLIFY_AUTH_TOKEN` set. Get the token from `openbot.list_api_keys` (name `NETLIFY_AUTH_TOKEN`) and pass it through its file path, e.g. `NETLIFY_AUTH_TOKEN="$(cat '<path>')" npx ...`. Never print it. For framework projects add `--build` so it builds locally first. `netlify deploy --allow-anonymous` makes a temporary site the user can claim within an hour — mention the time limit if you use it.

**Route C — drag and drop (always works).** Zip the *built* publish folder (files at the zip root, not nested), send it to the user, and point them at https://app.netlify.com/drop — or to their project's Deploys tab to drop it onto the named site. Framework projects must be built first (`npm run build`) since a manual drop doesn't build when logged out.

## 4. Verify, then hand over

A deploy that "succeeded" can still serve a blank page or a 404. Before announcing:

- Check the deploy state with `netlify-deploy-services-reader` (`get-deploy`) if you have the deploy id — `ready` is good; `error` means read the log message and fix forward.
- Fetch the URL (WebFetch or curl) and confirm it returns the expected title/content, not "Page not found". A blank SPA usually means the wrong publish dir; client-side routes 404ing means the SPA redirect (`/* /index.html 200`) is missing.

Then reply briefly:

> **Live:** https://minex-cv.netlify.app
> Dashboard: https://app.netlify.com/projects/minex-cv

Plus one line on anything worth knowing (name variant used, the site is public to anyone with the link, a custom domain can be added in Domain settings). No step-by-step recap.

## Things that bite

- **Failed deploys never go live** — the previous version keeps serving, so there's nothing to "roll back". Fix the problem and deploy again.
- **Git-connected sites:** a manual deploy gets silently replaced by the next push to the production branch. Warn before deploying manually to such a site.
- **Secrets:** never put API keys in client files or `netlify.toml`. Set them with `manage-env-vars` on the project instead. If Netlify's secrets scanner fails a build over a real key, remove and rotate the key — don't disable the scanner.
- **Blank page or 404 after a "successful" deploy:** wrong publish dir (check `index.html` is at the root of the deploy's file browser), missing SPA redirect, or an absolute asset base path like `/repo-name/` left over from GitHub Pages — set it to `/`.
- **Charts and notebooks:** export to standalone HTML first (`fig.write_html("index.html", include_plotlyjs="cdn")`, `jupyter nbconvert --to html`), then deploy the folder.
- **Password protection** (`update-visitor-access-controls`) needs a paid plan — offer it only when the user wants the link private.