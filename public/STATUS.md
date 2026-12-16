# FreeWave VPN status

- Last run: 2026-12-16 08:45:12 UTC
- TCP candidates: 490
- Tested through Xray: 490
- Passed real HTTPS request through VLESS: 185
- Failed VLESS test: 305
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 185
- Successful 1024 KiB download tests: 141
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.29.23:443 | 20 ms | 0.7 ms | 130.38 Mbps | new | 0.868 |
| 2 | 5.161.29.23:443 | 30 ms | 9.1 ms | 169.55 Mbps | 2/2 | 0.860 |
| 3 | 185.95.231.156:443 | 52 ms | 1.6 ms | 67.31 Mbps | 2/2 | 0.479 |
| 4 | 207.244.243.12:443 | 145 ms | 16.0 ms | 30.65 Mbps | 3/3 | 0.276 |
| 5 | 207.244.243.12:443 | 159 ms | 14.9 ms | 31.06 Mbps | 2/2 | 0.275 |
| 6 | 159.89.87.21:28190 | 54 ms | 1.9 ms | 4.98 Mbps | new | 0.271 |
| 7 | 188.114.98.0:443 | 66 ms | 10.0 ms | 12.62 Mbps | new | 0.262 |
| 8 | 188.114.98.0:443 | 67 ms | 2.5 ms | 8.15 Mbps | new | 0.260 |
| 9 | 82.148.230.249:443 | 201 ms | 18.1 ms | 28.02 Mbps | new | 0.258 |
| 10 | 188.114.98.0:443 | 68 ms | 4.9 ms | 7.79 Mbps | new | 0.253 |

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
