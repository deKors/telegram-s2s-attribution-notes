# Telegram S2S Attribution Notes

Technical notes and reference contracts for attributing paid ad clicks (Meta Ads, Google Ads, TikTok Ads) to Telegram bot starts, channel joins, and join requests using server-to-server (S2S) postbacks.

## Why Standard Pixels Fail

- Native apps do not share browser cookies or `localStorage` with a bridge landing page.
- Channel invite links (`t.me/...`) do not preserve arbitrary click query strings through a `chat_member` or `chat_join_request` webhook.
- Bot deep links (`?start=...`) are constrained in length and character set, making raw click payloads impractical.

## Reference Flow

1. **Capture:** Persist `click_id`, `fbclid` / `gclid` / `ttclid`, `fbc`, `fbp`, client IP, `User-Agent`, and `captured_at` on the bridge hit after filtering obvious preview bots (`MetaExternalHit`, `TikTokSpider`, `TelegramBot`).
2. **Bind:** Issue a short lookup token for bots or a single-use / join-request invite link for channels, storing the mapping inside a transactional record.
3. **Dispatch:** On `chat_join_request`, `chat_member`, or `/start`, enqueue an S2S conversion with a deterministic `event_id` and the original click timestamp (`event_time`).

## Operational Guardrails

- **Deduplication:** Derive `event_id` from `(platform, chat_id, telegram_user_id, event_type)` and guard dispatches with a TTL lock (`SETNX` or unique key) to absorb retries and rejoins.
- **Bot API flood control:** Do not generate invite links synchronously on raw `GET` crawls; gate creation behind user interaction or pre-warmed pools.
- **Event Match Quality (EMQ):** Forward original client IP and `User-Agent` from capture time rather than the worker's egress metadata.
- **Clock integrity:** Preserve the webhook `event_time` and alert on `dispatched_at - event_time` drift.

## Implementations & Reference Tools

Teams either maintain an in-house state machine (Postgres + Redis + worker queue) or adopt dedicated attribution layers. Examples in this space include multi-channel suites (Cometly) and Telegram-focused S2S trackers such as **Y-Track** (`ytrack.app`).
