# FreeWave VPN status

- Last run: 2027-01-01 07:03:05 UTC
- TCP candidates: 477
- Tested through Xray: 477
- Passed real HTTPS request through VLESS: 348
- Failed VLESS test: 129
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 348
- Successful 1024 KiB download tests: 332
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 173.232.182.115:52014 | 67 ms | 3.7 ms | 56.38 Mbps | 4/4 | 0.985 |
| 2 | 173.232.182.133:52014 | 69 ms | 1.3 ms | 56.06 Mbps | 2/2 | 0.976 |
| 3 | 173.232.182.178:52014 | 66 ms | 4.2 ms | 54.04 Mbps | new | 0.965 |
| 4 | 173.232.182.16:52014 | 74 ms | 6.5 ms | 56.70 Mbps | 3/3 | 0.954 |
| 5 | 173.232.182.142:52014 | 75 ms | 7.3 ms | 52.02 Mbps | 4/4 | 0.905 |
| 6 | 173.232.182.25:52014 | 77 ms | 11.1 ms | 52.58 Mbps | 2/2 | 0.897 |
| 7 | 173.232.182.79:52014 | 70 ms | 2.0 ms | 48.08 Mbps | new | 0.895 |
| 8 | 173.232.182.52:52014 | 75 ms | 13.1 ms | 51.01 Mbps | 2/2 | 0.886 |
| 9 | 173.232.182.88:52014 | 74 ms | 9.4 ms | 49.80 Mbps | 5/5 | 0.884 |
| 10 | 173.232.182.106:52014 | 72 ms | 6.8 ms | 46.33 Mbps | 3/3 | 0.861 |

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
