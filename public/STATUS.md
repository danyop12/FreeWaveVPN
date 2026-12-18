# FreeWave VPN status

- Last run: 2026-12-18 22:06:56 UTC
- TCP candidates: 498
- Tested through Xray: 498
- Passed real HTTPS request through VLESS: 269
- Failed VLESS test: 229
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 269
- Successful 1024 KiB download tests: 236
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 142.214.215.218:52014 | 101 ms | 7.6 ms | 46.74 Mbps | 3/3 | 0.919 |
| 2 | 173.232.182.16:52014 | 78 ms | 5.3 ms | 34.07 Mbps | new | 0.840 |
| 3 | 173.232.182.43:52014 | 82 ms | 1.4 ms | 33.71 Mbps | 2/2 | 0.828 |
| 4 | 38.64.138.241:52014 | 218 ms | 25.9 ms | 46.92 Mbps | new | 0.792 |
| 5 | 173.232.182.160:52014 | 161 ms | 34.7 ms | 39.58 Mbps | new | 0.733 |
| 6 | 5.161.29.23:443 | 111 ms | 2.8 ms | 31.23 Mbps | 3/3 | 0.723 |
| 7 | 5.161.29.23:443 | 116 ms | 10.3 ms | 31.71 Mbps | 3/3 | 0.712 |
| 8 | 178.93.212.160:52014 | 158 ms | 40.9 ms | 33.75 Mbps | new | 0.663 |
| 9 | 173.249.164.25:52014 | 134 ms | 1.5 ms | 28.14 Mbps | new | 0.654 |
| 10 | 38.64.138.149:52014 | 207 ms | 69.2 ms | 35.17 Mbps | new | 0.638 |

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
