# FreeWave VPN status

- Last run: 2026-12-26 13:14:29 UTC
- TCP candidates: 491
- Tested through Xray: 491
- Passed real HTTPS request through VLESS: 379
- Failed VLESS test: 112
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 379
- Successful 1024 KiB download tests: 363
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.64.138.51:52014 | 119 ms | 36.0 ms | 57.26 Mbps | new | 0.847 |
| 2 | 173.232.182.97:52014 | 79 ms | 7.3 ms | 44.82 Mbps | 2/2 | 0.842 |
| 3 | 173.232.182.115:52014 | 104 ms | 1.1 ms | 46.83 Mbps | 2/2 | 0.805 |
| 4 | 173.232.182.43:52014 | 103 ms | 23.9 ms | 48.66 Mbps | 3/3 | 0.798 |
| 5 | 38.114.121.13:52014 | 112 ms | 32.7 ms | 50.98 Mbps | 2/2 | 0.798 |
| 6 | 173.232.182.34:52014 | 99 ms | 28.6 ms | 45.05 Mbps | new | 0.766 |
| 7 | 173.232.182.169:52014 | 103 ms | 31.9 ms | 43.36 Mbps | 3/3 | 0.741 |
| 8 | 173.232.182.25:52014 | 112 ms | 31.3 ms | 43.34 Mbps | 2/2 | 0.726 |
| 9 | 173.232.182.70:52014 | 84 ms | 6.5 ms | 34.37 Mbps | new | 0.726 |
| 10 | 173.232.182.151:52014 | 122 ms | 42.4 ms | 45.48 Mbps | 6/6 | 0.725 |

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
