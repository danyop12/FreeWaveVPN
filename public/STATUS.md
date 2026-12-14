# FreeWave VPN status

- Last run: 2026-12-14 14:18:49 UTC
- TCP candidates: 467
- Tested through Xray: 467
- Passed real HTTPS request through VLESS: 217
- Failed VLESS test: 250
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 217
- Successful 1024 KiB download tests: 187
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.145.220.193:443 | 58 ms | 3.3 ms | 59.55 Mbps | 2/2 | 0.970 |
| 2 | 38.145.220.193:443 | 54 ms | 0.9 ms | 54.83 Mbps | 2/2 | 0.954 |
| 3 | 18.144.176.31:443 | 109 ms | 2.1 ms | 38.33 Mbps | 3/3 | 0.649 |
| 4 | 18.144.176.31:443 | 108 ms | 2.7 ms | 36.99 Mbps | 2/2 | 0.637 |
| 5 | 18.144.176.31:443 | 115 ms | 7.8 ms | 37.59 Mbps | 4/4 | 0.627 |
| 6 | 18.144.176.31:443 | 115 ms | 10.2 ms | 36.56 Mbps | 2/2 | 0.616 |
| 7 | 18.144.176.31:443 | 114 ms | 6.4 ms | 35.63 Mbps | 6/6 | 0.612 |
| 8 | 18.144.176.31:443 | 108 ms | 1.7 ms | 31.51 Mbps | 2/2 | 0.588 |
| 9 | 38.59.242.126:443 | 215 ms | 8.5 ms | 35.41 Mbps | new | 0.546 |
| 10 | 103.136.185.205:443 | 175 ms | 0.7 ms | 28.53 Mbps | new | 0.505 |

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
