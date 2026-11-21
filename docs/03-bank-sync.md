# Part 3: Connect your banks

Two providers cover nearly everything in the US: Plaid for most banks and cards, and SimpleFIN
for the institutions Plaid won't connect to a personal app (often 401(k) providers). You can
also import CSVs by hand for anything neither one reaches.

## Plaid

Sure has no shared Plaid account. You sign up as a Plaid developer and use your own keys.

### 1. Developer account and Sandbox keys

1. Sign up at <https://dashboard.plaid.com> with your personal email.
2. **Developers** → **Keys**: copy the **client_id** and the **Sandbox** secret.

### 2. Redirect URI

**Developers** → **API** → **Allowed redirect URIs** → **Configure** → add:

```
https://sure.example.com/accounts
```

### 3. Test in Sandbox

In `/etc/sure/.env`:

```env
PLAID_CLIENT_ID=<client_id>
PLAID_SECRET=<sandbox secret>
PLAID_ENV=sandbox
```

Use plain `KEY=value` lines, not the YAML-style colons in Sure's Docker doc. Restart, open Sure
from `https://sure.example.com`, link a Sandbox bank with `user_good` / `pass_good`, and
confirm transactions import. Delete the test bank before going to production.

### 4. Apply for production

There are two paths:

- **Banks without OAuth:** Home → **Unlock real data**. Your real name and phone, the
  statement below, **Additional products** unchecked. Approval is quicker.
- **Banks with OAuth (Chase, Schwab and others):** **Get production access**, the full
  application. Company website blank; industry **Budgeting and financial management tools**;
  app website `https://github.com/we-promise/sure`; under Payments only **Auth** and
  **Balance**; all **Financial Management** products; plan **Pay As You Go**; on the security
  questionnaire, **Other – please see comments** with the statement on every question.
  Individual banks can add months of their own review on top.

The statement that worked:

> This is for personal use only on a self-hosted version of the Sure Finance software. I am
> only using it to manage my finances, sync my bank accounts, track my spending, and create a
> budget.

Pay As You Go bills per linked connection and product. **Read the pricing before you accept.**
Request **Investments** too if you want brokerage or retirement holdings.

Once approved:

```env
PLAID_SECRET=<production secret>
PLAID_ENV=production
```

Restart.

### 5. Let Plaid's webhook through

Plaid can't log in through Access. Create a second Access application for `sure.example.com`
with path `webhooks/plaid` and a policy: action **Bypass**, include **Everyone**.

That endpoint takes no session and rejects any request without a valid `Plaid-Verification`
signature. You don't enter anything in Plaid's dashboard; Sure sends the webhook URL to Plaid
when you link an account. (EU Plaid uses `webhooks/plaid_eu`.)

### 6. Start each link from the right account type

Sure picks the Plaid product from the account type you start the link from, and Plaid hides
any bank that doesn't offer that product:

| Start from | Plaid product requested |
| --- | --- |
| Investment | `investments` |
| Loan | `liabilities` |
| Anything else, including credit card | `transactions` (cards also ask for `liabilities`, optionally) |

So start brokerage and retirement accounts from **Investment**. If a bank seems to be missing
from Plaid's list, this is the first thing to check.

## SimpleFIN (the banks Plaid won't connect)

[SimpleFIN Bridge](https://beta-bridge.simplefin.org) cost $1.50 a month or $15 a year at the
time of writing, paid before you can add the first account. No server or Cloudflare changes
are needed: Sure polls SimpleFIN, and nothing calls in.

1. Sign up for SimpleFIN Bridge and subscribe.
2. In Bridge, add the institution and sign in to it there. SimpleFIN holds that login, not
   Sure.
3. **Generate Setup Token** and copy it. It's **single use**, so generate it right before you
   paste it.
4. In Sure: **Settings** → **Providers** → SimpleFIN → **Add SimpleFIN Connection** → paste →
   **Connect**.
5. Pick a type for each account it finds. A 401(k) is **Investment**, subtype **401(k)** (or
   **Roth 401(k)**). **Complete Setup**.

What to expect:

- Bridge refreshes about once every 24 hours, and you can't force it.
- Each sync reaches back at most 90 days.
- Holdings (positions, quantities, cost basis) come through only for some institutions; the
  balance always does.
- It's read-only, and the access URL Sure receives is stored encrypted (once you've done
  [Part 1, step 3](01-install-and-harden.md#3-set-encryption-keys-before-adding-any-bank)).

---

Next: [Part 4: Connect Claude](04-claude-mcp.md)
