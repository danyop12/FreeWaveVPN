# FreeWave VPN status

- Last run: 2026-12-23 23:03:47 UTC
- TCP candidates: 492
- Tested through Xray: 492
- Passed real HTTPS request through VLESS: 350
- Failed VLESS test: 142
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 350
- Successful 1024 KiB download tests: 342
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.201.7:52014 | 46 ms | 1.5 ms | 74.18 Mbps | 3/3 | 0.922 |
| 2 | aws18-b40e.ir-learn.com:443 | 56 ms | 8.4 ms | 84.39 Mbps | new | 0.921 |
| 3 | 173.232.201.61:52014 | 45 ms | 1.6 ms | 71.43 Mbps | 3/3 | 0.910 |
| 4 | 173.232.201.34:52014 | 59 ms | 0.4 ms | 78.14 Mbps | 4/4 | 0.885 |
| 5 | 188.208.51.7:52014 | 57 ms | 8.5 ms | 79.26 Mbps | 2/2 | 0.884 |
| 6 | 173.232.201.34:52014 | 56 ms | 5.7 ms | 73.25 Mbps | 3/3 | 0.855 |
| 7 | 188.208.51.7:52014 | 55 ms | 7.8 ms | 72.80 Mbps | 3/3 | 0.852 |
| 8 | 15.204.73.189:80 | 79 ms | 24.6 ms | 47.20 Mbps | new | 0.592 |
| 9 | 185.122.130.16:52014 | 116 ms | 3.5 ms | 31.94 Mbps | 4/4 | 0.470 |
| 10 | 185.122.130.25:52014 | 113 ms | 1.1 ms | 30.97 Mbps | 3/3 | 0.470 |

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
