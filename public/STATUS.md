# FreeWave VPN status

- Last run: 2026-12-23 13:56:55 UTC
- TCP candidates: 479
- Tested through Xray: 479
- Passed real HTTPS request through VLESS: 308
- Failed VLESS test: 171
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 308
- Successful 1024 KiB download tests: 292
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.201.52:52014 | 47 ms | 1.2 ms | 82.61 Mbps | 3/3 | 0.972 |
| 2 | 188.208.51.16:52014 | 47 ms | 8.7 ms | 78.88 Mbps | 3/3 | 0.928 |
| 3 | 173.232.201.34:52014 | 46 ms | 2.0 ms | 73.84 Mbps | 2/2 | 0.916 |
| 4 | 173.232.201.52:52014 | 49 ms | 4.2 ms | 76.23 Mbps | 2/2 | 0.914 |
| 5 | 188.208.51.7:52014 | 50 ms | 1.8 ms | 73.56 Mbps | 2/2 | 0.895 |
| 6 | 173.232.201.34:52014 | 57 ms | 1.3 ms | 73.92 Mbps | 2/2 | 0.867 |
| 7 | 173.232.201.7:52014 | 53 ms | 9.3 ms | 72.99 Mbps | 3/3 | 0.858 |
| 8 | 173.232.201.34:52014 | 43 ms | 0.4 ms | 25.03 Mbps | new | 0.615 |
| 9 | 188.208.51.7:52014 | 63 ms | 15.3 ms | 21.15 Mbps | new | 0.468 |
| 10 | 185.122.130.25:52014 | 115 ms | 1.9 ms | 29.47 Mbps | 2/2 | 0.457 |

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
