<p align="center"><a href="README.md">简体中文</a> | <strong>English</strong></p>

# VDNS — CFDNS Cloud Console (Vercel Edition)

Moves the old OpenWrt "preferred IP → DNSHE records" job to Vercel: open the
web page, enter the password, and operate; or let GitHub Actions call the
API on a schedule.

- Fetches BestCF preferred IPv4/IPv6 for China Mobile / Unicom / Telecom,
  top 2 each
- Writes `ipv4-1~6` (A) and `ipv6-1~6` (AAAA) records via the DNSHE API
- Creates missing records, updates changed ones, skips unchanged ones
- On fetch failure, **modifies nothing**
- Manual run, connection test, and reverse-chronological logs in the panel;
  a keyed execution API is provided for scheduled jobs

## Layout

```
vercel/
├── api/
│   └── cfdns.js              # the only backend function (login/run/status/clear)
├── lib/
│   ├── auth.js               # password check, cookie signing, login rate limit
│   ├── config.js             # env reading and masking
│   ├── dnshe.js              # DNSHE API client (429/5xx retry)
│   ├── source.js             # BestCF list fetching and parsing
│   ├── store.js              # in-memory log ring buffer (max 100)
│   └── sync.js               # orchestration and logging of one sync round
├── index.html                # panel (repo root; Vercel serves static files from root)
├── app.js
├── style.css
├── tests/
│   ├── serve.js              # local server (mimics Vercel rewrites)
│   ├── e2e.js                # end-to-end test (writes real DNSHE records)
│   ├── cleanup.js            # removes test records
│   └── diag.js               # read-only: list records under the domain
├── env.example               # env template (copy to .env locally)
├── github-actions-cron.yml   # schedule template; copy to .github/workflows/
├── vercel.json               # rewrites + maxDuration
└── package.json
```

## Deployment (the key step)

Vercel is connected to your GitHub repo; on import you **must set Root
Directory to `vercel`**, otherwise Vercel treats the repo root as a static
site and neither panel nor API will be found.

**New project**

1. Vercel → Add New → Project → select your VDNS repo
2. **Root Directory**: Edit, choose `vercel`
3. Framework Preset: `Other` (not Next.js)
4. Build Command / Output Directory: **leave both empty**
5. Fill in the 5 environment variables below
6. Deploy → open the assigned domain → log in with `PW`

**Existing project**: Project → Settings → General → Root Directory =
`vercel` → Redeploy.

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `PW` | yes | panel password; login lasts 7 days |
| `Key` | yes | DNSHE API key (`cfsd_` prefix) |
| `Secret` | yes | DNSHE API secret |
| `YM` | yes | main domain to operate on, e.g. `xxx.com` |
| `CRON_SECRET` | recommended | key for the external execution API; without it, manual panel runs only |
| `SOURCE_IPV6` / `SOURCE_IPV4` | no | custom preferred-address sources |

> After changing env vars you must **Redeploy** for them to take effect
> (Vercel injects variables at build time).

## Usage

- Open the domain → enter `PW` → console
- **Run now**: fetch + write; results appear in the log immediately
- **Test connection**: validates Key/Secret/domain only, writes nothing
- **Refresh / Clear log**: max 100 entries, newest first, auto-refresh
  every 8 seconds

## Scheduled runs (GitHub Actions)

1. Get your Vercel site domain, e.g. `https://cfdns-xxx.vercel.app`
2. GitHub repo → Settings → Secrets and variables → Actions, add:
   - `CFDNS_URL` = `https://cfdns-xxx.vercel.app`
   - `CRON_SECRET` = same value as in Vercel
3. Copy [github-actions-cron.yml](github-actions-cron.yml) to
   `.github/workflows/cfdns-cron.yml`
4. Run it once manually in Actions to verify

API contract:

```bash
curl -fsS -X POST "https://<your-domain>/api/run" \
  -H "Authorization: Bearer $CRON_SECRET"
```

Response:

```json
{ "ok": true, "summary": "created 0, updated 3, unchanged 9, failed 0",
  "counts": { "created": 0, "updated": 3, "skipped": 9, "failed": 0 },
  "durationMs": 8123, "trigger": "action", "logs": ["..."] }
```

Auth failure returns 401; a round already running returns 409. `ok: false`
means some items failed; use `jq -e '.ok'` in Actions to turn the workflow
red.

## About log storage

No external storage is used, so logs live in **function instance memory**:

- Cold starts, scaling, and parallel instances each hold separate logs
- A run triggered externally (GitHub Actions) may be invisible to a panel
  request that lands on another instance
- The page caches seen logs in browser `localStorage` and shows the cache
  (with a notice) when server memory is empty

For persistence later, attach Vercel Blob and swap `lib/store.js` for a
`cfdns/logs.json` read/write; nothing else changes (`addLines` / `snapshot`
/ `clear` stay the same).

Run results also appear in the GitHub Actions log as a fallback.

## Local debugging

No Vercel CLI needed; run directly:

```bash
cd vercel
cp env.example .env      # fill in variables (or export them)
node tests/serve.js      # http://127.0.0.1:3001
```

**Offline tests (no real API calls, recommended first):**

```bash
node tests/mock-e2e.js
```

Covers list parsing, 12-record creation, lost write responses (500 but
actually written → re-query confirms), real failures (400 → recorded, no
retry), rate limits (429 → no retry, cooldown shown), address changes →
update, missing → create, unchanged → skip, log format and 100-entry cap.

**Real end-to-end tests** (write real DNSHE records; clean up afterwards):

```bash
PW=xxx Key=xxx Secret=<secret> YM=example.com CRON_SECRET=<secret> node tests/e2e.js
Key=xxx Secret=<secret> YM=example.com node tests/cleanup.js   # remove test records
Key=xxx Secret=<secret> YM=example.com node tests/diag.js      # read-only record list
```

> Test scripts honor a `DNSHE_BASE` env var to point at a mock or proxy;
> unset means the real API.

## Security notes

- Keep all secrets in Vercel env vars only; never commit them
- Login state is a stateless HMAC-signed cookie (7 days); changing `PW`
  invalidates all sessions immediately
- 10 wrong password attempts lock the IP for 10 minutes
- `maxDuration` in `vercel.json` is 60s (Fluid Compute default); if your
  plan rejects it, set `10` — a sync round normally takes 8–20s

## About DNSHE rate limits

DNSHE burst-limits write endpoints; exceeding it returns `429` with a
cooldown (about 25 minutes in practice). The code handles it as follows:

- On 429 it **does not retry** (retrying only extends the wall); the item
  is recorded as failed with a "retry in ~N minutes" note
- On 5xx / dropped connections (uncertain outcome), it re-queries first
  and retries once only if the record truly was not written
- 12 writes run at concurrency 3 with 200ms stagger, normally under the
  limit

If you hit 429, wait out the cooldown and click "Run now" again; the next
scheduled round also catches up automatically.

## Contact

Questions and feedback via the Telegram two-way bot: [@Drzo_Talk_Bot](https://t.me/Drzo_Talk_Bot)
(Messages are forwarded to me personally; never send passwords, tokens, or other secrets. Replies are best-effort.)

## Disclaimer

This project is not affiliated with Cloudflare, Vercel, DNSHE, or BestCF.
It writes DNS records automatically; misconfiguration can break your
domain's resolution. Verify your variables before the first run and use at
your own risk; the author is not liable for DNS or service outages.

## License

[MITNC-1.1](LICENSE) (MIT + No Capture License, source-available,
not an OSI open-source license).
