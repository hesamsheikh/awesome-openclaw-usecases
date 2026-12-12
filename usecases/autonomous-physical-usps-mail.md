# Autonomous Physical USPS Mail & Certified Letters via Chat

Most AI agents stop at the edge of the screen. When you need to send a USPS Certified Mail dispute letter, a landlord notice, a thank-you photo postcard, or a hyper-personalized direct-mail drop to newly funded prospects, you still end up finding a printer, buying stamps, and standing in line at the post office.

This use case connects OpenClaw directly to the USPS physical print-and-mail network over Streamable HTTP MCP, letting your agent verify addresses, generate 300 DPI PDF proofs, settle postage (via Stripe Link, a $5 voucher, or HTTP x402 Base Mainnet USDC), and track USPS delivery milestones automatically.

## What You Can Do

- Draft and mail 8.5" x 11" USPS First-Class or Certified Mail letters (with Electronic Return Receipt and a signed Delivery Evidence Vault)
- Design and ship 4" x 6" or 6" x 9" full-bleed photo postcards directly from chat
- Run neighborhood USPS Every Door Direct Mail (EDDM) carrier-route lookups by ZIP code and Census income filters without buying a mailing list
- Attach unique QR landing pages to outbound ABM postcards and trigger follow-ups the moment a recipient scans their card

## Skills & MCP Server You Need

- [mcpmails-physical](https://github.com/FlicLabs/mcpmails-mcp/tree/main/skills/mcpmails-physical) (`npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-physical`)
- [mcpmails-hyper-abm](https://github.com/FlicLabs/mcpmails-mcp/tree/main/skills/mcpmails-hyper-abm) (`npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-hyper-abm`)
- Remote Streamable HTTP MCP server: `https://mcpmails.com/mcp` ([Official MCP Registry: `com.mcpmails/mcpmails`](https://glama.ai/mcp/connectors/com.mcpmails/mcpmails))

## How to Set It Up

1. Install the skill:
   ```bash
   npx skills add FlicLabs/mcpmails-mcp --skill mcpmails-physical
   ```
2. Add the remote MCP server (`https://mcpmails.com/mcp`) to your OpenClaw MCP config (zero auth required for quotes, USPS route lookup, and $5 agent voucher dispatch).
3. Ask your agent: `"Estimate postage and proof a 6x9 postcard to 1600 Pennsylvania Ave NW, Washington, DC 20500, then give me the checkout link or x402 quote."`
