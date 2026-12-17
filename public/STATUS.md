# FreeWave VPN status

- Last run: 2026-12-17 06:02:40 UTC
- TCP candidates: 489
- Tested through Xray: 489
- Passed real HTTPS request through VLESS: 197
- Failed VLESS test: 292
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 197
- Successful 1024 KiB download tests: 152
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 23.238.110.6:443 | 53 ms | 0.8 ms | 62.89 Mbps | 2/2 | 0.998 |
| 2 | 38.145.220.193:443 | 53 ms | 2.0 ms | 60.96 Mbps | 2/2 | 0.977 |
| 3 | 176.126.194.7:52014 | 54 ms | 1.7 ms | 56.29 Mbps | new | 0.930 |
| 4 | 23.238.110.6:443 | 65 ms | 13.0 ms | 61.07 Mbps | new | 0.904 |
| 5 | us-lax-01.822997.xyz:50011 | 98 ms | 1.3 ms | 44.88 Mbps | new | 0.703 |
| 6 | 176.126.194.7:52014 | 260 ms | 201.7 ms | 60.62 Mbps | 2/2 | 0.676 |
| 7 | 45.43.206.160:52014 | 94 ms | 1.3 ms | 33.56 Mbps | 2/2 | 0.611 |
| 8 | 169.197.142.126:52014 | 123 ms | 0.1 ms | 27.16 Mbps | new | 0.517 |
| 9 | 104.25.140.242:443 | 113 ms | 5.5 ms | 25.24 Mbps | new | 0.505 |
| 10 | 92.113.194.7:52014 | 172 ms | 3.7 ms | 25.44 Mbps | new | 0.462 |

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
