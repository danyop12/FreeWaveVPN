# FreeWave VPN status

- Last run: 2026-12-26 21:57:09 UTC
- TCP candidates: 494
- Tested through Xray: 494
- Passed real HTTPS request through VLESS: 395
- Failed VLESS test: 99
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 395
- Successful 1024 KiB download tests: 374
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 178.93.212.232:52014 | 80 ms | 1.6 ms | 55.57 Mbps | new | 0.978 |
| 2 | 178.93.212.79:52014 | 86 ms | 8.1 ms | 57.39 Mbps | new | 0.964 |
| 3 | 178.93.212.142:52014 | 91 ms | 7.2 ms | 56.73 Mbps | new | 0.944 |
| 4 | 178.93.212.88:52014 | 85 ms | 3.0 ms | 53.97 Mbps | new | 0.944 |
| 5 | 178.93.212.115:52014 | 82 ms | 1.6 ms | 52.52 Mbps | new | 0.942 |
| 6 | 178.93.212.61:52014 | 95 ms | 14.2 ms | 57.57 Mbps | new | 0.933 |
| 7 | 178.93.212.97:52014 | 90 ms | 2.5 ms | 54.22 Mbps | new | 0.932 |
| 8 | 178.93.212.124:52014 | 92 ms | 9.5 ms | 55.41 Mbps | new | 0.926 |
| 9 | 178.93.212.133:52014 | 92 ms | 4.9 ms | 54.22 Mbps | new | 0.921 |
| 10 | 178.93.212.124:52014 | 96 ms | 19.9 ms | 56.31 Mbps | new | 0.913 |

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
