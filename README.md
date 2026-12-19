# RemitBatch

Match customer remittances to open Xero invoices to the cent and stage a Xero batch payment.

## What [RemitBatch](https://remitbatch.com) does

- Forward a customer's remittance email (PDF attached) to your RemitBatch address; every invoice line is read and checked to the cent against open Xero invoices.
- Exact matches are staged as a Xero batch payment; one click posts it, with the source PDF attached to each invoice; nothing posts without approval.
- Short pays, unknown invoices and spoofed payees are held in an Exception Queue, never staged.
- A thank-you receipt goes back in the customer's own email thread on approval (Solo and up).
- Free: 10 matches a month, forwarding included; Solo $49/mo, 150 matches; Practice $149/mo, unlimited across up to 15 Xero orgs.
- Remittance Go charges AUD 149/mo for its email-forwarding plan; RemitClear is quote-only.

## Connect RemitBatch to Claude, ChatGPT, or Gemini via MCP

Every RemitBatch account includes OAuth-authenticated MCP access on the Free tier, so Claude, ChatGPT or Gemini can use it directly.

- **MCP Endpoint:** `https://remitbatch.com/mcp`
- **Agent Setup Guide:** [https://remitbatch.com/agents](https://remitbatch.com/agents)
- **Live Web App:** [https://remitbatch.com](https://remitbatch.com)

## Why we built it this way

Try it on the web, or connect it to your AI assistant, at [remitbatch.com](https://remitbatch.com).
