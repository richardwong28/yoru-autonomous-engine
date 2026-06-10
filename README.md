# Yoru Autonomous Engine

Fully automated video production and publishing pipeline. Fetches breaking news from RSS feeds, generates narration scripts via LLM, renders video with TTS voiceover and stock footage, then uploads to YouTube — on a repeating schedule with zero manual intervention.

**Production stats: 100+ videos published, 48,500+ total views.**

## What it does

1. Fetches latest articles from Al Jazeera RSS every 4 hours
2. Filters out previously processed articles (deduplication via JSON store)
3. Sends article list to Telegram for manual approval (optional human-in-the-loop)
4. Generates narration script via DeepSeek LLM (OpenRouter API)
5. Converts script to speech via Edge TTS (self-hosted, local)
6. Fetches relevant stock footage from Pexels API per script segment
7. Renders final video with FFmpeg (footage + voiceover + captions)
8. Uploads to YouTube automatically via YouTube Data API v3
9. Cleans up local files after successful upload

## Tech stack

| Component | Tool |
|---|---|
| Orchestration | n8n (self-hosted, Docker) |
| LLM | DeepSeek via OpenRouter API |
| Text-to-speech | Edge TTS (local Docker container) |
| Stock footage | Pexels API |
| Video rendering | FFmpeg |
| Upload | YouTube Data API v3 (OAuth 2.0) |
| Infrastructure | Hetzner CX22 VPS, Ubuntu 24.04 |
| Database | PostgreSQL (n8n backend) |

## Architecture

```
Cron (every 4h)
    └── Fetch RSS (Al Jazeera)
        └── Filter seen URLs
            └── [Telegram approval — optional]
                └── Generate script (DeepSeek LLM)
                    └── Text-to-speech (Edge TTS)
                        └── Fetch stock footage (Pexels API)
                            └── Render video (FFmpeg)
                                └── Upload to YouTube
                                    └── Cleanup local files
                                        └── Mark URL as seen
```

## Infrastructure

- **VPS**: Hetzner CX22 (2 vCPU, 4GB RAM) — sufficient for rendering at this volume
- **n8n**: Self-hosted via Docker Compose, exposed via domain with HTTPS
- **Storage**: ~500MB working space per video, cleaned after upload

## Key technical decisions

**Why n8n for orchestration instead of Airflow or Prefect?**
n8n provides a visual workflow editor with built-in error handling, webhook support, and Telegram integration — significantly reducing setup time for a solo-operated pipeline. Airflow would be overkill for a single-machine setup.

**Why DeepSeek via OpenRouter instead of GPT-4?**
Cost efficiency. DeepSeek performs comparably for structured script generation at roughly 1/10th the cost of GPT-4o.

**Why self-hosted Edge TTS instead of ElevenLabs?**
Zero per-character cost. At 6 videos/day, ElevenLabs would cost ~$30–50/month. Edge TTS runs locally for free with acceptable voice quality for news narration.

**Keyword extraction for stock footage**
Initial implementation returned generic keywords (e.g. "conflict", "crisis"). Replaced with a constrained prompt that forces specific nouns (country names, objects, places) — significantly improving footage relevance.

## Setup

```bash
# Clone and configure environment
cp .env.example .env
# Fill in API keys in .env

# Start services
docker compose up -d

# Verify n8n is running
docker compose logs n8n --tail=20
```

## Environment variables

```
OPENROUTER_API_KEY=
PEXELS_API_KEY=
TELEGRAM_BOT_TOKEN=
EDGE_TTS_API_KEY=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
```

## Monthly operating cost

| Service | Cost (IDR) |
|---|---|
| Hetzner CX22 VPS | ~Rp 112,000 |
| OpenRouter (DeepSeek) | ~Rp 350,000 |
| Groq Whisper | ~Rp 2,000 |
| Edge TTS | Rp 0 (self-hosted) |
| **Total** | **~Rp 464,000 (~$28 USD)** |


## Performance notes

- Average CTR: 0.98% (YouTube Shorts benchmark: 5–15%) — identified as the primary growth bottleneck
- Top performing content: breaking news with named figures or specific events in the title
- Lowest performing: regional politics without internationally recognized names

<img width="1907" height="919" alt="image" src="https://github.com/user-attachments/assets/3485ff0e-c1e0-4bfc-984e-8462476db30d" />
