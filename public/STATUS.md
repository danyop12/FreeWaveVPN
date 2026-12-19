# FreeWave VPN status

- Last run: 2026-12-19 05:22:16 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 296
- Failed VLESS test: 199
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 296
- Successful 1024 KiB download tests: 231
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.88:52014 | 78 ms | 0.6 ms | 48.08 Mbps | new | 0.987 |
| 2 | 173.232.182.97:52014 | 80 ms | 5.6 ms | 41.98 Mbps | new | 0.901 |
| 3 | 173.232.182.133:52014 | 106 ms | 21.4 ms | 46.42 Mbps | new | 0.867 |
| 4 | 173.232.182.79:52014 | 107 ms | 34.4 ms | 46.50 Mbps | new | 0.855 |
| 5 | 173.232.182.97:52014 | 114 ms | 42.9 ms | 44.35 Mbps | new | 0.814 |
| 6 | 142.214.215.218:52014 | 115 ms | 12.8 ms | 40.61 Mbps | new | 0.794 |
| 7 | 142.214.215.218:52014 | 112 ms | 14.2 ms | 39.44 Mbps | new | 0.784 |
| 8 | 173.232.182.61:52014 | 174 ms | 38.5 ms | 44.95 Mbps | new | 0.766 |
| 9 | 38.64.138.241:52014 | 125 ms | 41.2 ms | 31.96 Mbps | 2/2 | 0.658 |
| 10 | 188.114.98.0:443 | 136 ms | 18.2 ms | 29.93 Mbps | new | 0.640 |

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
