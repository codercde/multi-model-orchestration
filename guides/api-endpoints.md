# API Fallback Endpoints

Use these REST fallbacks when a primary CLI (`agy` or `claude`) is missing or
returns an error. Payloads are constructed with `jq --rawfile` to safely handle
arbitrary text.

## Executors: Gemini REST Fallback

Runs without tool access. No 3-chunk limit applies here.

```bash
gemini_token="${GEMINI_API_KEY:-$GOOGLE_API_KEY}"
[ -n "$gemini_token" ] || { echo "Missing Gemini key (GEMINI_API_KEY or GOOGLE_API_KEY)" >&2; exit 1; }
( set -o pipefail
  jq -n --rawfile body "$brief_path" '{contents:[{parts:[{text:$body}]}]}' \
    | curl -sS --fail --max-time 300 \
      "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent" \
      -H "x-goog-api-key: $gemini_token" -H "Content-Type: application/json" -d @- \
    | jq -r '.candidates[0].content.parts[0].text' > "$result_path" ) &
job_pids+=($!)
```

## Counselor: Anthropic REST Fallback

Uses the same model as the CLI path with server-side fallback enabled.

```bash
[ -n "$ANTHROPIC_API_KEY" ] || { echo "Missing ANTHROPIC_API_KEY" >&2; exit 1; }
( set -o pipefail
  jq -n --rawfile prompt "$review_file" '{model: "claude-fable-5-1", max_tokens: 16000,
      fallbacks: [{model: "claude-opus-5"}],
      messages: [{role: "user", content: $prompt}]}' \
    | curl -sS --fail --max-time 300 "https://api.anthropic.com/v1/messages" \
      -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01" \
      -H "anthropic-beta: server-side-fallback-2026-06-01" \
      -d @- \
    | jq -r '.content[] | select(.type == "text") | .text' )
```
