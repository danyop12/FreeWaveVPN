# FreeWave VPN status

- Last run: 2026-12-18 05:33:29 UTC
- TCP candidates: 497
- Tested through Xray: 497
- Passed real HTTPS request through VLESS: 262
- Failed VLESS test: 235
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 262
- Successful 1024 KiB download tests: 196
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 23.238.110.6:443 | 56 ms | 4.4 ms | 63.06 Mbps | new | 0.957 |
| 2 | 23.238.110.6:443 | 56 ms | 3.6 ms | 53.30 Mbps | new | 0.878 |
| 3 | 176.126.194.25:52014 | 54 ms | 3.2 ms | 42.04 Mbps | new | 0.793 |
| 4 | 176.126.194.7:52014 | 273 ms | 211.3 ms | 65.74 Mbps | 2/2 | 0.694 |
| 5 | 173.249.207.201:443 | 98 ms | 2.4 ms | 40.48 Mbps | 3/3 | 0.652 |
| 6 | 173.249.207.201:443 | 97 ms | 2.4 ms | 40.21 Mbps | 2/2 | 0.650 |
| 7 | 173.249.207.201:443 | 99 ms | 4.2 ms | 40.19 Mbps | 2/2 | 0.644 |
| 8 | 173.249.207.201:443 | 96 ms | 1.6 ms | 38.36 Mbps | 3/3 | 0.637 |
| 9 | 185.204.92.7:52014 | 122 ms | 14.9 ms | 33.91 Mbps | new | 0.550 |
| 10 | 45.43.206.160:52014 | 114 ms | 1.7 ms | 29.36 Mbps | 2/2 | 0.535 |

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
