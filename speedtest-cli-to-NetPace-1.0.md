This page maps every speedtest-cli switch, output field and behaviour to what NetPace will offer once every item on [Road to Version 1.0](Road-to-Version-1.0) has shipped. It has two jobs. It checks the 1.0 plan before more issues are drafted from it: a gap that a migrating user would hit with no workaround is a reason to change the plan. It is also the skeleton of the *Migrating from speedtest-cli* guide (item 13). Compiled 29 October 2026.

Sources: speedtest-cli 2.1.3, the final release (`sivel/speedtest-cli` at `22210ca`, archived April 2026); NetPace `main` at `5a5e585`; and GitHub code search on 29 October 2026.

## The bar for changing the plan

A gap goes into 1.0 only if **a common unattended or scripted use of speedtest-cli breaks, and there is no reasonable workaround**. Everything else goes into the guide as "no equivalent" or "do this instead". Full parity is still not the goal.

## How speedtest-cli is actually used

These are GitHub code search hits for the literal text `speedtest-cli --<switch>`, so they count only the switch placed first. Treat them as a ranking, not a measurement. Searching for the switch anywhere in a file inflates every count, because many repositories carry a copy of speedtest-cli's help text.

| Switch | Hits | Switch | Hits |
| --- | --- | --- | --- |
| `--simple` | 1,154 | `--csv` | 94 |
| `--server` | 372 | `--no-download` | 61 |
| `--json` | 294 | `--no-upload` | 40 |
| `--list` | 240 | `--csv-header` | 31 |
| `--share` | 235 | `--source` | 13 |
| `--secure` | 199 | `--single` | 11 |
| `--bytes` | 128 | `--mini` | 8 |
| | | `--timeout` | 4 |
| | | `--exclude`, `--no-pre-allocate` | 0 |

What the matching lines show:

- `--simple` is the common case, and its output is usually parsed as text: `grep Download | awk '{print $2}'`.
- `--server` is nearly always followed by a numeric ID, typically in `speedtest-cli --server 1234 --simple` inside a cron line or alias.
- `--source` shows up in multi-WAN logging scripts, such as one test per uplink appended to its own CSV. It is rare, but it is exactly the 1.0 audience.
- `speedtest.Speedtest(`, the Python module used as a library, has 5,264 hits: more than any switch. Those users call no switch at all, so they are a separate migration path.

## Switches

| speedtest-cli | Uses | NetPace at 1.0 | Status |
| --- | --- | --- | --- |
| `--simple` | high | `--minimal` | Covered, but the text differs; see *Output* below. |
| `--server ID` (repeatable) | high | `--server-url` (item 1), server list file (item 11) | **Gap.** No way to name a server by ID. |
| `--json` | high | `--json`, `--json-pretty` | Covered, but the fields differ; see *Output*. |
| `--list` | high | `netpace servers` | Covered, but it lists URLs, not IDs. |
| `--share` | high | none | No equivalent. Mostly used for notifications. Drop. |
| `--secure` | medium | none needed | NetPace works over plain HTTP today. Drop the switch. HTTPS stays Backlog 23. |
| `--bytes` | medium | `-u BytesPerSecond` | Covered. |
| `--csv` | medium | `--csv` | Covered, but the columns differ; see *Output*. |
| `--csv-delimiter` | low | `--csv-delimiter` | Covered. |
| `--csv-header` | low | header on every run today; item 6 | Different model. speedtest-cli prints the header only when asked, then exits. NetPace prints it on every run until item 6 drops it on append. The guide maps "write the header once" to item 6's behaviour. |
| `--no-download`, `--no-upload` | low | same | Covered. NetPace adds `--no-latency`. |
| `--single` | low | `--connections 1` (item 5) | Covered. |
| `--source IP` | rare | none (Backlog 20) | **Gap.** Rare, but used for exactly the multi-WAN logging case. |
| `--timeout` | rare | none (Backlog 22) | Gap as a switch. Whether NetPace can hang on a stalled server is a separate question; see *Decisions*. |
| `--mini URL` | rare | LibreSpeed provider (item 10), self-hosted servers (item 12) | Covered in spirit. |
| `--exclude ID` | none seen | none | Drop. |
| `--no-pre-allocate` | none seen | not applicable | Drop. |
| `--version` | — | `--version` | Covered. |

