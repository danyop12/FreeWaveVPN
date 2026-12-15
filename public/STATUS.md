# FreeWave VPN status

- Last run: 2026-12-15 14:06:12 UTC
- TCP candidates: 477
- Tested through Xray: 477
- Passed real HTTPS request through VLESS: 220
- Failed VLESS test: 257
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 220
- Successful 1024 KiB download tests: 186
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 15.204.97.219:23576 | 49 ms | 0.4 ms | 78.94 Mbps | 2/2 | 0.999 |
| 2 | 15.204.97.216:23576 | 61 ms | 10.8 ms | 22.94 Mbps | new | 0.528 |
| 3 | 38.145.220.193:443 | 128 ms | 5.5 ms | 26.89 Mbps | 5/5 | 0.446 |
| 4 | 38.145.220.193:443 | 128 ms | 0.8 ms | 25.77 Mbps | 3/3 | 0.443 |
| 5 | 38.76.150.25:443 | 140 ms | 4.2 ms | 22.62 Mbps | new | 0.408 |
| 6 | 38.145.220.193:443 | 125 ms | 9.1 ms | 8.47 Mbps | 3/3 | 0.316 |
| 7 | 207.244.243.12:443 | 273 ms | 19.3 ms | 14.81 Mbps | 3/3 | 0.297 |
| 8 | 38.128.66.32:52014 | 256 ms | 1.5 ms | 12.71 Mbps | 4/4 | 0.295 |
| 9 | 38.128.66.32:52014 | 259 ms | 12.7 ms | 13.02 Mbps | 3/3 | 0.290 |
| 10 | 185.95.231.156:443 | 270 ms | 3.2 ms | 12.50 Mbps | 2/2 | 0.289 |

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
