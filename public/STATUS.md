# FreeWave VPN status

- Last run: 2026-12-29 07:16:51 UTC
- TCP candidates: 492
- Tested through Xray: 492
- Passed real HTTPS request through VLESS: 357
- Failed VLESS test: 135
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 357
- Successful 1024 KiB download tests: 238
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.61:52014 | 71 ms | 12.7 ms | 69.03 Mbps | new | 0.940 |
| 2 | 173.232.182.133:52014 | 70 ms | 6.7 ms | 60.43 Mbps | 2/2 | 0.885 |
| 3 | 173.232.182.115:52014 | 74 ms | 3.3 ms | 54.28 Mbps | new | 0.829 |
| 4 | 173.232.182.178:52014 | 70 ms | 13.1 ms | 54.54 Mbps | new | 0.828 |
| 5 | 173.232.182.115:52014 | 71 ms | 11.2 ms | 54.12 Mbps | new | 0.823 |
| 6 | 173.232.182.160:52014 | 73 ms | 13.8 ms | 54.30 Mbps | 2/2 | 0.814 |
| 7 | 173.232.182.79:52014 | 78 ms | 20.6 ms | 56.37 Mbps | 2/2 | 0.809 |
| 8 | 173.232.182.142:52014 | 75 ms | 9.1 ms | 52.53 Mbps | 3/3 | 0.803 |
| 9 | 173.232.182.133:52014 | 83 ms | 19.6 ms | 57.17 Mbps | 3/3 | 0.803 |
| 10 | 173.232.182.25:52014 | 75 ms | 8.0 ms | 51.29 Mbps | 4/4 | 0.795 |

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
