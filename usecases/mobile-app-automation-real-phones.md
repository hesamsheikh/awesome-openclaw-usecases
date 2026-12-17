# Mobile App Automation on Real Phones

Many consumer and business workflows exist only inside native iOS and Android apps, or return different prices, availability, and UI flows on mobile than on the web. Standard browser tools cannot reach native mobile apps or read their screens.

This use case connects OpenClaw to real iOS and Android phones using [Lusor](https://github.com/lusor-ai/lusor), so your agent can read native app screens as Markdown or JSON, run multi-step mobile tasks, and pause for your approval before sensitive actions like placing an order.

## Pain Point

- **Mobile-only apps**: Delivery, travel, banking, social, and regional apps often lack public APIs or hide features on mobile web.
- **Brittle selectors**: Hardcoded coordinate scripts break when app layouts shift across updates or screen sizes.
- **Credential risk**: Pasting app passwords directly into prompts exposes secrets to model context.

## What It Does

- **Reads mobile screens as structured data**: Extracts native app screens into Markdown, JSON, or screenshots using `lusor_map`, `lusor_scrape`, and `lusor_crawl`.
- **Drives real iOS and Android devices**: Connects to your own iPhone or Android locally with `npx lusor-ai`, or uses cloud-hosted phones over Lusor's remote MCP server.
- **Keeps secrets out of prompts**: Uses workspace Vault references (`slug.field`) so login values type directly onto the phone without entering model context.
- **Pauses for human approval**: Stops before irreversible steps such as checkout or messaging and waits for explicit confirmation.

## Skills You Need

- OpenClaw with MCP support (`openclaw mcp add`)
- [Lusor](https://github.com/lusor-ai/lusor) (`npx lusor-ai` for local devices or hosted MCP at `https://mcp.lusor.ai/mcp`)
- Optional runnable Kits from `lusor-ai/lusor` (`npx skills add lusor-ai/lusor`)

## How to Set It Up

### Option 1: Hosted Remote MCP Server

```bash
openclaw mcp add lusor \
  --url https://mcp.lusor.ai/mcp \
  --transport streamable-http \
  --auth oauth \
  --no-probe
openclaw mcp login lusor
```

Install the Lusor skill and runnable Kits so OpenClaw picks the right tool automatically:

```bash
npx skills add lusor-ai/lusor
```

### Option 2: Local Device CLI (Zero Signup)

Run Lusor against your own iPhone or Android device locally:

```bash
npx lusor-ai
```

## Example Prompts

- "Check my connected phones with `lusor_list_phones`, open the Amazon app, search for Sony WH-1000XM5, and return the Buy Box price, rating, and top three seller offers as JSON."
- "Search the Airbnb mobile app for stays in Lisbon for 2 guests next month under $160 per night, separating per-night rates from total stay prices. Do not tap Reserve."
- "Run a checkout smoke test on our staging mobile app from sign-in through Checkout Overview and stop before placing the order."

## Related Links

- [Lusor GitHub Repository](https://github.com/lusor-ai/lusor)
- [OpenClaw Integration Guide](https://lusor.ai/integrations/openclaw)
- [Lusor Documentation](https://docs.lusor.ai)
