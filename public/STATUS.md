# FreeWave VPN status

- Last run: 2026-12-05 07:58:06 UTC
- TCP candidates: 484
- Tested through Xray: 484
- Passed real HTTPS request through VLESS: 294
- Failed VLESS test: 190
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 294
- Successful 1024 KiB download tests: 248
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 15.204.97.219:23576 | 63 ms | 4.2 ms | 57.98 Mbps | new | 0.991 |
| 2 | 38.145.220.193:443 | 141 ms | 0.9 ms | 24.18 Mbps | 2/2 | 0.512 |
| 3 | 192.255.149.219:443 | 147 ms | 6.2 ms | 25.20 Mbps | new | 0.511 |
| 4 | 18.144.176.31:443 | 149 ms | 3.2 ms | 24.93 Mbps | 3/3 | 0.510 |
| 5 | 192.255.149.219:443 | 149 ms | 2.1 ms | 23.92 Mbps | new | 0.502 |
| 6 | 192.255.149.219:443 | 152 ms | 4.1 ms | 23.53 Mbps | new | 0.493 |
| 7 | 67.209.184.133:443 | 171 ms | 12.8 ms | 24.72 Mbps | 2/2 | 0.484 |
| 8 | 172.96.192.167:8443 | 166 ms | 0.3 ms | 22.52 Mbps | new | 0.477 |
| 9 | 192.255.149.219:443 | 150 ms | 0.4 ms | 20.04 Mbps | new | 0.465 |
| 10 | 38.145.220.193:443 | 188 ms | 47.8 ms | 24.63 Mbps | new | 0.453 |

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
