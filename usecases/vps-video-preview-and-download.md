# VPS Video Preview, Cost Quote & Capped Download

## Pain Point

Running OpenClaw on a cloud VPS or Docker host breaks most local YouTube and social video workflows: YouTube responds to datacenter IPs with `"Sign in to confirm you're not a bot"`, leaving `yt-dlp` and summary skills empty unless you maintain fragile browser cookies or residential proxies. Even when downloads work, letting an autonomous agent pull an entire playlist without checking lengths or costs first can burn bandwidth and budget unexpectedly.

## What It Does

This workflow uses a live ClawHub workflow skill (`@suprsonic/suprsonic-video`) paired with a hosted Streamable HTTP video MCP server so OpenClaw can:

1. **Quote credits up front for 0 credits** (`estimate_cost` or plural-`urls` preview) before spending anything.
2. **Inspect public playlists and links** (`video_info`, 1 credit per lookup) to compare titles, durations, and available captions.
3. **Download only the approved files under a hard `max_credits` cap** (`video_download`, 3 credits per MP4 / 2 credits per MP3, 0 credits on failed calls) and deliver temporary download links or save files to a requested folder.
4. **Resume or refresh links safely** without double-charging (`file_link` renews expiring links by `job_id` for 24 hours at 0 credits).

## Skills & Tools Needed

- [suprsonic-video](https://clawhub.ai/suprsonic/skills/suprsonic-video) on ClawHub (`clawhub install suprsonic/suprsonic-video`)
- Hosted MCP server: `https://suprsonic.ai/v1/mcp/video` (prepaid service: 25 free credits on signup, $9 one-time for 500 credits valid 12 months; no card required to test)

## How to Set It Up

1. Install the ClawHub skill:

```bash
clawhub install suprsonic/suprsonic-video
```

2. Create a Suprsonic API key at [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?starter=video&lang=mcp&utm_source=openclaw&utm_medium=usecases) (25 free credits after email confirmation) and store it in OpenClaw's `.env` so the key never enters chat history:

```bash
echo SUPRSONIC_API_KEY=omk_your_key >> ~/.openclaw/.env
```

3. Register the hosted video MCP server with OpenClaw and restart the Gateway:

```bash
openclaw mcp add suprsonic --url https://suprsonic.ai/v1/mcp/video \
  --transport streamable-http --timeout 180 --no-probe \
  --include estimate-cost,video-info,video-download \
  --header 'Authorization=Bearer ${SUPRSONIC_API_KEY}' \
  --header 'User-Agent=suprsonic-openclaw-skill/1.0.0'

openclaw gateway restart
```

## Prompts

**Verify setup for 0 credits (deduplication + price check):**

```text
Price these two links as MP4s without downloading either file:
https://www.youtube.com/watch?v=jNQXAC9IVRw and https://youtu.be/jNQXAC9IVRw.
Stop after showing the quoted credit ceiling.
```

**Inspect a playlist, compare lengths, and download only selected files under a cap:**

```text
Spend 1 credit to list the first 5 videos in this public YouTube playlist: <playlist_url>.
Show me their titles and durations, then quote the 2 shortest as MP4s and wait for my approval.
Once I approve, download only those 2 with max_credits=6.
```

**Inspect 10 individual links and save the top 5 (25 free credits total):**

```text
First call estimate_cost for 10 video-info lookups and 5 MP4 downloads so I can see the total credit ceiling.
Wait for my yes before running the lookups or downloads.
```

## Related Links

- [ClawHub listing: @suprsonic/suprsonic-video](https://clawhub.ai/suprsonic/skills/suprsonic-video)
- [OpenClaw + Suprsonic setup guide](https://suprsonic.ai/integrations/openclaw?utm_source=openclaw&utm_medium=usecases)
- [Skill source on GitHub](https://github.com/founden-bot/suprsonic-skills/blob/main/clawhub/suprsonic-video/SKILL.md)
