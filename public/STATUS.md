# FreeWave VPN status

- Last run: 2026-12-25 23:03:32 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 355
- Failed VLESS test: 140
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 355
- Successful 1024 KiB download tests: 341
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.43:52014 | 90 ms | 5.8 ms | 39.82 Mbps | new | 0.991 |
| 2 | 173.232.182.142:52014 | 91 ms | 0.3 ms | 39.29 Mbps | 2/2 | 0.988 |
| 3 | 173.232.182.7:52014 | 92 ms | 0.5 ms | 38.89 Mbps | new | 0.978 |
| 4 | 173.232.182.169:52014 | 92 ms | 2.4 ms | 38.36 Mbps | new | 0.970 |
| 5 | 173.232.182.115:52014 | 94 ms | 5.5 ms | 39.14 Mbps | new | 0.970 |
| 6 | 173.232.182.169:52014 | 93 ms | 4.7 ms | 38.72 Mbps | 2/2 | 0.968 |
| 7 | 173.232.182.133:52014 | 92 ms | 2.0 ms | 38.12 Mbps | new | 0.968 |
| 8 | 173.232.182.151:52014 | 90 ms | 0.5 ms | 36.39 Mbps | 7/7 | 0.952 |
| 9 | 173.232.182.79:52014 | 96 ms | 6.5 ms | 37.51 Mbps | 4/4 | 0.940 |
| 10 | 173.232.182.133:52014 | 97 ms | 1.9 ms | 36.17 Mbps | new | 0.925 |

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
