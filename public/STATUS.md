# FreeWave VPN status

- Last run: 2026-12-28 22:34:00 UTC
- TCP candidates: 493
- Tested through Xray: 493
- Passed real HTTPS request through VLESS: 439
- Failed VLESS test: 54
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 439
- Successful 1024 KiB download tests: 275
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 45.43.192.70:52014 | 59 ms | 2.5 ms | 64.65 Mbps | 5/5 | 0.939 |
| 2 | 176.126.192.16:52014 | 57 ms | 5.2 ms | 63.77 Mbps | 5/5 | 0.934 |
| 3 | 23.238.110.6:443 | 53 ms | 1.2 ms | 59.93 Mbps | new | 0.931 |
| 4 | 45.43.192.70:52014 | 58 ms | 2.7 ms | 61.58 Mbps | 3/3 | 0.918 |
| 5 | 50.3.39.43:52014 | 75 ms | 2.1 ms | 67.11 Mbps | 2/2 | 0.902 |
| 6 | 45.43.192.34:52014 | 59 ms | 6.2 ms | 59.38 Mbps | 3/3 | 0.885 |
| 7 | 38.65.92.161:22707 | 63 ms | 3.0 ms | 59.25 Mbps | new | 0.877 |
| 8 | 45.86.48.7:52014 | 84 ms | 5.9 ms | 66.66 Mbps | 2/2 | 0.871 |
| 9 | 45.43.192.25:52014 | 58 ms | 4.3 ms | 55.69 Mbps | 3/3 | 0.864 |
| 10 | 45.43.206.106:52014 | 64 ms | 0.1 ms | 56.70 Mbps | 2/2 | 0.857 |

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
