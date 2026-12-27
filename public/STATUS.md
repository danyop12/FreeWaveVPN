# FreeWave VPN status

- Last run: 2026-12-27 22:23:17 UTC
- TCP candidates: 473
- Tested through Xray: 473
- Passed real HTTPS request through VLESS: 330
- Failed VLESS test: 143
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 330
- Successful 1024 KiB download tests: 174
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.160:52014 | 112 ms | 8.9 ms | 46.32 Mbps | new | 0.895 |
| 2 | 173.232.182.43:52014 | 103 ms | 30.2 ms | 44.33 Mbps | new | 0.867 |
| 3 | 173.232.182.7:52014 | 112 ms | 34.4 ms | 44.51 Mbps | new | 0.850 |
| 4 | 173.232.182.7:52014 | 131 ms | 30.0 ms | 44.49 Mbps | 2/2 | 0.826 |
| 5 | 173.249.164.16:52014 | 132 ms | 0.8 ms | 33.57 Mbps | new | 0.723 |
| 6 | 154.40.137.87:443 | 184 ms | 43.2 ms | 39.32 Mbps | new | 0.714 |
| 7 | 76.9.109.79:52014 | 163 ms | 1.9 ms | 33.64 Mbps | 2/2 | 0.690 |
| 8 | 173.249.164.25:52014 | 142 ms | 7.6 ms | 29.86 Mbps | new | 0.660 |
| 9 | 207.244.243.12:443 | 148 ms | 28.2 ms | 31.04 Mbps | new | 0.650 |
| 10 | 76.9.109.79:52014 | 196 ms | 26.8 ms | 31.95 Mbps | 3/3 | 0.630 |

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
