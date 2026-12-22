# FreeWave VPN status

- Last run: 2026-12-22 14:11:12 UTC
- TCP candidates: 492
- Tested through Xray: 492
- Passed real HTTPS request through VLESS: 254
- Failed VLESS test: 238
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 254
- Successful 1024 KiB download tests: 242
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.29.23:443 | 22 ms | 1.1 ms | 130.70 Mbps | new | 0.993 |
| 2 | 5.161.16.83:443 | 24 ms | 2.0 ms | 127.42 Mbps | 2/2 | 0.954 |
| 3 | 5.161.29.23:443 | 56 ms | 2.1 ms | 130.66 Mbps | new | 0.814 |
| 4 | 172.111.38.93:52014 | 36 ms | 1.7 ms | 67.07 Mbps | new | 0.612 |
| 5 | 173.232.186.7:52014 | 78 ms | 2.6 ms | 66.91 Mbps | 3/3 | 0.512 |
| 6 | 185.155.103.207:52014 | 74 ms | 7.5 ms | 67.02 Mbps | 3/3 | 0.509 |
| 7 | 173.232.186.7:52014 | 58 ms | 1.9 ms | 54.89 Mbps | 3/3 | 0.491 |
| 8 | 178.93.212.7:52014 | 125 ms | 4.7 ms | 36.34 Mbps | new | 0.351 |
| 9 | 40.27.216.79:52014 | 132 ms | 17.4 ms | 36.13 Mbps | new | 0.336 |
| 10 | 67.220.73.115:52014 | 114 ms | 1.1 ms | 30.24 Mbps | new | 0.335 |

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
