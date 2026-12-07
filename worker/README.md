# VoaxSec AI proxy (Cloudflare Worker)

This Worker sits between `chatbot.html` and the Anthropic API so the API key
never reaches the browser. The page sends only the conversation; the model,
token limits, system prompt and topic filter all live here.

## What it protects against

| Risk | Protection |
|---|---|
| Someone uses the proxy as a free Claude API with your key | Model, `max_tokens`, effort and system prompt are fixed in the Worker. The client can only send chat text. |
| Scripts flooding the endpoint | Per-IP rate limit (10 requests per minute) with the `RATE_LIMITER` binding. |
| Huge or malformed requests | Body capped at 32 KB, max 10 messages, 2,000 characters per message, 12,000 in total; only plain-text user/assistant messages are accepted. |
| Skipping the "IT topics only" filter | The classifier runs inside the Worker, not in the browser. |
| Other websites embedding the chatbot | CORS and an Origin check allow only voaxsec.com. |
| Leaking internal errors | Upstream errors are logged (`wrangler tail`) and the browser gets a generic message. |

The Origin check alone is not a security boundary (curl can fake it), so the
rate limit and a spending limit in the Anthropic Console are the real backstop.

## Deploy

Option A, with Wrangler (recommended, it also creates the rate limiter):

```bash
cd worker
npx wrangler login
npx wrangler secret put ANTHROPIC_API_KEY   # only if the secret isn't set yet
npx wrangler deploy
```

Option B, from the dashboard: open Workers & Pages > `voaxsec-proxy` > Edit code,
paste `worker.js`, and deploy. The Worker runs without the rate limiter until the
`RATE_LIMITER` binding exists (add it under Settings > Bindings > Rate limiting,
or deploy once with Wrangler).

## After deploying

1. In the Anthropic Console, set a monthly spend limit for the key's workspace
   (Settings > Limits). This caps the damage if anything else goes wrong.
2. If the old key was ever exposed or you are unsure, rotate it and update the secret.
3. Optional: lower costs by changing `CLASSIFIER_MODEL` to `claude-haiku-5-5`.
