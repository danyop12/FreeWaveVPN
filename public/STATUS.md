# FreeWave VPN status

- Last run: 2027-01-01 19:58:45 UTC
- TCP candidates: 465
- Tested through Xray: 465
- Passed real HTTPS request through VLESS: 433
- Failed VLESS test: 32
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 433
- Successful 1024 KiB download tests: 261
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.178:52014 | 74 ms | 0.9 ms | 46.66 Mbps | 2/2 | 0.903 |
| 2 | 67.220.73.147:52014 | 114 ms | 35.5 ms | 56.48 Mbps | new | 0.858 |
| 3 | 173.232.182.106:52014 | 85 ms | 2.6 ms | 45.29 Mbps | 4/4 | 0.845 |
| 4 | 173.232.182.61:52014 | 83 ms | 7.1 ms | 43.42 Mbps | 2/2 | 0.827 |
| 5 | 173.232.182.133:52014 | 88 ms | 5.5 ms | 42.07 Mbps | 6/6 | 0.801 |
| 6 | 173.232.182.97:52014 | 89 ms | 12.1 ms | 41.54 Mbps | 3/3 | 0.785 |
| 7 | 173.232.182.115:52014 | 101 ms | 26.1 ms | 44.95 Mbps | 6/6 | 0.775 |
| 8 | 173.232.182.169:52014 | 75 ms | 4.0 ms | 32.92 Mbps | 4/4 | 0.758 |
| 9 | 38.128.66.160:52014 | 140 ms | 17.9 ms | 47.12 Mbps | new | 0.749 |
| 10 | 38.128.66.160:52014 | 125 ms | 5.2 ms | 43.88 Mbps | 2/2 | 0.748 |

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
