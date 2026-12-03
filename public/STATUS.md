# FreeWave VPN status

- Last run: 2026-12-03 07:34:28 UTC
- TCP candidates: 485
- Tested through Xray: 485
- Passed real HTTPS request through VLESS: 276
- Failed VLESS test: 209
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 276
- Successful 1024 KiB download tests: 223
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 185.95.231.156:443 | 74 ms | 0.6 ms | 41.32 Mbps | 2/2 | 0.873 |
| 2 | 169.40.42.231:443 | 141 ms | 0.3 ms | 44.96 Mbps | new | 0.805 |
| 3 | 169.40.42.90:443 | 146 ms | 2.2 ms | 45.03 Mbps | 2/2 | 0.800 |
| 4 | 169.40.42.231:443 | 119 ms | 29.9 ms | 44.98 Mbps | 3/3 | 0.799 |
| 5 | 169.40.42.74:443 | 131 ms | 44.9 ms | 46.42 Mbps | new | 0.794 |
| 6 | 179e8ft.us3.h1clayd.click:443 | 110 ms | 20.3 ms | 42.41 Mbps | new | 0.786 |
| 7 | 169.40.42.231:443 | 126 ms | 31.3 ms | 43.98 Mbps | new | 0.779 |
| 8 | 169.40.42.202:443 | 118 ms | 27.6 ms | 43.05 Mbps | 3/3 | 0.778 |
| 9 | 149.40.57.135:52014 | 90 ms | 6.5 ms | 36.06 Mbps | new | 0.760 |
| 10 | 167.17.69.171:443 | 98 ms | 2.2 ms | 36.54 Mbps | 2/2 | 0.756 |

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
