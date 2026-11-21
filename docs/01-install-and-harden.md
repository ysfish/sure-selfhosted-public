# Part 1: Install and harden Sure

On Proxmox, the [community script](https://community-scripts.org/scripts/sure) builds a Debian
LXC with Sure, PostgreSQL and Redis. Everything below happens inside that container unless
noted.

## Reference facts

| Item | Value |
| --- | --- |
| Port | `3000` (the script prints `http://<LXC-IP>:3000`) |
| Environment file | `/etc/sure/.env` |
| App directory | `/opt/sure` |
| Services | `sure` (web) and `sure-worker` (Sidekiq). Restart both after any `.env` change. |
| Database and cache | PostgreSQL (`sure_production`, user `sure_user`) and Redis, both in the LXC |
| LXC defaults | Debian 13, 2 vCPU, 2 GB RAM, 6 GB disk, unprivileged |

Restart and check, used throughout this guide:

```bash
systemctl restart sure sure-worker
systemctl status sure sure-worker --no-pager
journalctl -u sure -n 50 --no-pager
```

Back up the environment file before every edit:

```bash
cp -a /etc/sure/.env /etc/sure/.env.bak-$(date +%F-%H%M)
```

## 1. Install

1. On the Proxmox host shell, run the install command from
   <https://community-scripts.org/scripts/sure> and take the defaults. The script installs
   the latest stable Sure release.
2. Open `http://<LXC-IP>:3000` and create your account.
3. **Take a Proxmox snapshot now**, and again before every step that edits `.env`.

## 2. Turn off feedback reporting

In `/etc/sure/.env`:

```env
POSTHOG_FEEDBACK_ENABLED=false
```

Leave `POSTHOG_KEY` and `POSTHOG_HOST` blank (operator analytics, off by default). Leave
`RAILS_FORCE_SSL=false`; Cloudflare handles HTTPS. Restart.

## 3. Set encryption keys (before adding any bank)

At v0.7.6, Sure only encrypts sensitive columns (emails, MFA secrets, bank tokens) when three
`ACTIVE_RECORD_ENCRYPTION_*` variables are set explicitly. Sure's online docs say the keys are
derived from `SECRET_KEY_BASE`, but the v0.7.6 code doesn't do that for these columns. If you
see an "Encryption keys missing" banner, it's telling the truth.

> **Login breaks between steps 4 and 5.** Sure looks you up by your encrypted email, so once
> the keys are active, your existing plain-text email row no longer matches and login reports
> a wrong password. Your password is fine. Run the backfill (step 5) straight after the
> restart.

1. Snapshot the LXC.
2. Generate three values (run it three times):

   ```bash
   openssl rand -hex 32
   ```

3. Add them to `/etc/sure/.env`:

   ```env
   ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY=<value 1>
   ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY=<value 2>
   ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT=<value 3>
   # Temporary: keeps existing plain-text rows readable until the backfill is done
   ACTIVE_RECORD_ENCRYPTION_SUPPORT_UNENCRYPTED_DATA=true
   ```

4. Restart.
5. Backfill the existing rows. The task is a dry run unless you pass `DRY_RUN=false`:

   ```bash
   RUN="systemd-run --pty --wait --collect -p EnvironmentFile=/etc/sure/.env -p WorkingDirectory=/opt/sure -E RAILS_ENV=production -E BUNDLE_DEPLOYMENT=1 -E BUNDLE_WITHOUT=development -E PATH=/root/.rbenv/shims:/root/.rbenv/bin:/usr/bin:/usr/local/bin:/sbin:/bin"

   # Preview
   $RUN /opt/sure/bin/rails security:backfill_encryption

   # Rewrite
   $RUN -E DRY_RUN=false /opt/sure/bin/rails security:backfill_encryption
   ```

   The output ends with a JSON line. Look for `"ok":true`, `users` with `"updated":1`, and
   `"failed_count":0` everywhere.

6. Log in.
7. Remove the `ACTIVE_RECORD_ENCRYPTION_SUPPORT_UNENCRYPTED_DATA` line, restart, log in again,
   and confirm the banner is gone.

**Backing out** works only before step 5 has run: comment out the four lines and restart. Once
the backfill has run, never remove the keys; your data is encrypted with them.

**Put the three keys in your password manager.** If they're lost or changed, the encrypted
data (including your email login) can't be read. Never change `SECRET_KEY_BASE` either.

## 4. Turn on MFA and close sign-ups

1. Turn on MFA for your Sure user.
2. The script leaves registration open. Close it:

   ```env
   ONBOARDING_STATE=closed
   ```

   Restart. The same setting is on Sure's self-hosting settings page. Once you change it
   there, the saved value wins and the `.env` line only acts as a default.

| State | What it allows |
| --- | --- |
| `open` | Anyone can register, and each gets their own household on your server |
| `invite_only` | Only invitation links work |
| `closed` | Nothing, not even invitations |

To add a partner or other household member later, see
[Part 7](07-upkeep-and-troubleshooting.md#adding-a-household-member).

## 5. App email (optional but useful)

Sure sends password resets and invitations over SMTP. [Resend](https://resend.com)'s free
tier is plenty.

1. In Resend, add and verify a sending subdomain, for example `mail.example.com`. Add the DNS
   records Resend shows to your Cloudflare DNS.
2. Create a sending-only API key.
3. Add to `/etc/sure/.env`:

   ```env
   SMTP_ADDRESS=smtp.resend.com
   SMTP_PORT=465
   SMTP_USERNAME=resend
   SMTP_PASSWORD=<Resend API key>
   SMTP_TLS_ENABLED=true
   EMAIL_SENDER=sure@mail.example.com
   ```

4. Restart, then test with a password reset.

The `SMTP_*` and `EMAIL_SENDER` names come from Sure's `.env.example`; the host and username
are Resend's standard SMTP values. Any other SMTP provider works the same way.

---

Next: [Part 2: Reach it from anywhere](02-remote-access.md)
