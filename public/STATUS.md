# FreeWave VPN status

- Last run: 2026-12-28 06:46:17 UTC
- TCP candidates: 486
- Tested through Xray: 486
- Passed real HTTPS request through VLESS: 312
- Failed VLESS test: 174
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 312
- Successful 1024 KiB download tests: 165
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.124:52014 | 77 ms | 5.0 ms | 46.38 Mbps | new | 0.972 |
| 2 | 173.232.182.133:52014 | 78 ms | 0.6 ms | 44.24 Mbps | new | 0.952 |
| 3 | 173.232.182.52:52014 | 83 ms | 11.6 ms | 46.83 Mbps | 3/3 | 0.947 |
| 4 | 173.232.182.133:52014 | 78 ms | 8.8 ms | 45.09 Mbps | 2/2 | 0.945 |
| 5 | 173.232.182.52:52014 | 79 ms | 3.7 ms | 44.30 Mbps | 2/2 | 0.943 |
| 6 | 173.232.182.7:52014 | 114 ms | 23.5 ms | 44.29 Mbps | 2/2 | 0.838 |
| 7 | 173.232.182.25:52014 | 113 ms | 31.9 ms | 42.45 Mbps | 3/3 | 0.810 |
| 8 | 67.220.73.147:52014 | 106 ms | 18.6 ms | 30.09 Mbps | 3/3 | 0.688 |
| 9 | 173.249.164.34:52014 | 136 ms | 11.1 ms | 31.48 Mbps | 2/2 | 0.670 |
| 10 | 185.215.133.16:52014 | 169 ms | 5.6 ms | 33.44 Mbps | new | 0.668 |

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
