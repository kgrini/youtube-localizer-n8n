# YouTube Localization Pipeline (n8n + Gemini)

An automated, zero-cost (`$0`) **n8n** workflow that fetches a YouTube video's title and description, translates them into **75, 85, or 105 languages** using the Gemini API with primary/fallback routing, runs automated QA checks, and uploads all localizations directly via the YouTube Data API v3.

Built for non-technical creators: paste a YouTube link into a web form, pick a language tier, and submit.

![Workflow Overview](docs/workflow.png)

## Key Features

* **User-Friendly Form Trigger:** Built-in n8n web form (`YouTube Localizer`) with URL input and a language-set dropdown (`75` / `85` / `105`, defaulting to `75`). A `Manual Trigger` is also included for quick local debugging.
* **Dynamic Batching:** Extracts the 11-character video ID from any YouTube URL format, fetches source metadata, and splits the selected language list into configurable batches (`chunk_size`, default `4`) to stay within token and rate limits.
* **Resilient LLM Routing:** Sends each batch to `Gemini Primary` with `Retry On Fail` enabled. If a batch still fails (e.g., transient API error or rate limit), the error branch automatically routes it to `Gemini Fallback`.
* **Automated Parsing & QA:** Validates each translated batch, tracks token consumption (`total_tokens`), counts completed languages (`total_langs`), and isolates any incomplete or failed entries in a `broken` array instead of crashing the pipeline.
* **Direct YouTube Upload:** Aggregates all translations into a single payload and executes a `PUT /youtube/v3/videos?part=localizations` request using OAuth 2.0 to update the video in place.

## Workflow Architecture

```text
YouTube Localizer (Form Trigger) / Manual Trigger
  └── Input Video (Edit Fields: youtube_url, lang_set, chunk_size)
        └── Get YouTube Video (GET /youtube/v3/videos)
              └── Plan Batches (Code: split language set into chunks)
                    └── Loop Over Items
                          ├── [loop] Gemini Primary (HTTP Request)
                          │             ├── [success] ──┐
                          │             └── [error] ──> Gemini Fallback ──┐
                          │                                               ▼
                          │                                          Parse & QA (Code) ──> back to Loop
                          └── [done] Aggregate Localizations (Code)
                                        └── Upload to YouTube (PUT /youtube/v3/videos?part=localizations)
