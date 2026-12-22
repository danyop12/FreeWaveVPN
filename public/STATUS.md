# FreeWave VPN status

- Last run: 2026-12-22 00:43:08 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 279
- Failed VLESS test: 216
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 279
- Successful 1024 KiB download tests: 269
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 176.116.33.7:52014 | 56 ms | 2.2 ms | 64.48 Mbps | 4/4 | 0.994 |
| 2 | 173.232.186.7:52014 | 59 ms | 1.8 ms | 56.80 Mbps | 4/4 | 0.915 |
| 3 | 178.93.212.142:52014 | 121 ms | 2.1 ms | 35.98 Mbps | 3/3 | 0.594 |
| 4 | 40.27.216.43:52014 | 142 ms | 28.4 ms | 40.72 Mbps | 3/3 | 0.591 |
| 5 | 40.27.216.25:52014 | 121 ms | 2.9 ms | 34.08 Mbps | new | 0.578 |
| 6 | 178.93.212.52:52014 | 130 ms | 2.8 ms | 33.84 Mbps | new | 0.566 |
| 7 | 178.93.212.52:52014 | 130 ms | 3.5 ms | 32.66 Mbps | 2/2 | 0.555 |
| 8 | 178.93.212.7:52014 | 139 ms | 13.3 ms | 32.60 Mbps | new | 0.536 |
| 9 | 40.27.216.7:52014 | 128 ms | 18.6 ms | 31.66 Mbps | 3/3 | 0.534 |
| 10 | 40.27.216.7:52014 | 138 ms | 22.0 ms | 32.56 Mbps | new | 0.530 |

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
