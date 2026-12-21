# FreeWave VPN status

- Last run: 2026-12-21 15:33:20 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 263
- Failed VLESS test: 232
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 263
- Successful 1024 KiB download tests: 248
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.201.52:52014 | 42 ms | 0.0 ms | 81.62 Mbps | new | 1.000 |
| 2 | 173.232.201.34:52014 | 44 ms | 0.2 ms | 78.74 Mbps | 2/2 | 0.969 |
| 3 | 172.252.128.25:52014 | 139 ms | 0.3 ms | 29.06 Mbps | 3/3 | 0.436 |
| 4 | 45.43.192.61:52014 | 145 ms | 2.3 ms | 26.80 Mbps | new | 0.415 |
| 5 | 45.86.49.7:52014 | 146 ms | 6.2 ms | 27.46 Mbps | 5/5 | 0.415 |
| 6 | 79.110.53.18:52014 | 137 ms | 1.9 ms | 25.14 Mbps | 2/2 | 0.409 |
| 7 | 176.126.192.7:52014 | 140 ms | 1.4 ms | 25.15 Mbps | new | 0.408 |
| 8 | 176.126.194.25:52014 | 141 ms | 3.1 ms | 25.32 Mbps | 2/2 | 0.407 |
| 9 | 176.126.194.16:52014 | 140 ms | 0.2 ms | 24.81 Mbps | new | 0.407 |
| 10 | 45.43.192.70:52014 | 142 ms | 4.1 ms | 25.56 Mbps | 2/2 | 0.406 |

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
