# FreeWave VPN status

- Last run: 2026-12-19 12:20:21 UTC
- TCP candidates: 494
- Tested through Xray: 494
- Passed real HTTPS request through VLESS: 234
- Failed VLESS test: 260
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 234
- Successful 1024 KiB download tests: 196
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 176.126.194.43:52014 | 53 ms | 0.4 ms | 74.50 Mbps | 2/2 | 0.986 |
| 2 | 176.126.194.7:52014 | 52 ms | 1.3 ms | 72.02 Mbps | 4/4 | 0.971 |
| 3 | 45.43.192.34:52014 | 52 ms | 0.3 ms | 71.36 Mbps | new | 0.967 |
| 4 | 176.126.194.25:52014 | 57 ms | 2.5 ms | 74.80 Mbps | 2/2 | 0.964 |
| 5 | 176.126.194.25:52014 | 54 ms | 1.4 ms | 72.09 Mbps | new | 0.961 |
| 6 | 176.126.194.34:52014 | 55 ms | 4.4 ms | 72.96 Mbps | new | 0.956 |
| 7 | 176.126.194.25:52014 | 54 ms | 2.5 ms | 70.21 Mbps | 2/2 | 0.942 |
| 8 | 176.126.194.34:52014 | 53 ms | 0.4 ms | 67.83 Mbps | 3/3 | 0.939 |
| 9 | 176.126.194.43:52014 | 54 ms | 2.7 ms | 69.27 Mbps | new | 0.938 |
| 10 | 176.126.194.43:52014 | 56 ms | 3.8 ms | 70.68 Mbps | new | 0.937 |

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
