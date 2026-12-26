# Music Release & Mastering Auditor

Shipping an independent music release involves dozens of unglamorous technical and business checks: checking EBU R128 integrated LUFS and true-peak ceilings before Spotify normalization, catching upsampled MP3s disguised as lossless WAV/FLAC files, verifying 3000x3000 distributor artwork rules, auditing messy DistroKid/TuneCore royalty CSVs for missing payouts, and tracking Spotify editorial pitch deadlines.

This use case connects OpenClaw to the free **Bump Tools** remote Streamable HTTP MCP server (`https://tools.bump.fm/api/mcp`) and its modular Agent Skills so your agent handles pre-release mastering QA, cover art checks, collaborator split sheets, and royalty reconciliation automatically.

## Pain Point

Independent artists, bedroom producers, and small labels routinely upload tracks with hidden inter-sample clipping, wrong loudness targets, rejected cover art (banned handles/URLs or wrong color space), or unverified royalty statements where `$0` payouts slip through unnoticed. Running those checks manually across separate audio plugins, spreadsheets, and checklists takes hours before every single drop.

## What It Does

- **One-Call Pre-Release Track Report** — inspects a finished WAV master for integrated/short-term LUFS, 4x true peak, clipping, stereo/mono correlation, silence gaps, 16 kHz Fake-FLAC transcode cutoffs, BPM, musical key, and best 15-second promo hook timestamps.
- **Quick Mastering & Loudness Normalization** — applies deterministic stereo mastering presets (Clean, Warm, Open, Loud) or streaming-target LUFS normalization without generative AI re-synthesis.
- **Cover Art & Metadata QA** — validates artwork against TuneCore/CD Baby/Spotify store rules (3000x3000+, RGB vs CMYK, banned handles/URLs/prices) and tags MP3/WAV/FLAC/M4A metadata losslessly.
- **Royalty CSV & Split Sheet Audit** — parses DistroKid, CD Baby, TuneCore, LANDR, and RouteNote CSV/TSV statements to flag `$0` payouts and YouTube Red gaps, reconciles collaborator splits, and generates a 100% Split Sheet PDF.
- **Release Rollout Calendar** — converts a target release date into a dated milestone checklist (final master lock, distributor upload, Spotify playlist pitch window) exported as an `.ics` calendar.

## Skills You Need

- **Bump Tools MCP & Agent Skills** (`npx skills add BumpIntoPresent/bump-tools-mcp`)
  - Remote Streamable HTTP MCP endpoint: `https://tools.bump.fm/api/mcp` (free Bump.fm Artist Account via OAuth 2.1 or Bearer token from `https://tools.bump.fm/mcp`)
  - Live manifest: `https://tools.bump.fm/SKILL.md`

## How to Set It Up

1. Install the Bump Tools skills into your OpenClaw workspace:
   ```bash
   npx skills add BumpIntoPresent/bump-tools-mcp
   ```
2. Register the remote Streamable HTTP MCP server in your MCP configuration:
   ```json
   {
     "mcpServers": {
       "bump-tools": {
         "type": "http",
         "url": "https://tools.bump.fm/api/mcp"
       }
     }
   }
   ```
3. Authenticate once via OAuth 2.1 (or create a free Bump.fm Artist Account at `https://bumpstart.bump.fm/submit` and generate a Bearer token at `https://tools.bump.fm/mcp`).

## Prompts

### Pre-Release Mastering & Distributor Audit

```text
Audit my upcoming single before DistroKid upload:
1. Run bump_track_report on my master WAV and flag any LUFS, true-peak (> -1.0 dBTP), phase, or Fake-FLAC issues.
2. Check my cover art with bump_cover_art_studio against Spotify/Apple/DistroKid store rules.
3. Generate a 6-week release rollout checklist and .ics calendar targeting a Friday release using bump_release_planner.
Summarize only blocking issues first, then give me the exact fixes.
```

### Monthly Royalty Statement Audit

```text
Parse my attached DistroKid royalty TSV with bump_royalty_ledger:
- Flag any $0 payout rows, YouTube Red gaps, or mismatched ISRCs.
- Reconcile payouts using a 60% artist / 40% producer split.
- Output a clean summary table I can send to my collaborator.
```

## Related Links

- [Bump Tools Web Suite (36 browser-local tools)](https://tools.bump.fm)
- [Bump Tools MCP & 8 Agent Skills Repository (MIT)](https://github.com/BumpIntoPresent/bump-tools-mcp)
- [Connect Portal & OAuth 2.1 Docs](https://tools.bump.fm/mcp)
- [Live SKILL.md Manifest](https://tools.bump.fm/SKILL.md)
