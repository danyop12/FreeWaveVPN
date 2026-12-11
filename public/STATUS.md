# FreeWave VPN status

- Last run: 2026-12-11 15:21:37 UTC
- TCP candidates: 444
- Tested through Xray: 444
- Passed real HTTPS request through VLESS: 199
- Failed VLESS test: 245
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 199
- Successful 1024 KiB download tests: 128
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 3.16.49.81:443 | 118 ms | 0.2 ms | 39.94 Mbps | new | 0.875 |
| 2 | 66.70.179.198:2053 | 103 ms | 2.3 ms | 36.14 Mbps | new | 0.845 |
| 3 | 38.125.120.177:443 | 69 ms | 9.8 ms | 16.29 Mbps | 2/2 | 0.656 |
| 4 | 38.91.101.196:52014 | 250 ms | 120.3 ms | 32.80 Mbps | new | 0.636 |
| 5 | 154.40.137.87:443 | 521 ms | 4.1 ms | 17.55 Mbps | new | 0.430 |
| 6 | 38.76.150.25:443 | 269 ms | 5.5 ms | 12.77 Mbps | new | 0.400 |
| 7 | 185.18.250.2:443 | 103 ms | 2.6 ms | not measured | new | 0.348 |
| 8 | 201.4.100.9:443 | 379 ms | 1.0 ms | 10.12 Mbps | new | 0.344 |
| 9 | 201.4.100.9:443 | 380 ms | 1.4 ms | 10.09 Mbps | new | 0.343 |
| 10 | 143.246.202.102:8010 | 504 ms | 45.5 ms | 11.66 Mbps | new | 0.339 |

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
