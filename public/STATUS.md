# FreeWave VPN status

- Last run: 2026-12-25 06:09:39 UTC
- TCP candidates: 493
- Tested through Xray: 493
- Passed real HTTPS request through VLESS: 368
- Failed VLESS test: 125
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 368
- Successful 1024 KiB download tests: 345
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 47.251.163.147:443 | 49 ms | 1.1 ms | 71.96 Mbps | new | 0.997 |
| 2 | 45.86.49.7:52014 | 51 ms | 0.4 ms | 66.69 Mbps | 3/3 | 0.943 |
| 3 | 45.43.206.97:52014 | 55 ms | 2.4 ms | 68.02 Mbps | 3/3 | 0.928 |
| 4 | 172.252.128.25:52014 | 53 ms | 2.0 ms | 66.06 Mbps | 2/2 | 0.922 |
| 5 | 172.252.128.43:52014 | 53 ms | 2.0 ms | 64.07 Mbps | 5/5 | 0.908 |
| 6 | 38.145.220.193:443 | 59 ms | 1.4 ms | 67.32 Mbps | new | 0.907 |
| 7 | 172.252.128.25:52014 | 55 ms | 3.8 ms | 65.43 Mbps | 6/6 | 0.905 |
| 8 | 45.43.192.25:52014 | 58 ms | 5.8 ms | 67.25 Mbps | 6/6 | 0.904 |
| 9 | 45.43.206.106:52014 | 55 ms | 2.7 ms | 64.87 Mbps | 2/2 | 0.903 |
| 10 | 45.43.206.70:52014 | 56 ms | 1.6 ms | 63.58 Mbps | new | 0.891 |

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
