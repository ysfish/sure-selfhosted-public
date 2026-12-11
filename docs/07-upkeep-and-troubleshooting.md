# Part 7: Upkeep and troubleshooting

## Routine upkeep

- **After syncs:** confirm the right pending transfer matches and reject the nonsense ones.
  Reject any suggestion that pairs a paycheck, a Zelle payment or a store purchase with a
  transfer.
- **New merchants:** add them to an existing rule rather than creating overlapping rules.
- **Updates:** snapshot first, then run `update` inside the LXC (or re-run the community
  script). It deploys the latest stable release, keeps `/opt/sure/storage`, and leaves
  `/etc/sure/.env` alone. Re-check [Part 5's behavior notes](05-organizing-your-data.md#how-sure-behaves)
  after major upgrades.
- **Backups:** Proxmox scheduled backups of the LXC. Keep a copy of `/etc/sure/.env`
  somewhere safe and separate: it holds `SECRET_KEY_BASE`, the encryption keys, the database
  password, and the Plaid, SimpleFIN and SMTP credentials. Without the keys, a restored
  database can't be read.
- **Never commit `.env`** to a repo, and keep your domain and account names out of anything
  you share.
- **Old aggregators:** once an account is syncing in Sure, unlink it from any other finance
  app you no longer use, so fewer services hold your bank logins.

## Adding a household member

Don't set onboarding to `open`: someone who registers themselves gets a separate household.

1. Set the onboarding state to `invite_only`.
2. Send an invitation from Sure's household members settings.
3. They register through the link and land in your household.
4. Set the state back to `closed`.
5. Add their email to the main Access application's Allow policy.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Encryption keys missing" banner | The three keys aren't set | [Part 1, step 3](01-install-and-harden.md#3-set-encryption-keys-before-adding-any-bank) |
| "Wrong password" right after adding encryption keys | Login looks up your email in encrypted form; your row is still plain text | Run the encryption backfill immediately |
| Plaid "Products not supported" | The link asked for a product the bank doesn't offer | Start from the matching account type ([Part 3](03-bank-sync.md#6-start-each-link-from-the-right-account-type)) |
| Plaid "doesn't support connections between \<bank\> and Sure Finances" | The bank lacks the product, or your Plaid account isn't approved for it | Check your approved products in Plaid's dashboard; otherwise use SimpleFIN |
| A bank doesn't appear in Plaid's list | Same cause: the account type you started from | Start investment accounts from Investment; otherwise try SimpleFIN |
| Plaid link works, but syncs never update | The webhook is blocked by Access, or the account was linked from the LAN address | Add the webhook Bypass application; relink from the public hostname |
| Claude's connector can't connect | An MCP path is blocked by Access | Check the MCP Access application's paths and IP ranges, and the Access logs |
| Invitation link rejected | Onboarding is `closed` | Switch to `invite_only` while inviting |
| SimpleFIN manual sync does nothing | The data is less than 24 hours old | Wait for Bridge's daily refresh |
| Nonsense transfer suggestions | Auto-match pairs on amount and date alone, and fires again right after you unmatch anything | Reject them; rejected pairs aren't suggested again |
| Some *confirmed* transfers are wrong | Older matches confirmed without a close look | Audit confirmed pairs from an export ([Part 6](06-working-with-claude.md#auditing-from-an-export)) |
| A rule ran but changed nothing | The values were set by hand, so they're locked | Apply with "override locked", knowing it overwrites hand fixes in that rule's scope |
| Duplicate payments appeared after a rule ran | The rule used "set as transfer or payment" on a linked account | Delete the created entries, remove that action, and pair the existing entries instead |
| A card payment's "last 4" digits look like several different cards | Some banks print a confirmation number there | Check whether the matching card shows a payment that day |
| Uncategorized looks huge through the API | The API list includes excluded transactions | Count only what the app's Uncategorized view shows |
| Bitcoin shows as "Grayscale Bitcoin Mini Trust ETF" in holdings | The provider sends ticker `BTC`, which Sure resolves to the ETF that trades under that symbol | Values are right while the provider supplies the price; if a crypto value ever drops to roughly the ETF's share price, this is why |
| Bank deposits to a Plaid-linked crypto exchange never pair as transfers | Some exchanges (Coinbase, for one) don't report incoming cash deposits through Plaid, and history only starts at the link date | Categorize the bank side with a rule (e.g. Investment Contributions) instead of pairing it by hand |
| Exchange interest and rewards don't count as income | They arrive as investment cash movements, which reports skip even when categorized | Categorize them anyway; the amounts are usually small |

## Sources

- Sure: <https://github.com/we-promise/sure> (checked at `v0.7.6-hotfix.1`: `config/routes.rb`,
  `app/models/provider/plaid.rb`, `app/models/provider/simplefin.rb`,
  `lib/tasks/security_backfill.rake`, `app/models/rule/`, `app/models/family/`,
  `docs/hosting/plaid.md`, `docs/hosting/mcp.md`, `.env.example`)
- Sure docs: [Plaid](https://www.mintlify.com/we-promise/sure/integrations/plaid),
  [SimpleFIN](https://www.mintlify.com/we-promise/sure/integrations/simplefin),
  [encryption after first boot](https://github.com/we-promise/docs/blob/main/self-hosting.mdx)
- Proxmox community script: <https://community-scripts.org/scripts/sure>,
  <https://github.com/community-scripts/ProxmoxVE>
- Cloudflare: [Tunnel get started](https://developers.cloudflare.com/tunnel/get-started/),
  [self-hosted public application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
- Plaid: [dashboard](https://dashboard.plaid.com),
  [Link troubleshooting](https://plaid.com/docs/link/troubleshooting/)
- SimpleFIN: [Bridge](https://beta-bridge.simplefin.org),
  [Actual Budget's SimpleFIN guide](https://actualbudget.org/docs/advanced/bank-sync/simplefin/)
  (pricing and setup tokens)
- Resend: <https://resend.com> (check its SMTP settings page for the current host and port)
- Anthropic: [IP addresses](https://platform.claude.com/docs/en/api/ip-addresses)
