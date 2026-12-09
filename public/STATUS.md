# FreeWave VPN status

- Last run: 2026-12-09 11:34:19 UTC
- TCP candidates: 466
- Tested through Xray: 466
- Passed real HTTPS request through VLESS: 286
- Failed VLESS test: 180
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 286
- Successful 1024 KiB download tests: 264
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 154.40.137.87:443 | 88 ms | 4.2 ms | 80.21 Mbps | 2/2 | 0.991 |
| 2 | 207.244.243.12:443 | 87 ms | 6.1 ms | 52.62 Mbps | 2/2 | 0.801 |
| 3 | 154.40.137.87:443 | 90 ms | 5.0 ms | 49.78 Mbps | new | 0.776 |
| 4 | 207.244.243.12:443 | 89 ms | 1.3 ms | 47.63 Mbps | new | 0.770 |
| 5 | 207.244.243.12:443 | 98 ms | 18.4 ms | 49.45 Mbps | new | 0.733 |
| 6 | 38.125.120.177:443 | 119 ms | 0.8 ms | 33.85 Mbps | new | 0.601 |
| 7 | 185.95.231.156:443 | 123 ms | 13.0 ms | 36.42 Mbps | 3/3 | 0.598 |
| 8 | 169.40.42.231:443 | 126 ms | 2.6 ms | 32.44 Mbps | 2/2 | 0.577 |
| 9 | 185.95.231.156:443 | 122 ms | 12.2 ms | 32.85 Mbps | 4/4 | 0.577 |
| 10 | 169.40.42.89:443 | 121 ms | 0.7 ms | 30.01 Mbps | 2/2 | 0.571 |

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
