# Deterministic Ziwei Doushu & Yangzhai 64-Hexagram Assistant

Eliminate LLM hallucinations in traditional Chinese lunisolar calendar conversion, Ziwei Doushu (Purple Star Astrology) 3-layer chart computation, and Yangzhai 64-hexagram lookup by delegating every deterministic calculation to a local TypeScript CLI / STDIO MCP server.

## Pain Point

When you ask an LLM to calculate a Ziwei Doushu natal chart or multi-year transit chart purely from text memory, it almost always fails on five deterministic rules:

1. **Wrong year boundary**: applying Bazi's solar-term Lichun boundary instead of Lunar New Year (`正月初一`), corrupting the year stem/branch and natal Four Transformations for January/February births.
2. **Early vs. Late Zi hour confusion**: mixing up `00:00–00:59` (early Zi, `timeIndex=0`) and `23:00–23:59` (late Zi, `timeIndex=12`).
3. **1986–1991 China Daylight Saving Time**: missing official summer DST windows in mainland China, shifting the birth chart by one palace.
4. **Inconsistent star brightness**: omitting classical brightness calibrations from *Ziwei Doushu Quanshu*.
5. **Missing 3-layer overlap**: reading only the natal layer instead of overlaying natal × decade (`大限`) × annual (`流年`) palaces and transformation hotspots.

## What It Does

By installing the MIT-licensed `tianji-ziwei-skill` (Agent Skill + zero-dependency STDIO MCP server), OpenClaw runs deterministic local calculations first and only uses the LLM for structured interpretation:

- **`ziwei_chart`**: computes a lossless 3-layer overlapping chart JSON (natal × decade × annual) with explicit `calendarWarnings` (including 1986–1991 China DST detection), empty-palace borrowing, and `overlapHotspots`.
- **`yangzhai_hexagram`**: maps a household role (outer trigram) and bedroom/room direction (inner trigram) into the 8×8=64 hexagrams with positional status and Ziwei palace cross-reference.

## Skills Needed

- **[xuejinwei97/tianji-ziwei-skill](https://github.com/xuejinwei97/tianji-ziwei-skill)** (MIT License, v1.1.0 — Agent Skill + CLI + zero-dependency STDIO MCP server)

Install the skill:

```bash
npx skills add xuejinwei97/tianji-ziwei-skill
```

Or connect via STDIO MCP (`tianji-ziwei-mcp`):

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "command": "npx",
      "args": ["-y", "-p", "github:xuejinwei97/tianji-ziwei-skill", "tianji-ziwei-mcp"]
    }
  }
}
```

## Prompts

```text
Use tianji-ziwei to compute the 3-layer Ziwei Doushu chart for solar birth date 1990-05-15, Yin hour (timeIndex=2), male, for annual transits 2026 and 2027. Check calendarWarnings for 1990 China DST first, then summarize the key natal × decade × annual overlapHotspots concisely.
```

```text
Use the yangzhai_hexagram tool to check the hexagram and positional status for family role "二女" (second daughter) living in direction "正南" (due south), and explain the spatial cross-reference.
```

## Related Links

- **GitHub Repository (MIT)**: https://github.com/xuejinwei97/tianji-ziwei-skill
- **Free Online Chart & Static Tools**: https://tianji-ziwei-a26.pages.dev ([2027 Forecast Tool](https://tianji-ziwei-a26.pages.dev/2027/) · [Yangzhai 64-Hexagram Checker](https://tianji-ziwei-a26.pages.dev/yangzhai/) · [Compatibility Chart](https://tianji-ziwei-a26.pages.dev/hepan/) · [Star Encyclopedia](https://tianji-ziwei-a26.pages.dev/baike/))
