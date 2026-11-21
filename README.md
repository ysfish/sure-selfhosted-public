# Self-hosting Sure Finance

A walkthrough for running [Sure](https://github.com/we-promise/sure), a free, open-source
personal finance app (a community fork of Maybe Finance), on your own home server: reachable
from anywhere without opening a port, syncing your banks automatically, and with Claude able
to read and organize the data for you.

Budget an afternoon for the server side and a few evenings for cleaning up categories.
Running costs are close to zero: a domain you probably already have, plus about $15 a year if
you need SimpleFIN for a bank Plaid won't connect.

> Written against Sure `v0.7.6-hotfix.1` and the Cloudflare, Plaid and SimpleFIN dashboards as
> of November 2026. Dashboards get redesigned and Sure moves quickly, so check labels and
> settings against the linked docs if something doesn't match.

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.png">
  <img src="images/architecture-light.png" alt="Architecture: you, Plaid webhooks and Claude reach Cloudflare Access, which passes them through Cloudflare Tunnel to cloudflared inside the Sure LXC on your Proxmox server; Sure stores data in PostgreSQL and Redis and polls Plaid and SimpleFIN for bank data.">
</picture>

You, Plaid's webhooks and Claude all arrive through Cloudflare Access, each through its own
door. The tunnel carries them home over a link the server opens itself, so your router stays
closed.

## The guide

| Part | What it covers |
| --- | --- |
| [1. Install and harden](docs/01-install-and-harden.md) | The Proxmox LXC, encryption keys (do this before adding a bank), MFA, closing sign-ups, app email |
| [2. Reach it from anywhere](docs/02-remote-access.md) | Cloudflare Access and Tunnel, and the three Access applications |
| [3. Connect your banks](docs/03-bank-sync.md) | Plaid with your own developer keys, SimpleFIN for the rest |
| [4. Connect Claude](docs/04-claude-mcp.md) | Sure's built-in MCP server, and keeping it locked down |
| [5. Organize your data](docs/05-organizing-your-data.md) | Transfers, a category tree, tags, rules, and the things that never pair |
| [6. Working with Claude](docs/06-working-with-claude.md) | How to run a cleanup with Claude safely, and auditing from an export |
| [7. Upkeep and troubleshooting](docs/07-upkeep-and-troubleshooting.md) | Updates, backups, adding a household member, and the gotchas |

A template for the settings you'll add to Sure's environment file is in
[examples/sure.env.example](examples/sure.env.example).

## The decisions

Every fork in the road, with what I picked. None of these picks are the only right answer;
what mostly changes is how much effort or money each option costs you.

| Decision | Options | My pick | Why |
| --- | --- | --- | --- |
| Where Sure runs | Proxmox LXC via the community script · Docker Compose on any Linux box, NAS or Unraid · a cheap VPS · a managed host | Proxmox LXC | One command, and Proxmox snapshots make every risky step reversible |
| Reaching it away from home | LAN only · Tailscale or another VPN · Cloudflare Tunnel + Access · port-forward with a reverse proxy | Cloudflare Tunnel + Access | No open ports, real HTTPS, and Plaid webhooks and Claude need a public URL anyway |
| Access login method | Email one-time PIN · Google or GitHub sign-in · another identity provider | Email PIN | No dependency on a big-tech account |
| Encryption of sensitive fields | Leave off · set the three keys explicitly | Set the keys | Otherwise bank tokens and emails sit in plain text |
| Sign-ups | Open · invite-only · closed | Closed (invite-only briefly to add a household member) | Open lets anyone create a household on your server |
| App email | None · any SMTP provider · Resend free tier | Resend free tier, on a mail subdomain | Free, and password resets and invites work |
| Bank sync | Manual CSV import · SimpleFIN only · Plaid with your own developer keys · both | Plaid for most banks, SimpleFIN for the ones Plaid refuses | Plaid covers most US banks; SimpleFIN fills the gaps. Read Plaid's Pay As You Go pricing first |
| Plaid production path | Quick "Unlock real data" (no OAuth banks) · full production application (OAuth banks such as Chase) | Full application, Pay As You Go | Some banks only connect over OAuth |
| Claude access | None · MCP connector with an IP-limited bypass · MCP with no IP limit | MCP, limited to Anthropic's IP ranges | Claude can audit and fix data; the IP limit plus Sure's OAuth keeps it tight |
| Category structure | Sure's defaults · flat custom list · two-level parent › subcategory | Two-level, about 16 parents | Readable charts with drill-down |
| 401(k) contributions | Count as income · exclude | Exclude | Income = take-home pay, so cash flow matches the bank. The 401(k) still shows in net worth |
| Dividends | Separate category · combined with interest · exclude | Combined "Interest & Dividends" | Simple; brokerage dividends stay excluded because they never leave the account |
| Crypto buys inside an exchange | Count as spending · count as Invested · exclude | Exclude, show in net worth only | The buys have no counterpart Sure can pair them with |
| Subscriptions | A category · a tag | A tag | A subscription is still Streaming or Software; the tag lets you total them across categories |
| Trips | One Travel category · subcategories + a tag per trip | Lodging/Flights/Getting Around + `Trip: <place> <year>` tags | Meals stay in Dining Out, and the tag still gives a trip total |
| Work-related costs | A category · a tag | A Work Expense tag | Easy to pull up at tax time without distorting categories |
| Payments to cards that aren't in Sure | Exclude · a spending category | "Untracked Cards" category | The card's purchases are invisible, so the payment is the best proxy for that spending |
| Big loan-funded purchases | Count the loan as income · exclude the loan and its repayments | Exclude both | The purchase itself counts once, as spending |
| One-off exclusions | Click Exclude in the UI · a notes marker plus a rule | `[exclude]` in the notes | Works through Claude, documents why, and survives re-syncs |

## Placeholders

| Placeholder | Meaning |
| --- | --- |
| `example.com` | Your domain, with DNS on Cloudflare |
| `sure.example.com` | The public hostname for Sure |
| `<LXC-IP>` | The Sure container's LAN address |
| `you@example.com` | Your email (the Access allow list) |

## Before you start

- This is a record of one working setup, not security or financial advice. You're putting
  bank access on a server you run; read each step and understand it before you do it.
- Sure is a volunteer community project and isn't affiliated with this guide. Report bugs in
  Sure to [its repo](https://github.com/we-promise/sure).
- Never commit Sure's `.env` file anywhere. It holds the encryption keys and every API secret.

## License

This guide is licensed under [Creative Commons Attribution 4.0 International](LICENSE)
(CC BY 4.0). You're free to share and adapt it, including commercially, as long as you give
credit and link back here. Sure itself is licensed separately by its project.
