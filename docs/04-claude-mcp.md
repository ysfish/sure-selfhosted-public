# Part 4: Connect Claude

Sure has a built-in MCP server at `/mcp`, with OAuth discovery and dynamic client
registration, so Claude can connect with no extra `.env` settings. Claude can then search
transactions, preview and apply rules, pair transfers, and edit categories, tags and notes.

**It has the same write access your Sure account has**, including rules, transactions,
categories, budgets and goals. Part 6 covers how to work with that safely.

## 1. Let Claude's servers past the login wall

Connector requests come from Anthropic's servers, which can't pass the email PIN. Add a third
Access application for `sure.example.com` with these paths:

| Path | Purpose |
| --- | --- |
| `mcp` | The MCP endpoint |
| `.well-known/*` | OAuth discovery documents |
| `register` | Dynamic client registration |
| `oauth/token` | Token exchange and refresh |

Policy: action **Bypass**, include **IP ranges** `160.79.104.0/21` and `153.61.208.0/20`.
These are Anthropic's published outbound ranges as of November 2026; check
<https://platform.claude.com/docs/en/api/ip-addresses> for changes.

Leave `oauth/authorize` out. That page opens in your own browser, behind your normal Allow
policy, and it's where you sign in to Sure with your password and MFA to approve the
connection.

## 2. Add the connector

1. In Claude, add a custom connector with the URL `https://sure.example.com/mcp`.
2. Approve it in the Sure sign-in that opens.

## Notes

- Anthropic's IP ranges are shared by every Claude user, so the IP limit only narrows who can
  knock. Sure's OAuth token is the real gate.
- If the connection fails, Cloudflare's Access logs show which path was blocked.
- To cut Claude off, remove the connector in Claude, or revoke it from Sure's settings, or
  delete the MCP Access application.

---

Next: [Part 5: Organize your data](05-organizing-your-data.md)
