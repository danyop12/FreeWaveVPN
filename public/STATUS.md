# FreeWave VPN status

- Last run: 2026-11-29 20:40:33 UTC
- TCP candidates: 386
- Tested through Xray: 386
- Passed real HTTPS request through VLESS: 203
- Failed VLESS test: 183
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 203
- Successful 1024 KiB download tests: 142
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 216.106.185.158:443 | 59 ms | 15.6 ms | 44.10 Mbps | new | 0.931 |
| 2 | 15.204.97.206:23576 | 87 ms | 0.9 ms | 44.37 Mbps | 3/3 | 0.878 |
| 3 | 15.204.97.219:23576 | 89 ms | 0.6 ms | 43.14 Mbps | 3/3 | 0.860 |
| 4 | 15.204.97.214:23576 | 88 ms | 0.5 ms | 41.39 Mbps | 4/4 | 0.841 |
| 5 | 216.106.185.158:443 | 63 ms | 18.5 ms | 29.45 Mbps | new | 0.728 |
| 6 | 188.114.98.0:443 | 52 ms | 1.5 ms | not measured | new | 0.446 |
| 7 | 188.114.98.0:443 | 53 ms | 2.5 ms | not measured | new | 0.439 |
| 8 | 172.66.47.74:2083 | 55 ms | 3.0 ms | not measured | new | 0.426 |
| 9 | 188.114.98.0:443 | 56 ms | 2.3 ms | not measured | new | 0.421 |
| 10 | 172.64.154.113:8443 | 58 ms | 2.4 ms | not measured | new | 0.415 |

## Subscription files

- freewave-vless.txt — nodes passing two independent HTTPS probes through Xray
- freewave-best.txt — the single highest-ranked VLESS key for clients that import one key
- freewave-best-base64.txt — Base64 version of the single best key
- freewave-fast.txt — top 25 by relative score
- freewave-fast-base64.txt — Base64 version of the top 25
- freewave-vless-base64.txt — Base64 version of validated nodes
- freewave-albania.txt — validated nodes whose endpoint IP geolocates to Albania (AL)
- freewave-albania-base64.txt — Base64 version of the Albania-only feed
- freewave-tcp.txt — preliminary TCP-only candidates
- metrics.json — detailed test results and rolling reliability scores
- history.json — last 10 scan outcomes per hashed node identifier; contains no VLESS links

> Measurements are from GitHub Actions, not from your phone. Your ISP,
> country, route, time of day, and client settings can change the result.
> The small download test is a snapshot, not a sustained-speed or unlimited-traffic guarantee.
> Two successful HTTPS probes verify two HTTPS destinations through the VLESS tunnel at test time;
> they do not prove all sites/apps, UDP support, privacy, or future uptime.
> Ranking weights: 55% measured download rate, 30% median HTTPS latency, 15% latency stability (median absolute deviation).
> After two observations, a rolling reliability multiplier gently penalizes nodes that repeatedly fail; new nodes are not penalized.
> Reliability history covers at most the last 10 scans and stores SHA-256 identifiers, not VLESS credentials.
> Latency is the median of successful independent HTTPS probes; at least three must pass.
> Download rate uses curl's measured average transfer rate from a 1 MiB probe, not first-byte latency.
> Public nodes are third-party infrastructure and may log metadata or disappear.
