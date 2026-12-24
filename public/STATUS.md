# FreeWave VPN status

- Last run: 2026-12-24 14:01:44 UTC
- TCP candidates: 490
- Tested through Xray: 490
- Passed real HTTPS request through VLESS: 401
- Failed VLESS test: 89
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 401
- Successful 1024 KiB download tests: 382
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.34:52014 | 66 ms | 3.2 ms | 73.25 Mbps | new | 0.931 |
| 2 | 173.232.182.79:52014 | 67 ms | 10.2 ms | 72.51 Mbps | 3/3 | 0.910 |
| 3 | 173.232.182.43:52014 | 53 ms | 3.7 ms | 57.71 Mbps | 2/2 | 0.873 |
| 4 | 173.232.182.43:52014 | 54 ms | 1.9 ms | 57.73 Mbps | 4/4 | 0.871 |
| 5 | 173.232.182.106:52014 | 72 ms | 5.0 ms | 61.70 Mbps | new | 0.824 |
| 6 | 173.232.182.115:52014 | 69 ms | 4.2 ms | 60.01 Mbps | new | 0.821 |
| 7 | 173.232.182.106:52014 | 66 ms | 8.8 ms | 58.21 Mbps | 2/2 | 0.809 |
| 8 | 173.232.182.7:52014 | 62 ms | 1.2 ms | 54.14 Mbps | 4/4 | 0.807 |
| 9 | 173.232.182.79:52014 | 60 ms | 1.4 ms | 52.47 Mbps | 2/2 | 0.805 |
| 10 | 173.232.182.52:52014 | 69 ms | 10.3 ms | 59.14 Mbps | 2/2 | 0.803 |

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