NetPace switches with no speedtest-cli equivalent: `--loop`, `--count`, `--delay`, `--file`, `--file-mode`, `--quiet`, `--fail-on`, `--profile`, `--downloadsize`, `--uploadsize`, `--unit-scale`, `--unit-system`, `--timestamp`, `--diagnostics`, and the 1.0 threshold switches (item 9). These are the case for switching, and the guide leads with the cron line they make shorter.

## Output

### `--simple` and `--minimal`

speedtest-cli prints three lines, always in Mbit/s (or Mbyte/s with `--bytes`):

```
Ping: 12.345 ms
Download: 93.12 Mbit/s
Upload: 18.40 Mbit/s
```

NetPace prints one line, auto-scaled: `Latency: 12 ms, Download: 93.12 Mbps, Upload: 18.4 Mbps`. A script that pulls the second word from a `Download:` line breaks twice over: the layout is different, and auto-scaling can switch the unit to Kbps or Gbps. The guide's answer is to parse `--csv` or `--json` instead. For anyone who keeps parsing text, `--unit-scale Mega` pins the unit.

### CSV

| speedtest-cli column | NetPace at 1.0 |
| --- | --- |
| Server ID | none: no server ID anywhere (see *Decisions*) |
| Sponsor, Server Name | server columns (item 7) |
| Timestamp (UTC, `Z`) | `Timestamp` (ISO 8601 with the local offset) |
| Distance (km) | none |
| Ping (ms) | `LatencyMilliseconds`, plus jitter (item 3) and latency under load (item 4) |
| Download, Upload (bit/s) | `DownloadSpeedBitsPerSecond`, `UploadSpeedBitsPerSecond` |
| Share | none |
| IP Address (**public** IP) | `IPAddress` is the machine's **local** address. Public IP is excluded (Backlog 12). |

The `IP Address` row is the trap: the column has the same name in both tools but means something different. A user carrying a dashboard across will see LAN addresses where their public IP used to be, and nothing will error. The guide has to say this plainly whatever is decided.

### JSON

speedtest-cli nests its fields (`download`, `upload`, `ping`, `bytes_sent`, `bytes_received`, `timestamp`, `share`, `server{id, sponsor, name, country, host, url, d, latency}`, `client{ip, isp, country, lat, lon}`). NetPace's JSON is flat (`ServerSponsor`, `ServerLocation`, `ServerUrl`, `LatencyMilliseconds`, `DownloadSpeedBitsPerSecond`, …). Every consumer has to change its field paths anyway, so the differences only matter where a field has no counterpart at all: `server.id`, `server.d`, `share`, `client.isp` and the public `client.ip`. Bytes sent and received are covered by item 8.

## Behaviour

- **Exit codes.** speedtest-cli exits 1 when it cannot fetch its config or server list, or cannot find the requested server, and 0 otherwise, including after a poor or partly failed measurement. NetPace exits non-zero on operational faults, and with `--fail-on` on failed measurements as well. Item 9 adds thresholds. Nothing a script relied on is lost.
- **Server selection.** Both tools pick the lowest-latency server from Ookla's nearby list. NetPace fetches `speedtest-servers.php`, the same list speedtest-cli falls back to.
- **Default output.** speedtest-cli's default is progress text on stdout. NetPace's is a live display. Anyone scripting either one should be using a machine format.
- **Python library users.** These have no switch-level migration. The guide's answer is to run `netpace --json` as a subprocess, or for .NET code to use `NetPace.Core`.

## Decisions

These are candidates for changing the 1.0 plan, judged against the bar above. Each is decided separately and then folded into [Road to Version 1.0](Road-to-Version-1.0).

1. **Server by ID.** This is the second most-used switch, and the matching lines are nearly all a pinned numeric ID in a cron line. The 1.0 page rejects IDs because "an ID resolves only when the server is in the nearby subset Ookla returns". But speedtest-cli resolves `--server` the same way: it filters the same nearby list by ID and fails with "No matched servers" otherwise. So every migrating ID user already lives inside that limit. NetPace already fetches that list and reads each server's ID. Without any ID support, every such user has to find a URL by hand, and `netpace servers` doesn't show IDs to match against.
2. **Source address.** Rare overall, but present in exactly the multi-WAN logging scripts 1.0 is built for, and with no workaround short of routing rules.
3. **A run that never hangs.** `--timeout` itself is almost unused. The real question is whether an unattended NetPace run can stall indefinitely on a server that stops responding, and that has not been checked here. If it can, "schedule and forget" is not yet true, whether or not a switch is added.
4. **Public IP and ISP.** These aren't measured here. The `IP Address` meaning change argues at least for naming the field clearly, even if public IP stays out.
