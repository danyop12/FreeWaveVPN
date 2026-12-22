# FreeWave VPN status

- Last run: 2026-12-22 23:13:52 UTC
- TCP candidates: 487
- Tested through Xray: 487
- Passed real HTTPS request through VLESS: 325
- Failed VLESS test: 162
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 325
- Successful 1024 KiB download tests: 318
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.115:52014 | 105 ms | 2.4 ms | 47.46 Mbps | 4/4 | 0.910 |
| 2 | 173.232.182.79:52014 | 82 ms | 3.6 ms | 41.89 Mbps | 3/3 | 0.904 |
| 3 | 173.232.182.151:52014 | 118 ms | 30.5 ms | 45.57 Mbps | 2/2 | 0.838 |
| 4 | 173.232.182.115:52014 | 110 ms | 4.9 ms | 41.46 Mbps | 3/3 | 0.829 |
| 5 | 173.232.182.88:52014 | 109 ms | 26.7 ms | 42.52 Mbps | new | 0.819 |
| 6 | 173.232.182.97:52014 | 110 ms | 33.5 ms | 41.67 Mbps | 2/2 | 0.801 |
| 7 | 173.232.182.88:52014 | 106 ms | 20.1 ms | 38.18 Mbps | new | 0.780 |
| 8 | 173.232.182.115:52014 | 82 ms | 6.8 ms | 30.26 Mbps | new | 0.762 |
| 9 | 173.232.182.34:52014 | 75 ms | 0.5 ms | 25.24 Mbps | 2/2 | 0.741 |
| 10 | 92.113.194.7:52014 | 136 ms | 1.4 ms | 32.88 Mbps | 2/2 | 0.695 |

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
