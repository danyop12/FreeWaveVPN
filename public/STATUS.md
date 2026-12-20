# FreeWave VPN status

- Last run: 2026-12-20 05:10:48 UTC
- TCP candidates: 496
- Tested through Xray: 496
- Passed real HTTPS request through VLESS: 246
- Failed VLESS test: 250
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 246
- Successful 1024 KiB download tests: 204
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 162.251.61.199:52014 | 70 ms | 12.3 ms | 45.76 Mbps | 3/3 | 0.978 |
| 2 | 142.214.215.218:52014 | 113 ms | 13.8 ms | 42.05 Mbps | 3/3 | 0.826 |
| 3 | 38.64.138.108:52014 | 129 ms | 47.3 ms | 43.07 Mbps | new | 0.791 |
| 4 | 142.214.215.218:52014 | 112 ms | 19.6 ms | 39.11 Mbps | new | 0.785 |
| 5 | 173.232.182.61:52014 | 110 ms | 8.7 ms | 35.44 Mbps | new | 0.757 |
| 6 | 178.93.212.232:52014 | 126 ms | 3.9 ms | 36.73 Mbps | new | 0.754 |
| 7 | 173.232.182.169:52014 | 120 ms | 5.5 ms | 33.32 Mbps | 2/2 | 0.719 |
| 8 | 92.113.194.16:52014 | 130 ms | 1.5 ms | 33.81 Mbps | new | 0.717 |
| 9 | 173.232.182.115:52014 | 115 ms | 5.4 ms | 31.48 Mbps | new | 0.705 |
| 10 | 173.232.182.79:52014 | 123 ms | 9.9 ms | 32.54 Mbps | new | 0.702 |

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
