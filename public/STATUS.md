# FreeWave VPN status

- Last run: 2026-12-19 17:16:14 UTC
- TCP candidates: 496
- Tested through Xray: 496
- Passed real HTTPS request through VLESS: 276
- Failed VLESS test: 220
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 276
- Successful 1024 KiB download tests: 226
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.115:52014 | 61 ms | 2.5 ms | 55.47 Mbps | new | 0.943 |
| 2 | 173.232.182.52:52014 | 68 ms | 13.7 ms | 61.14 Mbps | 2/2 | 0.941 |
| 3 | 173.232.182.43:52014 | 63 ms | 2.5 ms | 53.28 Mbps | 3/3 | 0.913 |
| 4 | 173.232.182.16:52014 | 77 ms | 21.7 ms | 57.49 Mbps | new | 0.870 |
| 5 | 173.232.182.160:52014 | 65 ms | 8.2 ms | 49.99 Mbps | new | 0.864 |
| 6 | 173.232.182.52:52014 | 61 ms | 8.7 ms | 47.48 Mbps | 4/4 | 0.855 |
| 7 | 173.232.182.160:52014 | 69 ms | 1.4 ms | 49.12 Mbps | 2/2 | 0.851 |
| 8 | 173.232.182.34:52014 | 93 ms | 42.2 ms | 56.45 Mbps | 2/2 | 0.807 |
| 9 | 173.232.182.25:52014 | 71 ms | 9.5 ms | 44.51 Mbps | new | 0.790 |
| 10 | 173.232.182.79:52014 | 64 ms | 7.7 ms | 22.39 Mbps | 2/2 | 0.618 |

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
