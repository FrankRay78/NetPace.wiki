This page maps every speedtest-cli switch, output field and behaviour to what NetPace will offer once every item on [Road to Version 1.0](Road-to-Version-1.0) has shipped. It has two jobs. It checks the 1.0 plan before more issues are drafted from it: a gap that a migrating user would hit with no workaround is a reason to change the plan. It is also the skeleton of the *Migrating from speedtest-cli* guide (item 17). Compiled 29 October 2026.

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
| `--server ID` (repeatable) | high | `--server-id` (item 3), server list file (item 15), `--server-url` (item 1) | Covered once item 3 ships; see decision 1. A fixed set of several servers goes in the list file. |
| `--json` | high | `--json`, `--json-pretty` | Covered, but the fields differ; see *Output*. |
| `--list` | high | `netpace servers` | Covered. Shows IDs once item 3 ships. |
| `--share` | high | none | No equivalent. Mostly used for notifications. Drop. |
| `--secure` | medium | none needed | NetPace works over plain HTTP today. Drop the switch. HTTPS stays Backlog 23. |
| `--bytes` | medium | `-u BytesPerSecond` | Covered. |
| `--csv` | medium | `--csv` | Covered, but the columns differ; see *Output*. |
| `--csv-delimiter` | low | `--csv-delimiter` | Covered. |
| `--csv-header` | low | header on every run today; item 9 | Different model. speedtest-cli prints the header only when asked, then exits. NetPace prints it on every run until item 9 drops it on append. The guide maps "write the header once" to item 9's behaviour. |
| `--no-download`, `--no-upload` | low | same | Covered. NetPace adds `--no-latency`. |
| `--single` | low | `--connections 1` (item 6) | Covered. |
| `--source IP` | rare | source address binding (item 7) | Covered once item 7 ships; see decision 2. |
| `--timeout` | rare | a run time limit, on by default (item 8) | Covered differently: speedtest-cli limits each request, NetPace will limit the whole run. See decision 3. |
| `--mini URL` | rare | LibreSpeed provider (item 14), self-hosted servers (item 16) | Covered in spirit. |
| `--exclude ID` | none seen | none | Drop. |
| `--no-pre-allocate` | none seen | not applicable | Drop. |
| `--version` | — | `--version` | Covered. |

