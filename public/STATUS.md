# FreeWave VPN status

- Last run: 2026-12-08 02:09:14 UTC
- TCP candidates: 471
- Tested through Xray: 471
- Passed real HTTPS request through VLESS: 270
- Failed VLESS test: 201
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 270
- Successful 1024 KiB download tests: 229
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 18.144.176.31:443 | 104 ms | 9.8 ms | 121.39 Mbps | 5/5 | 0.808 |
| 2 | 38.145.220.193:443 | 67 ms | 10.2 ms | 61.74 Mbps | 4/4 | 0.599 |
| 3 | 38.145.220.193:443 | 65 ms | 2.0 ms | 56.84 Mbps | 3/3 | 0.597 |
| 4 | 38.145.220.193:443 | 72 ms | 8.4 ms | 51.25 Mbps | new | 0.541 |
| 5 | 18.144.176.31:443 | 42 ms | 2.4 ms | 18.14 Mbps | new | 0.524 |
| 6 | 15.204.97.219:23576 | 89 ms | 0.9 ms | 39.29 Mbps | 2/2 | 0.468 |
| 7 | 148.135.86.162:10000 | 696 ms | 114.7 ms | 60.90 Mbps | 2/2 | 0.423 |
| 8 | 18.144.176.31:443 | 98 ms | 20.1 ms | 29.57 Mbps | 2/2 | 0.387 |
| 9 | 179.254.92.134:443 | 183 ms | 4.1 ms | 14.38 Mbps | 2/2 | 0.281 |
| 10 | 104.20.0.89:2053 | 96 ms | 1.9 ms | not measured | new | 0.279 |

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
