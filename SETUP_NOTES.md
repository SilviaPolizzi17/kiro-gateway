# Kiro Gateway — Setup Notes & Troubleshooting

Personal notes from setting up Kiro Gateway with Claude Code/CLI.

---

## Environment

- macOS (Apple Silicon)
- Python 3.14.3
- Claude Code v2.1.150
- Kiro IDE credentials (AWS SSO OIDC, eu-west-1)

---

## Issue 1: Q Developer API endpoint doesn't exist in eu-west-1

**Symptom:** Gateway fails to connect on startup with "Connection failed - unable to establish connection to the server" errors.

**Root cause:** The credentials file (`~/.aws/sso/cache/kiro-auth-token.json`) specifies `eu-west-1` as the region, but `q.eu-west-1.amazonaws.com` doesn't resolve (NXDOMAIN). The Q Developer API isn't available in all regions.

**Working regions (verified via DNS):**
- `us-east-1` ✅ (resolves, works with auth)
- `eu-central-1` ✅ (resolves, but returned 403 — account not authorized there)

**Fix:** Add `KIRO_API_REGION` override in `.env`:
```bash
KIRO_API_REGION="us-east-1"
```

This separates the SSO auth region (eu-west-1, where your identity lives) from the API region (us-east-1, where Q Developer actually runs).

---

## Issue 2: Claude CLI double-prefixes /v1 in URL

**Symptom:** Gateway logs show `POST /v1/v1/messages?beta=true → 404`

**Root cause:** Claude CLI sends `HEAD /v1` as a probe. If it gets 404, it assumes the base URL already includes `/v1` and prepends it again, resulting in `/v1/v1/messages`.

**Fix (two parts):**

1. Set `ANTHROPIC_BASE_URL` **without** `/v1`:
   ```bash
   export ANTHROPIC_BASE_URL="http://localhost:8000"  # NOT /v1
   ```

2. Added a `HEAD /v1` route to the gateway (`routes_openai.py`) that returns 200:
   ```python
   @router.api_route("/v1", methods=["GET", "HEAD"])
   async def v1_root():
       return {"status": "ok"}
   ```

---

## Issue 3: Claude CLI rejects custom API key

**Symptom:** 401 errors — "Access attempt with invalid API key"

**Root cause:** Claude CLI stores API key approval/rejection in `~/.claude.json` under `customApiKeyResponses`. If you previously rejected the key, it won't use it.

**Fix:** Edit `~/.claude.json` and move your key from `rejected` to `approved`:
```json
{
  "customApiKeyResponses": {
    "approved": ["Poli@1799"],
    "rejected": []
  }
}
```

Or delete the `customApiKeyResponses` field entirely and Claude CLI will ask again on next launch.

---

## Issue 4: Auth conflict — claude.ai token vs API key

**Symptom:** Warning "Auth conflict: Both a token (claude.ai) and an API key (ANTHROPIC_API_KEY) are set"

**Root cause:** Claude CLI is logged into claude.ai (Anthropic's servers) AND has `ANTHROPIC_API_KEY` set. It prioritizes the claude.ai session, which bypasses the gateway.

**Fix:** In Claude CLI, run:
```
/logout
```
When prompted about the API key, approve it. Claude CLI will then use only `ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL`.

---

## Issue 5: Model not available — claude-opus-4-7

**Symptom:** `API Error: 400 Invalid model ID or insufficient subscription level to use it`

**Root cause:** Claude CLI defaults to "Sonnet 4.6 with high effort" which internally maps to `claude-opus-4-7`. This model doesn't exist on Kiro API.

**Available models on Kiro (as of May 2025):**
- claude-sonnet-4, claude-sonnet-4.5, claude-sonnet-4.6
- claude-opus-4.5, claude-opus-4.6
- claude-haiku-4.5
- deepseek-3.2, glm-5, minimax-m2.1, minimax-m2.5, qwen3-coder-next

**Fix:** In Claude CLI, switch to an available model:
```
/model claude-sonnet-4-6
```

The gateway normalizes `claude-sonnet-4-6` (dash) → `claude-sonnet-4.6` (dot) automatically.

---

## Final Working Configuration

### ~/.zshrc
```bash
export ANTHROPIC_BASE_URL="http://localhost:8000"
export ANTHROPIC_API_KEY="Poli@1799"
```

### .env (key settings)
```bash
PROXY_API_KEY="Poli@1799"
KIRO_CREDS_FILE="~/.aws/sso/cache/kiro-auth-token.json"
KIRO_API_REGION="us-east-1"
```

### Claude CLI model
```
/model claude-sonnet-4-6
```

### Starting the gateway
```bash
cd ~/kiro-gateway && python3 main.py
```

---

## Quick Checklist

1. ✅ Gateway running (`curl http://localhost:8000/health`)
2. ✅ `ANTHROPIC_BASE_URL` set to `http://localhost:8000` (no `/v1`)
3. ✅ `ANTHROPIC_API_KEY` matches `PROXY_API_KEY` in `.env`
4. ✅ Logged out of claude.ai in Claude CLI (`/logout`)
5. ✅ Model set to one that exists on Kiro (`/model claude-sonnet-4-6`)
6. ✅ API key approved (not in `rejected` list in `~/.claude.json`)
