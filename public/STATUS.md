# FreeWave VPN status

- Last run: 2026-12-31 06:31:05 UTC
- TCP candidates: 484
- Tested through Xray: 484
- Passed real HTTPS request through VLESS: 393
- Failed VLESS test: 91
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 393
- Successful 1024 KiB download tests: 384
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 23.238.110.6:443 | 56 ms | 0.8 ms | 66.84 Mbps | 4/4 | 0.986 |
| 2 | 172.252.128.16:52014 | 55 ms | 2.8 ms | 62.17 Mbps | 2/2 | 0.950 |
| 3 | 176.126.194.16:52014 | 60 ms | 2.4 ms | 64.86 Mbps | 4/4 | 0.948 |
| 4 | 176.126.194.16:52014 | 65 ms | 7.0 ms | 67.45 Mbps | 2/2 | 0.937 |
| 5 | 45.43.192.79:52014 | 59 ms | 2.8 ms | 63.03 Mbps | 2/2 | 0.933 |
| 6 | 176.126.194.16:52014 | 60 ms | 2.9 ms | 63.33 Mbps | 2/2 | 0.932 |
| 7 | 172.252.128.16:52014 | 57 ms | 2.4 ms | 60.25 Mbps | 2/2 | 0.922 |
| 8 | 176.126.194.34:52014 | 59 ms | 1.6 ms | 60.78 Mbps | 4/4 | 0.920 |
| 9 | 45.43.206.88:52014 | 58 ms | 1.2 ms | 59.93 Mbps | new | 0.919 |
| 10 | 38.145.220.193:443 | 56 ms | 3.5 ms | 59.60 Mbps | 2/2 | 0.918 |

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
