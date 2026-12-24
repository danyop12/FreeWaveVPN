# FreeWave VPN status

- Last run: 2026-12-24 06:15:17 UTC
- TCP candidates: 493
- Tested through Xray: 493
- Passed real HTTPS request through VLESS: 333
- Failed VLESS test: 160
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 333
- Successful 1024 KiB download tests: 307
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 5.161.16.83:443 | 43 ms | 4.7 ms | 84.02 Mbps | new | 0.985 |
| 2 | 5.161.29.23:443 | 47 ms | 0.1 ms | 83.75 Mbps | new | 0.975 |
| 3 | 67.220.95.227:52014 | 48 ms | 2.6 ms | 58.33 Mbps | new | 0.796 |
| 4 | 176.116.33.16:52014 | 92 ms | 1.5 ms | 48.93 Mbps | 2/2 | 0.609 |
| 5 | 40.27.216.7:52014 | 128 ms | 1.8 ms | 29.76 Mbps | 4/4 | 0.444 |
| 6 | 40.27.216.61:52014 | 130 ms | 3.0 ms | 27.27 Mbps | 3/3 | 0.425 |
| 7 | 40.27.216.43:52014 | 133 ms | 11.7 ms | 28.88 Mbps | 3/3 | 0.424 |
| 8 | 173.232.182.124:52014 | 148 ms | 0.7 ms | 25.48 Mbps | new | 0.403 |
| 9 | 173.232.182.142:52014 | 142 ms | 0.1 ms | 24.22 Mbps | 3/3 | 0.400 |
| 10 | 173.232.182.25:52014 | 144 ms | 5.0 ms | 25.10 Mbps | new | 0.399 |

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
