# FreeWave VPN status

- Last run: 2027-01-02 18:30:18 UTC
- TCP candidates: 464
- Tested through Xray: 464
- Passed real HTTPS request through VLESS: 438
- Failed VLESS test: 26
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 438
- Successful 1024 KiB download tests: 281
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.43:52014 | 73 ms | 7.7 ms | 68.96 Mbps | 2/2 | 0.947 |
| 2 | 173.232.182.97:52014 | 70 ms | 3.2 ms | 62.06 Mbps | 4/4 | 0.910 |
| 3 | 173.232.182.106:52014 | 71 ms | 8.6 ms | 57.69 Mbps | 5/5 | 0.859 |
| 4 | 173.232.182.106:52014 | 68 ms | 10.2 ms | 56.31 Mbps | 3/3 | 0.859 |
| 5 | 173.232.182.169:52014 | 67 ms | 13.3 ms | 55.34 Mbps | 3/3 | 0.848 |
| 6 | 173.232.182.169:52014 | 69 ms | 14.1 ms | 56.26 Mbps | new | 0.847 |
| 7 | 173.232.182.115:52014 | 63 ms | 3.7 ms | 50.51 Mbps | new | 0.844 |
| 8 | 173.232.182.43:52014 | 66 ms | 2.7 ms | 46.62 Mbps | 4/4 | 0.805 |
| 9 | 173.232.182.124:52014 | 74 ms | 17.7 ms | 53.62 Mbps | 2/2 | 0.803 |
| 10 | 173.232.182.70:52014 | 70 ms | 3.9 ms | 48.99 Mbps | 2/2 | 0.803 |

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
