# RodBelek — Uptime Watchdog

A dead-simple, silent-by-design uptime monitor. Checks sites via HTTP and
only talks when something breaks (or recovers).

## How it works

- Runs from cron (every 5 min by default)
- **Silent when all up** — zero spam
- Sends alerts when a site goes **down** or comes **back up**
- **Flap-resistant** — only alerts after N consecutive failures (default: 2)
- **Slow-response detection** — warns when a site is slow (>5s)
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

# Or with custom directory:
# RODBELEK_DIR=/opt/rodbelek python3 rodbelek
```

## Config

```json
{
  "interval_minutes": 5,
  "confirm_down_count": 2,
  "slow_threshold_seconds": 5.0,
  "sites": [
    {
      "name": "My Site",
      "url": "https://example.com",
      "expected_status": 200,
      "follow_redirects": true,
      "confirm_down_count": 2,
      "slow_threshold_seconds": 5.0
    }
  ]
}
```

### Global fields

| Field | Default | Description |
|-------|---------|-------------|
| `interval_minutes` | 5 | Used for reference / logs |
| `confirm_down_count` | 2 | Consecutive failures before a DOWN alert fires |
| `slow_threshold_seconds` | 5.0 | Response time above this triggers a ⚠️ slow tag |

### Per-site fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Human-readable label for alerts |
| `url` | yes | Full URL to check |
| `expected_status` | 200 | What HTTP code means "ok" |
| `follow_redirects` | true | Follow 3xx redirects |
| `confirm_down_count` | global default | Override the flap tolerance for this site |
| `slow_threshold_seconds` | global default | Override the slow threshold for this site |

### Environment variable

- **`RODBELEK_DIR`** — override the working directory. If set, the script
  looks for `config.json`, `state.json`, and `rodbelek.log` there.
  Falls back to `/home/ubuntu/rodbelek` if unset.

## Output

- **Silent** → stdout empty, nothing sent
- **Down alert** → `🔴 Name is DOWN — reason`
- **Recovery** → `🟢 Name is back online — HTTP 200`
- **Slow tag** → `⚠️ 3.1s` appended when response exceeds threshold
- **Transient failure** → logged only, no alert (fewer than `confirm_down_count`)
