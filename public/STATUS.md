# FreeWave VPN status

- Last run: 2026-12-27 05:54:04 UTC
- TCP candidates: 494
- Tested through Xray: 494
- Passed real HTTPS request through VLESS: 358
- Failed VLESS test: 136
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 358
- Successful 1024 KiB download tests: 321
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.86.135.125:52014 | 28 ms | 5.4 ms | 85.80 Mbps | new | 0.952 |
| 2 | 23.154.136.45:52014 | 26 ms | 1.9 ms | 76.68 Mbps | 2/2 | 0.931 |
| 3 | 142.202.49.105:52014 | 32 ms | 7.1 ms | 82.22 Mbps | new | 0.895 |
| 4 | 172.111.38.94:52014 | 35 ms | 3.6 ms | 74.22 Mbps | new | 0.838 |
| 5 | 67.220.95.54:52014 | 28 ms | 2.2 ms | 57.64 Mbps | new | 0.794 |
| 6 | 23.154.136.150:52014 | 28 ms | 1.8 ms | 53.75 Mbps | 3/3 | 0.762 |
| 7 | 38.86.135.125:52014 | 31 ms | 0.3 ms | 56.17 Mbps | new | 0.758 |
| 8 | 173.232.186.16:52014 | 53 ms | 0.5 ms | 71.93 Mbps | new | 0.758 |
| 9 | 38.107.226.242:52014 | 29 ms | 1.1 ms | 50.17 Mbps | new | 0.739 |
| 10 | 185.155.103.7:52014 | 57 ms | 10.4 ms | 73.82 Mbps | 2/2 | 0.738 |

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
