# Part 2: Reach it from anywhere

Cloudflare Tunnel gives Sure a public HTTPS address without opening a port on your router, and
Cloudflare Access puts a login wall in front of it. Both are free. You need a domain whose DNS
is on Cloudflare, and Zero Trust enabled on the account (the free plan is fine).

Cloudflare has moved tunnels out of Zero Trust into the main dashboard and renamed "Public
Hostname" to "Published application" route. The labels below match Cloudflare's docs as of
November 2026.

## 1. Create the Access application first

Do this before the tunnel route exists, so Sure's login page is never exposed.

1. **Zero Trust** → **Access controls** → **Applications** → **Create new application** →
   **Self-hosted and private**.
2. **Add public hostname**: subdomain `sure`, domain `example.com`, no path.
3. Under **Access policies**, create a policy: action **Allow**, include **Emails** →
   `you@example.com`.
4. Login method: one-time PIN to email (the default) or another identity provider. **Create**.

## 2. Create the tunnel

1. Cloudflare dashboard → **Networking** → **Tunnels** → **Create Tunnel**.
2. Name it `sure` → **Create Tunnel**.
3. Under **Setup Environment**, pick **Debian** and the architecture (`uname -m` in the LXC:
   `x86_64` is 64-bit, `aarch64` is arm64).
4. Run the **Install and Run** commands **inside the Sure LXC**.
5. **Continue** once it connects. The tunnel should show **Healthy**.

Running `cloudflared` inside the Sure container keeps this tunnel independent of anything else
in your homelab. If you already run a shared tunnel for other services, you can route Sure
through it instead; a separate one means homelab tinkering can't take your finances offline.

## 3. Add the route

**Networking** → **Tunnels** → `sure` → **Routes** → **Add route** → **Published
application**:

| Field | Value |
| --- | --- |
| Subdomain | `sure` |
| Domain | `example.com` |
| Path | empty |
| Service URL | `http://localhost:3000` |

**Add route**, then confirm a proxied `sure` record now exists in the domain's DNS records.

## 4. Tell Sure its address

In `/etc/sure/.env`:

```env
APP_DOMAIN=sure.example.com
RAILS_ASSUME_SSL=true
```

Restart. Test from a phone on cellular: `https://sure.example.com` should show the Cloudflare
PIN prompt, then Sure's login.

## 5. Use the public address from now on

With `RAILS_ASSUME_SSL=true`, logging in over `http://<LXC-IP>:3000` may stop working (secure
cookies). More importantly, Sure builds Plaid's webhook and redirect URLs from whatever address
you're browsing on. **Always link bank accounts from `https://sure.example.com`, never the LAN
address**, or Plaid's updates will never arrive.

## The three Access applications

Webhooks from Plaid and calls from Claude's servers can't type a PIN, so later parts add two
more Access applications on the same hostname, each limited to a few paths with a **Bypass**
policy. Cloudflare applies the most specific path match, so these sit alongside the main one.

| Application | Paths | Policy | Added in |
| --- | --- | --- | --- |
| Sure | the whole hostname | Allow: your email | This part |
| Sure – Plaid webhook | `webhooks/plaid` | Bypass: Everyone (Sure verifies Plaid's signature) | [Part 3](03-bank-sync.md#5-let-plaids-webhook-through) |
| Sure – MCP | `mcp`, `.well-known/*`, `register`, `oauth/token` | Bypass: [Anthropic's outbound IP ranges](https://platform.claude.com/docs/en/api/ip-addresses) only | [Part 4](04-claude-mcp.md) |

`oauth/authorize` and `/accounts` are never bypassed. Both open in your own browser, which is
already signed in to Access.

---

Next: [Part 3: Connect your banks](03-bank-sync.md)
