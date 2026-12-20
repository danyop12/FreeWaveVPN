# FreeWave VPN status

- Last run: 2026-12-20 21:42:46 UTC
- TCP candidates: 496
- Tested through Xray: 496
- Passed real HTTPS request through VLESS: 277
- Failed VLESS test: 219
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 277
- Successful 1024 KiB download tests: 276
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.16.83:443 | 23 ms | 0.5 ms | 145.09 Mbps | 4/4 | 0.997 |
| 2 | 5.161.16.83:443 | 24 ms | 1.8 ms | 129.25 Mbps | 3/3 | 0.918 |
| 3 | 142.202.49.105:52014 | 28 ms | 1.1 ms | 86.52 Mbps | 2/2 | 0.720 |
| 4 | 173.232.186.7:52014 | 55 ms | 4.1 ms | 77.56 Mbps | 6/6 | 0.557 |
| 5 | 173.232.186.7:52014 | 59 ms | 4.9 ms | 71.60 Mbps | 3/3 | 0.525 |
| 6 | 185.230.230.16:52014 | 24 ms | 0.1 ms | 21.02 Mbps | 2/2 | 0.516 |
| 7 | 172.111.38.211:52014 | 50 ms | 1.9 ms | 60.93 Mbps | new | 0.511 |
| 8 | 173.232.186.43:52014 | 75 ms | 18.2 ms | 71.66 Mbps | 3/3 | 0.483 |
| 9 | 185.155.103.207:52014 | 70 ms | 17.2 ms | 67.72 Mbps | new | 0.475 |
| 10 | 176.116.33.7:52014 | 74 ms | 25.0 ms | 71.31 Mbps | 3/3 | 0.475 |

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
