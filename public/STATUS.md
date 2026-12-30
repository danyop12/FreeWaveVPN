# FreeWave VPN status

- Last run: 2026-12-30 06:38:12 UTC
- TCP candidates: 484
- Tested through Xray: 484
- Passed real HTTPS request through VLESS: 372
- Failed VLESS test: 112
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 372
- Successful 1024 KiB download tests: 354
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.115:52014 | 77 ms | 0.8 ms | 46.63 Mbps | 2/2 | 0.864 |
| 2 | 173.232.182.115:52014 | 76 ms | 0.8 ms | 45.00 Mbps | 2/2 | 0.855 |
| 3 | 162.251.61.146:52014 | 115 ms | 32.8 ms | 58.73 Mbps | new | 0.854 |
| 4 | 173.232.182.43:52014 | 101 ms | 0.0 ms | 45.51 Mbps | 2/2 | 0.789 |
| 5 | 173.232.182.70:52014 | 91 ms | 12.9 ms | 44.35 Mbps | 3/3 | 0.783 |
| 6 | 38.64.138.108:52014 | 119 ms | 59.4 ms | 51.41 Mbps | 3/3 | 0.762 |
| 7 | 173.232.182.115:52014 | 72 ms | 0.5 ms | 33.26 Mbps | 4/4 | 0.760 |
| 8 | 173.232.182.133:52014 | 112 ms | 32.1 ms | 46.49 Mbps | 2/2 | 0.743 |
| 9 | 142.214.215.218:52014 | 108 ms | 11.9 ms | 43.45 Mbps | new | 0.741 |
| 10 | 173.232.182.133:52014 | 120 ms | 49.3 ms | 46.50 Mbps | 4/4 | 0.721 |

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
