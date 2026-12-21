# FreeWave VPN status

- Last run: 2026-12-21 05:48:27 UTC
- TCP candidates: 495
- Tested through Xray: 495
- Passed real HTTPS request through VLESS: 284
- Failed VLESS test: 211
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 284
- Successful 1024 KiB download tests: 221
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.160:52014 | 103 ms | 25.4 ms | 47.77 Mbps | 2/2 | 0.919 |
| 2 | 173.232.182.16:52014 | 99 ms | 25.2 ms | 45.69 Mbps | 4/4 | 0.903 |
| 3 | 173.232.182.115:52014 | 108 ms | 32.3 ms | 47.90 Mbps | new | 0.902 |
| 4 | 173.232.182.88:52014 | 112 ms | 40.1 ms | 44.49 Mbps | 2/2 | 0.851 |
| 5 | 173.232.182.61:52014 | 192 ms | 45.3 ms | 47.20 Mbps | new | 0.797 |
| 6 | 142.214.215.218:52014 | 128 ms | 36.4 ms | 39.70 Mbps | 3/3 | 0.773 |
| 7 | 173.232.182.160:52014 | 100 ms | 23.6 ms | 30.83 Mbps | 3/3 | 0.732 |
| 8 | 173.232.182.160:52014 | 103 ms | 29.3 ms | 30.93 Mbps | 3/3 | 0.722 |
| 9 | 173.249.164.7:52014 | 122 ms | 0.5 ms | 31.34 Mbps | new | 0.720 |
| 10 | 173.232.182.133:52014 | 105 ms | 28.6 ms | 29.23 Mbps | 2/2 | 0.698 |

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