NetPace switches with no speedtest-cli equivalent: `--loop`, `--count`, `--delay`, `--file`, `--file-mode`, `--quiet`, `--fail-on`, `--profile`, `--downloadsize`, `--uploadsize`, `--unit-scale`, `--unit-system`, `--timestamp`, `--diagnostics`, and the 1.0 threshold switches (item 13). These are the case for switching, and the guide leads with the cron line they make shorter.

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
| Server ID | server columns (item 10), where the server has an Ookla ID |
| Sponsor, Server Name | server columns (item 10) |
| Timestamp (UTC, `Z`) | `Timestamp` (ISO 8601 with the local offset) |
| Distance (km) | none |
| Ping (ms) | `LatencyMilliseconds`, plus jitter (item 4) and latency under load (item 5) |
| Download, Upload (bit/s) | `DownloadSpeedBitsPerSecond`, `UploadSpeedBitsPerSecond` |
| Share | none |
| IP Address (**public** IP) | none. NetPace's `IPAddress` is the machine's **local** address, renamed `LocalIPAddress` by item 11 ([#643](https://github.com/FrankRay78/NetPace/issues/643)). The public address was dropped from 1.0; see decision 4. |

The `IP Address` row was the trap: the same column name in both tools, with different meanings. A user carrying a dashboard across would have seen LAN addresses where their public IP used to be, and nothing would have errored. Item 11's rename removes the trap. The guide still says that the public address has no counterpart, and that `LocalIPAddress` is not it.

### JSON

speedtest-cli nests its fields (`download`, `upload`, `ping`, `bytes_sent`, `bytes_received`, `timestamp`, `share`, `server{id, sponsor, name, country, host, url, d, latency}`, `client{ip, isp, country, lat, lon}`). NetPace's JSON is flat (`ServerSponsor`, `ServerLocation`, `ServerUrl`, `LatencyMilliseconds`, `DownloadSpeedBitsPerSecond`, …). Every consumer has to change its field paths anyway, so the differences only matter where a field has no counterpart at all. At 1.0 that is `server.d` (distance), `share`, `client.ip` and `client.isp`. `server.id` comes with item 10, and bytes sent and received with item 12.

## Behaviour

- **Exit codes.** speedtest-cli exits 1 when it cannot fetch its config or server list, or cannot find the requested server, and 0 otherwise, including after a poor or partly failed measurement. NetPace exits non-zero on operational faults, and with `--fail-on` on failed measurements as well. Item 13 adds thresholds. Nothing a script relied on is lost.
- **Server selection.** Both tools pick the lowest-latency server from Ookla's nearby list. NetPace fetches `speedtest-servers.php`, the same list speedtest-cli falls back to.
- **Default output.** speedtest-cli's default is progress text on stdout. NetPace's is a live display. Anyone scripting either one should be using a machine format.
- **Python library users.** These have no switch-level migration. The guide's answer is to run `netpace --json` as a subprocess, or for .NET code to use `NetPace.Core`.

## Decisions

Decided 29 October 2026 and folded into [Road to Version 1.0](Road-to-Version-1.0). Each one reverses an earlier exclusion, and the evidence that reversed it is kept here.

1. **Server by ID: in 1.0 (item 3).** This is the second most-used switch, and the matching lines are nearly all a pinned numeric ID in a cron line. The 1.0 page had rejected IDs because "an ID resolves only when the server is in the nearby subset Ookla returns". But speedtest-cli resolves `--server` the same way: it filters the same nearby list by ID and fails with "No matched servers" otherwise. So every migrating ID user already lives inside that limit. NetPace already fetches that list and reads each server's ID. An ID also resolves the server's sponsor and location, and it is what the server list file (item 15) carries for an Ookla server.
   - Dropped as a result: `--server-name`, a display label for a server named by URL, which had been part of item 1. An ID names its own server, the list file names each entry, and a server named only by URL keeps showing `(Unknown)` because that is all NetPace knows about it. A name option would also invite being read as a lookup by name, which stays rejected: several servers share a name, in different places.
2. **Source address binding: in 1.0 (item 7).** Rare overall, but present in exactly the multi-WAN logging scripts 1.0 is built for, and with no workaround short of routing rules.
3. **A run that always ends: in 1.0 (item 8).** `--timeout` itself is almost unused, but the question behind it matters. Server discovery and the latency probe already give up after 2 seconds. Each download and upload request, though, waits up to .NET's default 100 seconds, so a server that stops responding mid-test can hold a run for tens of minutes. The answer is a limit on the whole run, on by default so that a user who never sets it is still protected, and changeable with a switch. Its default value has to fit the largest profile, and what a run cut short reports are both settled when the issue is drafted.
4. **Public IP and ISP: dropped from 1.0, December 2026.** Item 11 keeps only the rename of `IPAddress` to `LocalIPAddress` ([#643](https://github.com/FrankRay78/NetPace/issues/643)); [#637](https://github.com/FrankRay78/NetPace/issues/637), which carried both, was closed. Working through #637 showed the cost: a lookup to speedtest.net on every logged run, including runs against a self-hosted server meant to stay off the internet, and a timeout to fit every link from a datacentre to a satellite. That is a lot for parity with a field nobody has asked NetPace for, and the trap the decision was really about is fixed by the rename alone. The original reasoning, kept for the record: these describe the connection, not the server. Ookla's config call returns them whichever server is tested, which is where speedtest-cli's "Testing from *ISP* (*IP*)" line comes from, and LibreSpeed has an equivalent lookup. So they do not depend on how the server was chosen. Today's `IPAddress`, the machine's local address, is renamed `LocalIPAddress` at the same time. That breaks anyone reading the `IPAddress` column or field today. One edge case is left for the issue: against a LibreSpeed server on the local network only, that server's lookup sees a LAN address.
