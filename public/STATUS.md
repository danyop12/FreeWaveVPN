# FreeWave VPN status

- Last run: 2026-12-29 20:03:32 UTC
- TCP candidates: 487
- Tested through Xray: 487
- Passed real HTTPS request through VLESS: 443
- Failed VLESS test: 44
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 443
- Successful 1024 KiB download tests: 278
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.128.66.32:52014 | 47 ms | 1.7 ms | 81.34 Mbps | 2/2 | 0.916 |
| 2 | 38.114.121.53:52014 | 35 ms | 2.3 ms | 66.49 Mbps | new | 0.890 |
| 3 | 142.214.215.218:52014 | 75 ms | 3.1 ms | 71.88 Mbps | new | 0.769 |
| 4 | 216.152.155.194:52014 | 50 ms | 3.5 ms | 56.08 Mbps | 2/2 | 0.727 |
| 5 | 67.220.73.147:52014 | 56 ms | 25.3 ms | 59.58 Mbps | new | 0.692 |
| 6 | 154.40.137.87:443 | 94 ms | 0.6 ms | 62.40 Mbps | 2/2 | 0.682 |
| 7 | 162.251.60.16:52014 | 141 ms | 95.4 ms | 67.00 Mbps | new | 0.617 |
| 8 | 38.64.138.51:52014 | 53 ms | 7.6 ms | 41.01 Mbps | 2/2 | 0.604 |
| 9 | 178.93.212.61:52014 | 100 ms | 7.9 ms | 44.40 Mbps | new | 0.544 |
| 10 | 178.93.212.106:52014 | 111 ms | 2.6 ms | 42.39 Mbps | 2/2 | 0.527 |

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
