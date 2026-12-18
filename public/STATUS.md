# FreeWave VPN status

- Last run: 2026-12-18 12:56:59 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 274
- Failed VLESS test: 221
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 274
- Successful 1024 KiB download tests: 223
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.201.34:52014 | 44 ms | 0.5 ms | 72.43 Mbps | new | 0.998 |
| 2 | 188.208.51.16:52014 | 49 ms | 0.6 ms | 66.56 Mbps | new | 0.925 |
| 3 | 188.208.51.16:52014 | 46 ms | 3.7 ms | 63.67 Mbps | new | 0.910 |
| 4 | 173.232.201.34:52014 | 61 ms | 14.0 ms | 68.64 Mbps | new | 0.861 |
| 5 | 173.232.201.25:52014 | 45 ms | 0.3 ms | 44.38 Mbps | new | 0.782 |
| 6 | 176.116.34.7:52014 | 114 ms | 1.5 ms | 31.41 Mbps | new | 0.503 |
| 7 | 176.116.34.16:52014 | 116 ms | 1.8 ms | 31.41 Mbps | new | 0.501 |
| 8 | 176.116.34.7:52014 | 118 ms | 5.4 ms | 30.32 Mbps | new | 0.486 |
| 9 | 76.9.109.79:52014 | 154 ms | 1.1 ms | 31.60 Mbps | new | 0.475 |
| 10 | 45.43.206.160:52014 | 119 ms | 1.7 ms | 28.38 Mbps | 4/4 | 0.475 |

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
