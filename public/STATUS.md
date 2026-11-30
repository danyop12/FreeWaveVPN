# FreeWave VPN status

- Last run: 2026-11-30 08:34:52 UTC
- TCP candidates: 403
- Tested through Xray: 403
- Passed real HTTPS request through VLESS: 185
- Failed VLESS test: 218
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 185
- Successful 1024 KiB download tests: 120
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 188.114.98.0:443 | 267 ms | 2.1 ms | 36.94 Mbps | new | 0.837 |
| 2 | 188.114.98.0:443 | 263 ms | 1.8 ms | 35.89 Mbps | new | 0.824 |
| 3 | 185.95.231.156:443 | 212 ms | 3.4 ms | 16.14 Mbps | new | 0.562 |
| 4 | 185.95.231.156:443 | 225 ms | 19.1 ms | 17.17 Mbps | 2/2 | 0.558 |
| 5 | 169.40.42.89:443 | 229 ms | 11.8 ms | 15.56 Mbps | 4/4 | 0.535 |
| 6 | 169.40.42.231:443 | 280 ms | 3.6 ms | 16.68 Mbps | 2/2 | 0.528 |
| 7 | 169.40.42.89:443 | 262 ms | 38.6 ms | 15.38 Mbps | 5/5 | 0.500 |
| 8 | 169.40.42.202:443 | 276 ms | 8.1 ms | 14.51 Mbps | 5/5 | 0.495 |
| 9 | 169.40.42.168:443 | 230 ms | 4.2 ms | 12.37 Mbps | 5/5 | 0.492 |
| 10 | 169.40.42.229:443 | 317 ms | 29.4 ms | 15.71 Mbps | 3/3 | 0.488 |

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
