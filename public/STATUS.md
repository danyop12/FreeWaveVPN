# FreeWave VPN status

- Last run: 2026-12-30 23:42:27 UTC
- TCP candidates: 473
- Tested through Xray: 473
- Passed real HTTPS request through VLESS: 428
- Failed VLESS test: 45
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 428
- Successful 1024 KiB download tests: 419
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.52:52014 | 91 ms | 4.4 ms | 41.00 Mbps | 3/3 | 0.979 |
| 2 | 173.232.182.61:52014 | 87 ms | 0.1 ms | 39.43 Mbps | new | 0.979 |
| 3 | 173.232.182.16:52014 | 89 ms | 0.5 ms | 39.51 Mbps | new | 0.972 |
| 4 | 173.232.182.115:52014 | 89 ms | 1.8 ms | 38.88 Mbps | 2/2 | 0.960 |
| 5 | 173.232.182.133:52014 | 98 ms | 6.2 ms | 40.30 Mbps | 3/3 | 0.947 |
| 6 | 173.232.182.106:52014 | 89 ms | 4.8 ms | 38.11 Mbps | new | 0.945 |
| 7 | 173.232.182.43:52014 | 96 ms | 6.7 ms | 39.56 Mbps | 3/3 | 0.944 |
| 8 | 173.232.182.160:52014 | 89 ms | 4.1 ms | 37.73 Mbps | new | 0.942 |
| 9 | 173.232.182.133:52014 | 96 ms | 0.0 ms | 38.57 Mbps | 5/5 | 0.940 |
| 10 | 173.232.182.142:52014 | 92 ms | 2.7 ms | 37.94 Mbps | new | 0.938 |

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
