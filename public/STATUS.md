# FreeWave VPN status

- Last run: 2026-12-23 06:08:33 UTC
- TCP candidates: 486
- Tested through Xray: 486
- Passed real HTTPS request through VLESS: 296
- Failed VLESS test: 190
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 296
- Successful 1024 KiB download tests: 271
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.230.230.16:52014 | 26 ms | 1.6 ms | 128.16 Mbps | new | 0.950 |
| 2 | 5.161.29.23:443 | 26 ms | 2.8 ms | 110.43 Mbps | 3/3 | 0.869 |
| 3 | 173.232.186.25:52014 | 57 ms | 4.6 ms | 70.44 Mbps | new | 0.558 |
| 4 | 176.116.33.16:52014 | 65 ms | 8.9 ms | 70.23 Mbps | new | 0.536 |
| 5 | 173.232.186.7:52014 | 58 ms | 4.7 ms | 65.24 Mbps | 2/2 | 0.534 |
| 6 | 5.161.29.23:443 | 22 ms | 0.5 ms | 8.90 Mbps | 2/2 | 0.485 |
| 7 | 40.27.216.16:52014 | 107 ms | 5.7 ms | 36.88 Mbps | 4/4 | 0.363 |
| 8 | 40.27.216.52:52014 | 112 ms | 1.4 ms | 35.48 Mbps | 2/2 | 0.360 |
| 9 | 188.114.98.0:443 | 226 ms | 1.2 ms | 41.09 Mbps | new | 0.355 |
| 10 | 40.27.216.16:52014 | 116 ms | 18.4 ms | 33.90 Mbps | 2/2 | 0.332 |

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
