# FreeWave VPN status

- Last run: 2026-12-20 12:25:53 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 273
- Failed VLESS test: 222
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 273
- Successful 1024 KiB download tests: 270
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.201.25:52014 | 48 ms | 3.8 ms | 84.39 Mbps | 2/2 | 0.957 |
| 2 | 173.232.201.34:52014 | 43 ms | 0.1 ms | 77.46 Mbps | new | 0.954 |
| 3 | 173.232.201.61:52014 | 43 ms | 0.0 ms | 76.53 Mbps | new | 0.946 |
| 4 | 173.232.201.34:52014 | 47 ms | 3.3 ms | 81.16 Mbps | 2/2 | 0.944 |
| 5 | 173.232.201.34:52014 | 45 ms | 2.9 ms | 78.57 Mbps | 3/3 | 0.935 |
| 6 | 173.232.201.25:52014 | 56 ms | 2.0 ms | 81.13 Mbps | 3/3 | 0.904 |
| 7 | 176.116.34.16:52014 | 114 ms | 3.1 ms | 31.93 Mbps | 2/2 | 0.467 |
| 8 | 176.116.34.7:52014 | 113 ms | 0.9 ms | 31.24 Mbps | new | 0.466 |
| 9 | 185.122.130.16:52014 | 114 ms | 0.9 ms | 31.41 Mbps | new | 0.466 |
| 10 | 185.122.130.25:52014 | 118 ms | 4.0 ms | 32.34 Mbps | new | 0.464 |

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
