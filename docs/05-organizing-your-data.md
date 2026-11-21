# Part 5: Organize your data

Bank sync gets the transactions in; making the charts trustworthy is the bigger job. The
biggest problem is **double counting**: a card payment out of checking and the payment credit
on the card both count as income and spending, unless Sure knows they're one transfer. Expect
your first reports to be inflated on both sides until that's fixed.

I did the cleanup with Claude through the connector, in stages, approving each one. You can do
all of it by hand in the UI too; it just takes longer.

## How Sure behaves

These were checked in the `v0.7.6-hotfix.1` source. Most of the surprises come from here.

**Rules**

- Rules run top to bottom. Once a rule sets a field on a transaction, rules further down leave
  that field alone ("top rule wins"). So specific rules go above broad ones.
- A rule set to **Stop processing** hides the transactions it matched from every rule below
  it.
- New rules go to the bottom, and applying a rule also runs the active rules above it.
- Editing a rule switches it off until you apply it again.
- Tag actions add tags and never remove them, so tag rules can overlap safely.
- The built-in **Category classifier** only fills blank categories and doesn't block later
  rules. Keep it at the bottom. It learns from your existing categories, so it repeats
  whatever mistakes are already there.
- **Never use the "set as transfer or payment" rule action on linked accounts.** It always
  creates a new counterpart entry in the target account, which duplicates the payment, instead
  of pairing the entry that's already there.

**Locks and exclusions**

- Anything you set by hand is locked, **including the Exclude toggle**. Rules skip locked
  values unless you apply them with "override locked".
- An excluded transaction can't be matched as a transfer. If one side of a pair is excluded,
  exclude the other side too; the net effect is the same.
- The MCP `update_transaction` tool can set category, notes, tags, name and merchant, but not
  the excluded flag, and the UI's bulk edit can't either. That's why the `[exclude]` notes
  marker below exists.
- "One-time" is a native transaction kind (a toggle in the transaction detail) that keeps a
  big one-off out of budget analytics.

**Transfers**

- Auto-matched transfers start as **pending** and keep counting as income and spending until
  you confirm them.
- Auto-match pairs on amount and date alone, so many suggestions are nonsense (a paycheck
  paired with an insurance bill of the same amount).
- Unmatching a transfer immediately triggers new suggestions for both freed sides.
- Rejected pairs are never suggested again.
- Transfers into investment or crypto-type accounts are reported as **Invested**, separately
  from spending. Sure finds the **Investment Contributions** category by its exact name and
  recreates it if it's missing, so keep that category, unrenamed, at the top level.
- Linked accounts compute balance history backward from the current balance, so don't create
  counterpart entries in them; exclude instead.

**Categories**

- Two levels (parent › subcategory) is the limit. A transaction can also sit on a parent when
  no subcategory fits.
- Deleting a category leaves its transactions uncategorized and removes its budget lines.
  Renaming or moving one keeps its history and budgets.

## A category tree that works

This is the tree I ended up with. Adjust it to your life; the structure matters more than the
names.

| Parent | Subcategories |
| --- | --- |
| Income | Paychecks · Interest & Dividends · Reimbursements · Other Income |
| Food | Groceries · Dining Out · Coffee & Treats |
| Home | Utilities · Repairs & Improvements · Furniture & Decor |
| Auto & Transport | Gas · Car Payment · Maintenance · Registration & Fees · Parking & Rides |
| Shopping | Amazon · Household · Clothing · General |
| Technology | Software & AI · Hosting & Domains · Hardware |
| Entertainment | Streaming & Media · Events & Outings · Hobbies · Outdoors & Fitness |
| Travel | Lodging · Flights · Getting Around |
| Giving | Charity · Gifts |
| Financial | Insurance · Fees · Loan Payments |
| Taxes | Property Tax · Income Tax · Tax Prep |
| Cash & Untracked | Cash Withdrawals · Untracked Cards |
| Pets, Healthcare, Personal Care | (none) |
| Investment Contributions | (none). Keep this name exactly: see above. |

A few placement calls worth making up front:

- **Warehouse clubs** put every charge under the same descriptor, so pharmacy or gas there
  can't be split by rule. Put the store in Groceries and fix the odd charge by hand; the lock
  keeps it fixed.
- **Big-box stores** (Walmart, Target, dollar stores) fit better in Shopping › Household than
  Groceries, unless that's where you really do your grocery shopping.
- **Trips:** hotels go to Lodging, meals to Dining Out, cabs and parking to their categories,
  and a trip tag ties them together. Gas, groceries and shopping on a trip keep their usual
  categories and just get the tag.

## Tags

| Tag | How it's applied |
| --- | --- |
| Subscription | By one rule. Add merchants to that rule as your subscriptions change. |
| `Trip: <place> <year>` | One tag per trip, by hand or by Claude. Gives a trip total across categories. |
| Work Expense | By hand, on licenses, training, work clothing. Pull them up together at tax time. |
| Reimbursable | By hand, on purchases that get paid back. |

## Things that never pair, and what to do

Some money movements have only one side in Sure:

- buys and sells inside a crypto exchange (cash ↔ coin, both in the same account)
- funding to or from a crypto exchange you don't link
- an IRA funded from an account Sure doesn't see
- payments from before an account's history starts
- pre-tax 401(k) contributions, which never pass through your cash accounts
- dividends, reinvestments and journal entries inside a brokerage account
- loan proceeds and loan repayments, when the loan paid for something you're already counting

