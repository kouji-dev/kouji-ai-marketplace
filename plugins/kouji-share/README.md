# kouji-share

Open a project's local docs or design folder from anywhere — your phone included — without a server, open ports or
a paid plan. The `share-static` skill serves the folder on localhost and puts a Cloudflare Tunnel in front of it:

- **quick** — a temporary `*.trycloudflare.com` link, no account needed; public to anyone with the link.
- **private** — a permanent `https://<sub>.<your-domain>` behind Cloudflare Access, open only to the emails you
  allow. Free on Cloudflare's Zero Trust Free plan; needs a domain on Cloudflare.

## Install

```
/plugin marketplace add kouji-dev/kouji-ai-marketplace
/plugin install kouji-share@kouji
```

Then ask Claude to "share my design folder" or run `/kouji-share:share-static`.
