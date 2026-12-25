# FreeWave VPN status

- Last run: 2026-12-25 13:55:36 UTC
- TCP candidates: 498
- Tested through Xray: 498
- Passed real HTTPS request through VLESS: 450
- Failed VLESS test: 48
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 450
- Successful 1024 KiB download tests: 433
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 176.126.194.43:52014 | 51 ms | 0.1 ms | 72.29 Mbps | 3/3 | 0.999 |
| 2 | 176.126.194.43:52014 | 52 ms | 0.4 ms | 71.17 Mbps | 3/3 | 0.980 |
| 3 | 176.126.192.7:52014 | 54 ms | 2.4 ms | 71.13 Mbps | 2/2 | 0.968 |
| 4 | 176.126.194.34:52014 | 54 ms | 4.4 ms | 72.35 Mbps | 3/3 | 0.967 |
| 5 | 176.126.194.34:52014 | 53 ms | 1.1 ms | 68.90 Mbps | 3/3 | 0.958 |
| 6 | 45.43.192.34:52014 | 55 ms | 2.1 ms | 70.51 Mbps | 2/2 | 0.958 |
| 7 | 45.43.192.43:52014 | 53 ms | 2.1 ms | 69.10 Mbps | 5/5 | 0.957 |
| 8 | 176.126.194.7:52014 | 52 ms | 2.7 ms | 68.58 Mbps | 6/6 | 0.955 |
| 9 | 176.126.194.43:52014 | 55 ms | 2.7 ms | 70.34 Mbps | new | 0.953 |
| 10 | 23.238.110.6:443 | 53 ms | 2.1 ms | 68.31 Mbps | 2/2 | 0.949 |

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
