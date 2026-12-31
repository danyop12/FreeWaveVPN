# FreeWave VPN status

- Last run: 2026-12-31 19:56:25 UTC
- TCP candidates: 469
- Tested through Xray: 469
- Passed real HTTPS request through VLESS: 434
- Failed VLESS test: 35
- Not tested due to limit: 0
- Nodes confirmed by at least 3 separate HTTPS probes: 434
- Successful 1024 KiB download tests: 23
- Nodes geolocated to Albania (AL): 0

## Top nodes from this GitHub Actions run

| # | Server | Median latency | Jitter (MAD) | Download | History | Score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 13.59.179.165:443 | 192 ms | 2.2 ms | 19.97 Mbps | 2/2 | 0.812 |
| 2 | 68.67.199.196:52014 | 188 ms | 3.7 ms | 18.66 Mbps | new | 0.778 |
| 3 | 185.116.173.16:52014 | 209 ms | 1.4 ms | 17.69 Mbps | new | 0.741 |
| 4 | 151.245.168.2:52014 | 187 ms | 42.5 ms | 17.27 Mbps | 2/2 | 0.715 |
| 5 | 95.215.201.7:52014 | 239 ms | 37.2 ms | 17.80 Mbps | 4/4 | 0.712 |
| 6 | 193.151.163.7:52014 | 213 ms | 1.9 ms | 16.40 Mbps | new | 0.703 |
| 7 | 216.106.176.180:52014 | 181 ms | 1.0 ms | 14.48 Mbps | 3/3 | 0.669 |
| 8 | 204.152.198.135:57938 | 309 ms | 104.9 ms | 17.55 Mbps | new | 0.666 |
| 9 | 169.197.141.218:52014 | 242 ms | 27.1 ms | 16.01 Mbps | new | 0.666 |
| 10 | 15.204.73.189:80 | 269 ms | 10.7 ms | 15.03 Mbps | 3/3 | 0.639 |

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
