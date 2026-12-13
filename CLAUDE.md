# jonasbruns.com — personal site

Personal homepage for **Jonas Bruns**, served at `https://jonasbruns.com`.

## What this is

A single static page about Jonas. Deliberately tiny: no framework, no build step,
no dependencies. Just hand-written HTML + CSS that Caddy serves as files.

## Stack & structure

- **Plain static HTML + CSS.** No Node, no bundler, no JS framework. (A few lines of
  vanilla JS are fine if ever needed — e.g. the footer year.)
- Files:
  - `index.html` — the whole page (Hero → About → Work & projects → Links/contact)
  - `styles.css` — all styling; responsive; supports light + dark via `prefers-color-scheme`
  - `assets/` — favicon, photo, og-image
  - `docs/specs/` — the approved design doc this was built from

## Preview locally

No build. Either open `index.html` directly, or for correct relative paths:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Conventions

- Keep it dependency-free and fast. Don't add a framework or build step without a real reason.
- Semantic, accessible HTML (landmarks, alt text, focus states, good contrast).
- Edit content in `index.html`; placeholders are marked with `<!-- TODO -->` comments.

## Hosting & deploy

Served by the **single Caddy instance on the Hetzner VPS** (container `triage-caddy`). It
owns ports 80/443 on the box, so it is the edge for every site on it, including this one.
The names are left over from a WhatsApp app that shared the stack until it was retired on
2026-12-13.

**Infra facts:**
- **VPS:** Hetzner, Ubuntu 26.04, public IP **168.119.247.89**.
- **DNS:** registrar/DNS is **Strato**. Apex `jonasbruns.com` and `www` A-records point
  at the VPS IP. (Historically the apex pointed at Strato's WordPress hosting — now retired.)
- **TLS:** automatic via Caddy + Let's Encrypt once DNS resolves to the VPS.

**Deploy flow:**
1. This repo is cloned on the VPS at **`/opt/jonasbruns-site`**.
2. Push to `origin main` here → a GitHub Action runs `git pull` there.
3. No restart needed — Caddy serves the files live.

**⚠️ Cross-repo coupling (important):** the *serving config* for this site does NOT live
in this repo. It lives in the private **`whatsapp-triage` repo** (checked out on the VPS at
`/opt/whatsapp-mcp`), which now holds only the shared `Caddyfile` and `docker-compose.yml`.
There, the Caddyfile has the `jonasbruns.com` site block (static files, cache headers, the
`/ceibs` route, and a `hide` list that keeps `.git`, docs and tooling from being served), and
the compose file bind-mounts `/opt/jonasbruns-site` read-only into the container.

To deploy a serving change, push it there, then on the VPS:
```
cd /opt/whatsapp-mcp && git pull --ff-only && docker compose up -d --force-recreate caddy
```
`--force-recreate` is needed because `git pull` replaces the bind-mounted Caddyfile.

So: **content changes** = this repo. **Serving/TLS/routing changes** = the `whatsapp-triage` repo's Caddyfile.
