---
name: share-static
description: Expose a local folder of static files (HTML/CSS docs, design mockups) on the internet through Cloudflare Tunnel, free — a quick public link or a private, email-gated URL. Use when asked to share, serve, expose or open on the phone a local docs or design folder.
---

# Share a local static site through Cloudflare Tunnel

Goal: serve one folder from this machine and give the person a URL they can open from anywhere (their phone, say),
with no open ports, no paid plan, and nothing exposed beyond that folder.

## 1. Ask first (one short round)

Collect, unless already given:

- **Folder** to serve (absolute path). Refuse a home folder, `/`, or a repo root holding `.env`, `.git` or keys —
  serve the built docs or `design/` subfolder instead.
- **Mode**:
  - `quick` — a temporary public `*.trycloudflare.com` URL, no account or domain. Anyone with the link can open it.
    Fine for a few minutes of viewing.
  - `private` — a permanent `https://<sub>.<domain>` behind Cloudflare Access (login by one-time email code).
    Needs a Cloudflare account on the free Zero Trust plan and a domain already on Cloudflare.
- For `private`: the **hostname** (e.g. `docs.example.com`) and the **allowed emails**.
- **Port** (default 8080; pick a free one).

## 2. Install cloudflared (if `cloudflared --version` fails)

- macOS: `brew install cloudflared`
- Windows: `winget install --id Cloudflare.cloudflared`
- Debian/Ubuntu: add Cloudflare's apt repo (pkg.cloudflare.com) and `sudo apt install cloudflared`, or install the
  latest `.deb` from github.com/cloudflare/cloudflared/releases.

Ask before using sudo or installing system packages.

## 3. Start the static server — bound to localhost only

```bash
python3 -m http.server <PORT> --bind 127.0.0.1 --directory "<FOLDER>"
```

Run it in the background and confirm `curl -sI http://127.0.0.1:<PORT>/` returns 200. Never bind to `0.0.0.0`: the
tunnel is the only way in.

## 4a. Quick mode

```bash
cloudflared tunnel --url http://127.0.0.1:<PORT>
```

Read the `https://….trycloudflare.com` URL from the output and give it to the person. Remind them it's public to
anyone with the link and dies when the process stops.

## 4b. Private mode

Order matters: protect the hostname **before** it resolves, so there is never a public window.

1. **Login (once):** `cloudflared tunnel login` — opens a browser; the person picks their domain. Writes
   `~/.cloudflared/cert.pem`.
2. **Create the Access application first.** The person does this in the dashboard (one.dash.cloudflare.com →
   Access → Applications → Add → Self-hosted):
   - Application domain: `<hostname>`
   - Policy: action **Allow**, include **Emails** = the allowed emails
   - Login method: One-time PIN (the default) is fine.

   Wait until they confirm it's saved. If they give you an API token with Access edit rights, you may create it via
   the Cloudflare API instead.
3. **Create the tunnel:** `cloudflared tunnel create <NAME>` — note the tunnel UUID and the credentials file path.
4. **Config** at `~/.cloudflared/config.yml`:

   ```yaml
   tunnel: <UUID>
   credentials-file: <path to UUID.json>
   ingress:
     - hostname: <hostname>
       service: http://127.0.0.1:<PORT>
     - service: http_status:404
   ```

5. **DNS:** `cloudflared tunnel route dns <NAME> <hostname>`
6. **Run:** `cloudflared tunnel run <NAME>`
7. **Verify:** `curl -sI https://<hostname>` must redirect to a `cloudflareaccess.com` login, NOT return the page.
   If it returns 200 with content, stop the tunnel at once and fix the Access application.

Give the person the URL and tell them to log in with an allowed email.

## 5. Keeping it running, stopping it

- Install it as a background service (`cloudflared service install`) only if the person asks for always-on.
- To stop: kill the `cloudflared` and `http.server` processes. Next time reuse the named tunnel
  (`cloudflared tunnel run <NAME>`); no need to recreate it.
- To remove it fully: `cloudflared tunnel delete <NAME>`, then delete the DNS record and the Access application.

## Safety rules

- Never print, copy, commit or upload `cert.pem` or the tunnel credentials JSON.
- Serve only the folder the person named; check it for secrets (`.env`, `*.pem`, `id_*`, `.git`) before serving and
  warn if any are found.
- Never turn off Access or switch a private hostname to public unless the person explicitly asks.
- Report at the end: mode, URL, folder served, port, and how to stop it.
