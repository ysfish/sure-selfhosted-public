# Part 6: Working with Claude

With the connector from [Part 4](04-claude-mcp.md), Claude can do most of the cleanup in
[Part 5](05-organizing-your-data.md) for you. It has write access, so the habits below matter
more than the prompts.

## What made the sessions go well

- **One stage at a time, with approval.** Have Claude write the plan first, then run it stage
  by stage and report what changed before moving on. Deleting a category can't be undone; a
  Proxmox snapshot can, so take one before each stage.
- **Preview before apply.** Sure's `preview_rule` tool shows match counts and sample
  transactions, including each sample's excluded flag, without changing anything. Ask for the
  preview every time.
- **Audit from an export, not the API** (below). Paging thousands of transactions through the
  connector is slow, and the connector doesn't show everything.
- **Answer in batches.** Claude can tell a grocery store from a contractor, but not what a
  paper check was for. Expect a list of questions, and answer them in one go.
- **Keep your notes in version control.** Write the plan, the category tree and the rule set
  down somewhere Claude can read next time, so each session starts from what's written down
  instead of from scratch.
- **Keep secrets out of the chat.** Claude never needs your `.env`, encryption keys or API
  keys to work on your data. Make those edits yourself in the container.

## Things the connector doesn't show

- `get_transactions` returns excluded transactions with no excluded flag, so through the API,
  Uncategorized looks much bigger than it is. Count only what the app's Uncategorized view
  shows, or use `preview_rule` or an export to see the flag.
- It can't set the excluded flag; use the `[exclude]` notes marker and its rule.

## Auditing from an export

For a full check, export your data and hand Claude the zip.

1. In Sure, **Settings** → **Exports** → new export, then download the zip.
2. `all.ndjson` holds every record, one JSON object per line:
   - `Transaction` lines carry `excluded`, `category_id`, `kind` and `notes`
   - `Transfer` lines carry both transaction ids and a `status` (`pending` or `confirmed`)
   - `Category`, `Account` and `Rule` lines give you the names to join against
3. Load it into a table and check:
   - live transactions (not excluded, not part of a transfer) by category, looking for income
     in spending categories and the reverse
   - live entries whose names look like transfers or payments (`TRANSFER`, `PAYMENT`, `EPAY`,
     `Zelle`)
   - every confirmed transfer whose two names don't belong together (a paycheck on either
     side is always wrong)
   - the same merchant split across several categories
4. Fix through the connector or the UI, then export again to confirm.

The export contains your whole financial history. Treat the zip like a bank statement and
delete it when you're done.

---

Next: [Part 7: Upkeep and troubleshooting](07-upkeep-and-troubleshooting.md)
