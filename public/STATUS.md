# FreeWave VPN status

- Last run: 2026-12-13 04:37:19 UTC
- TCP candidates: 477
- Tested through Xray: 477
- Passed real HTTPS request through VLESS: 304
- Failed VLESS test: 173
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 304
- Successful 1024 KiB download tests: 259
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 47.253.226.114:443 | 27 ms | 0.5 ms | 93.81 Mbps | new | 0.998 |
| 2 | 185.95.231.156:443 | 70 ms | 6.0 ms | 68.20 Mbps | 3/3 | 0.653 |
| 3 | 159.89.87.21:28190 | 56 ms | 1.8 ms | 75.14 Mbps | 1/2 | 0.640 |
| 4 | 185.95.231.156:443 | 67 ms | 4.5 ms | 64.13 Mbps | 4/4 | 0.637 |
| 5 | 185.95.231.156:443 | 72 ms | 2.9 ms | 58.18 Mbps | 2/2 | 0.598 |
| 6 | 38.125.120.177:443 | 76 ms | 5.0 ms | 46.60 Mbps | new | 0.521 |
| 7 | 45.144.112.55:443 | 132 ms | 8.7 ms | 48.77 Mbps | new | 0.488 |
| 8 | 38.91.101.135:52014 | 73 ms | 0.1 ms | 35.00 Mbps | 2/2 | 0.466 |
| 9 | 38.91.101.196:52014 | 73 ms | 0.3 ms | 32.30 Mbps | 3/3 | 0.450 |
| 10 | 45.144.112.55:443 | 198 ms | 31.6 ms | 45.15 Mbps | new | 0.435 |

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
