# RodBelek — Uptime Watchdog

A dead-simple, silent-by-design uptime monitor. Checks sites via HTTP and
only talks when something breaks (or recovers).

## How it works

- Runs from cron (every 5 min by default)
- **Silent when all up** — zero spam
- Sends alerts when a site goes **down** or comes **back up**
- Tracks state so repeated failures don't re-alert
- Zero runtime dependencies — pure Python stdlib + `requests`

## Quick start

```bash
# 1. Set up your sites
cp config.example.json config.json
# Edit config.json with your sites

# 2. Run once to test
python3 rodbelek

# 3. Schedule via cron (every 5 minutes)
# Example crontab:
# */5 * * * * cd /path/to/rodbelek && python3 rodbelek
```

## Config

```json
{
  "interval_minutes": 5,
  "sites": [
    {
      "name": "My Site",
      "url": "https://example.com",
      "expected_status": 200,
      "follow_redirects": true
    }
  ]
}
```

Fields:
- **name** — human-readable label for alerts
- **url** — full URL to check
- **expected_status** — what HTTP code means "ok" (default: 200)
- **follow_redirects** — follow 3xx redirects (default: true)

## Output

- **Silent** → stdout empty, nothing sent
- **Down alert** → `🔴 Name is DOWN — reason`
- **Recovery** → `🟢 Name is back online — HTTP 200`
