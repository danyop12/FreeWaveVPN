# FreeWave VPN status

- Last run: 2026-12-01 02:16:17 UTC
- TCP candidates: 486
- Tested through Xray: 486
- Passed real HTTPS request through VLESS: 316
- Failed VLESS test: 170
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 316
- Successful 1024 KiB download tests: 294
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 159.89.87.21:28190 | 154 ms | 9.3 ms | 22.74 Mbps | 3/3 | 0.934 |
| 2 | 159.89.87.21:28190 | 181 ms | 10.4 ms | 24.21 Mbps | new | 0.927 |
| 3 | 185.95.231.156:443 | 162 ms | 0.8 ms | 22.58 Mbps | 3/3 | 0.926 |
| 4 | 159.89.87.21:28190 | 156 ms | 3.0 ms | 22.18 Mbps | 6/6 | 0.925 |
| 5 | 159.89.87.21:28190 | 155 ms | 14.7 ms | 22.53 Mbps | 4/4 | 0.924 |
| 6 | 159.89.87.21:28190 | 159 ms | 15.7 ms | 22.73 Mbps | new | 0.921 |
| 7 | 159.89.87.21:28190 | 159 ms | 5.2 ms | 22.05 Mbps | new | 0.914 |
| 8 | 159.89.87.21:28190 | 158 ms | 5.4 ms | 21.94 Mbps | new | 0.914 |
| 9 | 159.89.87.21:28190 | 164 ms | 23.1 ms | 22.70 Mbps | 2/2 | 0.907 |
| 10 | 185.95.231.156:443 | 165 ms | 0.7 ms | 21.17 Mbps | new | 0.889 |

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