Exclude them, both sides if both exist, so they don't count as income or spending. The
balances still show up in net worth.

**The `[exclude]` notes marker.** Write the reason first and the marker last in the
transaction's notes, for example `Roth contribution, funding account not tracked [exclude]`.
One rule, "notes contain `[exclude]` → Exclude", does the excluding on the next sync (or apply
it now, with override if the entry's Exclude toggle was ever clicked by hand). It works
through Claude, survives re-syncs, and the note explains itself the next time you audit.

**A cash gift toward a purchase** goes in Other Income with a note, so it offsets the purchase
it funded.

**Payments to cards you don't track in Sure** go in Cash & Untracked › Untracked Cards. The
card's purchases are invisible, so the payment is the best stand-in for that spending.

## A starter rule set

Order matters, top to bottom. "Name" means the transaction name contains the text,
case-insensitive. Match patterns to what your own banks actually print; these are common ones.

**Exclusions and money movement (top)**

| Rule | Matches when | Sets |
| --- | --- | --- |
| Crypto exchange internal | The exchange's cash account; names for its buys and sells | Exclude |
| Exchange funding | Checking; the exchange's funding descriptor (but not its card payments, if it has a card) | Exclude |
| Brokerage internal | Brokerage accounts; name `DIVIDEND`, `REINVEST`, `JOURNALED` or `FOREIGN TAX` | Exclude |
| 401(k) contributions | The 401(k) account; name `Contributions` | Exclude |
| Bank account verification | Name `ACCTVERIFY` | Exclude |
| Exclude anything noted [exclude] | Notes contain `[exclude]` | Exclude |
| Untracked card payments | Expense; the payment descriptors for those cards | Cash & Untracked › Untracked Cards |
| Cash withdrawals | Expense; name `ATM` or starts `EFT`; name not `REBATE` or `EFTPS` | Cash & Untracked › Cash Withdrawals |

**Income**

| Rule | Matches when | Sets |
| --- | --- | --- |
| Paychecks | Income; name `PAYROLL`, `DIR DEP`, or your mobile-deposit descriptor if you're paid by check | Income › Paychecks |
| Interest | Income; name `INTEREST PAID`, `Interest payout` or `Interest Payment` | Income › Interest & Dividends |
| Dividends | Name `DIVIDEND RECEIVED` | Income › Interest & Dividends |

**Specific merchants (middle).** One rule per subcategory, listing that subcategory's
merchants: Car Payment (your lender), Maintenance, Registration & Fees (your state's motor
vehicle office), Flights, Software & AI, Hosting & Domains, Streaming & Media, Utilities,
Insurance, Pets, Personal Care, Tax Prep, and so on. When you meet a new merchant, add it to
the existing rule instead of creating an overlapping one.

**Broad patterns (bottom)**

| Rule | Matches when | Sets |
| --- | --- | --- |
| Gas | Expense; the gas brands in your area | Auto & Transport › Gas |
| Coffee & Treats | Expense; name `COFFEE`, `STARBUCKS`, `DUNKIN`, `BAKERY` | Food › Coffee & Treats |
| Dining Out | Expense; name not `COFFEE`; name `TST*` (Toast restaurants), `RESTAURANT`, `PIZZA`, `SUSHI`, `BBQ`, plus chain merchants | Food › Dining Out |
| Lodging | Name `HOTEL`, `AIRBNB` | Travel › Lodging |
| Groceries | Your grocery stores; name not `FUEL` | Food › Groceries |
| Household | Walmart, Target, dollar stores | Shopping › Household |
| Amazon | Amazon; name not `AMAZON DIGI` (digital purchases go to Streaming & Media) | Shopping › Amazon |

**Tags and system rules (last)**

| Rule | Sets |
| --- | --- |
| Subscription tag | Tag Subscription on your subscription merchants |
| Merchant matcher | Fills missing merchants from similar transactions |
| Category classifier | Fills whatever is still blank |

## The order that worked

1. **Snapshot** the LXC, and write down the current income and spending totals.
2. **Fix transfers first.** Confirm the right pending auto-matches, reject the wrong ones, and
   pair the rest. A pair is right when the amounts match, the directions are opposite, the
   dates are within a few days, and the names belong together (a card payment out of checking
   with a payment credit on that card). Then check the *confirmed* pairs too: older matches
   confirmed without a close look can be wrong, and a paycheck on either side is always wrong.
   Turn off any old rules that categorize card payments or transfers.
3. **Build the category tree.** Rename and move existing categories rather than deleting them,
   so history and budgets carry over.
4. **Create the tags.**
5. **Write the rules**, specific first and broad last. Preview each one before applying it.
6. **Manual pass:** what no rule can know (paper checks, gifts, loans, trips, one-off
   exclusions).
7. **Delete the retired categories.** Whatever is still in them becomes uncategorized, so this
   goes last.
8. **Verify** against step 1, and again after the next couple of syncs.
9. **Fix the budgets.** Card payments are now transfers, so a budget line like "Credit Card
   Payments" disappears and that money shows up in the real spending categories. Spread the
   old amount across them.

---

Next: [Part 6: Working with Claude](06-working-with-claude.md)
