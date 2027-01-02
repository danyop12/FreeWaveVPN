# FreeWave VPN status

- Last run: 2027-01-02 06:28:19 UTC
- TCP candidates: 463
- Tested through Xray: 463
- Passed real HTTPS request through VLESS: 371
- Failed VLESS test: 92
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 371
- Successful 1024 KiB download tests: 351
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.29.23:443 | 20 ms | 1.3 ms | 174.18 Mbps | 5/5 | 0.991 |
| 2 | 5.161.29.23:443 | 21 ms | 1.4 ms | 143.40 Mbps | new | 0.875 |
| 3 | 185.230.230.16:52014 | 26 ms | 1.3 ms | 157.46 Mbps | new | 0.870 |
| 4 | 216.106.176.28:52014 | 29 ms | 1.1 ms | 115.94 Mbps | new | 0.713 |
| 5 | 100.62.176.71:443 | 34 ms | 1.8 ms | 118.28 Mbps | new | 0.688 |
| 6 | 38.107.226.140:52014 | 23 ms | 0.9 ms | 88.79 Mbps | new | 0.681 |
| 7 | 107.21.127.129:52784 | 33 ms | 3.0 ms | 114.06 Mbps | new | 0.678 |
| 8 | 23.154.136.150:52014 | 27 ms | 1.1 ms | 85.06 Mbps | new | 0.635 |
| 9 | 38.107.226.42:52014 | 32 ms | 5.8 ms | 99.38 Mbps | new | 0.626 |
| 10 | 67.220.95.130:52014 | 28 ms | 2.9 ms | 71.11 Mbps | new | 0.570 |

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
