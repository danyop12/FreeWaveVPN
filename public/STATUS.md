# FreeWave VPN status

- Last run: 2026-12-10 03:12:24 UTC
- TCP candidates: 466
- Tested through Xray: 466
- Passed real HTTPS request through VLESS: 283
- Failed VLESS test: 183
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 283
- Successful 1024 KiB download tests: 255
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 38.128.66.32:52014 | 146 ms | 50.0 ms | 28.58 Mbps | 3/3 | 0.815 |
| 2 | 185.95.231.156:443 | 164 ms | 5.2 ms | 26.07 Mbps | new | 0.781 |
| 3 | 159.89.87.21:28190 | 147 ms | 0.2 ms | 23.26 Mbps | new | 0.771 |
| 4 | 154.40.137.87:443 | 416 ms | 82.4 ms | 36.31 Mbps | new | 0.770 |
| 5 | 185.95.231.156:443 | 173 ms | 8.4 ms | 24.05 Mbps | 2/2 | 0.736 |
| 6 | 185.95.231.156:443 | 160 ms | 13.8 ms | 22.83 Mbps | 4/4 | 0.730 |
| 7 | 159.89.87.21:28190 | 171 ms | 13.5 ms | 22.41 Mbps | 3/3 | 0.709 |
| 8 | 185.95.231.156:443 | 156 ms | 9.4 ms | 20.63 Mbps | 3/3 | 0.706 |
| 9 | 154.40.137.87:443 | 174 ms | 44.0 ms | 22.88 Mbps | 2/2 | 0.693 |
| 10 | 154.40.137.87:443 | 214 ms | 50.5 ms | 24.89 Mbps | 2/2 | 0.683 |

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
