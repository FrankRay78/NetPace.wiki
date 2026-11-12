This page is the release plan for NetPace 1.0: who it is for, the one promise it makes, what is in it, what is deliberately not, and what tagging 1.0 changes. It exists to say no. The detail behind each item stays where it is, in the [Consolidated Backlog](NetPace-Consolidated-Backlog) and the [Terminal Experience Direction](Terminal-Experience-Direction); this page holds only the decision. The open findings from the two standing audits are ranked against this plan in [Road to Version 1.0 - Cleanup items](Road-to-Version-1.0-Cleanup-items). Last reviewed 29 October 2026, after the [speedtest-cli mapping](speedtest-cli-to-NetPace-1.0). Issue links updated 12 November 2026.

## Who 1.0 is for

Someone who wants to know how their internet connection performs over days and weeks, not just once. They run a speed test on a schedule from a machine that is always on: a Raspberry Pi or home server in a homelab, or a small box in a branch office. They log the results, graph them, and want to hear when the line falls short. Some also run a test server of their own on the network, so they can tell a problem inside the house from a problem with the line. Many of them do this today with `speedtest-cli`, which was archived in April 2026 and whose Homebrew formula is disabled on 18 January 2027, so they are choosing what to switch to.

It is not, for 1.0, the person who wants a polished one-off test in a terminal. That space now has several tools, and a browser test serves most of those people better. It is not the IoT, fleet or MSP audiences either, which stay parked in the backlog. Those users are welcome; they are not who 1.0 is built for.

NetPace will always be free. What 1.0 is after is real users running it in production, which is the measure of whether the project's agentic development delivers software people rely on. The maintainer's own home network is the first such deployment.

## The promise

**NetPace is the speed test you can install, schedule and forget, and trust what it logs.**

That sentence opens the README, and every item below exists to make it true.

## What 1.0 contains

In build order. Each item is one row or one E-number elsewhere, and becomes one issue unless it names issues already raised.

| Order | Item | Source | Why it is in |
| --- | --- | --- | --- |
| 1 | The small fixes already on the board: a completed run ends on its result, latency on the server line, and `--server` renamed `--server-url`. | [#450](https://github.com/FrankRay78/NetPace/issues/450), [#451](https://github.com/FrankRay78/NetPace/issues/451), [#452](https://github.com/FrankRay78/NetPace/issues/452), [#449](https://github.com/FrankRay78/NetPace/issues/449) | Already drafted, and the rename is pre-1.0 work by definition. It makes room for `--server-id` beside `--server-url`, where a bare `--server` would read as either. |
| 2 | Output that a log can rely on: file output without a byte-order mark, and CSV text fields escaped properly. | [#447](https://github.com/FrankRay78/NetPace/issues/447), [#460](https://github.com/FrankRay78/NetPace/issues/460) | A log that a later tool cannot parse is worse than no log. |
| 3 | Naming a server by Ookla ID: `--server-id`, resolved against Ookla's nearby list with a clear error when the server is not in it, and each server's ID shown by `netpace servers`. | [Mapping](speedtest-cli-to-NetPace-1.0), decision 1 | It is speedtest-cli's second most-used switch, nearly always a pinned ID in a cron line. speedtest-cli resolves an ID against the same nearby list, so migrating users already live with that limit. An ID also resolves the server's sponsor and location, which a URL cannot. |
| 4 | Jitter. | Backlog 24, [#454](https://github.com/FrankRay78/NetPace/issues/454), [#456](https://github.com/FrankRay78/NetPace/issues/456) | Every comparable tool reports it; a user switching would notice its absence. |
| 5 | Latency under load, measured in `NetPace.Core` and reported in every output format. | Backlog 26, Direction E5, [#458](https://github.com/FrankRay78/NetPace/issues/458), [#456](https://github.com/FrankRay78/NetPace/issues/456), [#525](https://github.com/FrankRay78/NetPace/issues/525), [#526](https://github.com/FrankRay78/NetPace/issues/526), [#527](https://github.com/FrankRay78/NetPace/issues/527), [#540](https://github.com/FrankRay78/NetPace/issues/540) | Ookla's own CLI, `speedtest-go` and `fast-cli` already report it. It gets NetPace to the start line rather than past it. |
| 6 | Choosing the number of connections: `--connections` from 1 to 32 overrides the profile's count, and `--connections 1` is a single-connection test. | Backlog 21, [#461](https://github.com/FrankRay78/NetPace/issues/461) | The load decides what latency under load shows, and a user tuning their router has to repeat a test at the same load. It also replaces `speedtest-cli --single`. |
| 7 | Binding to a source address, so a test runs over a chosen network connection. | Backlog 20, [mapping](speedtest-cli-to-NetPace-1.0) decision 2 | A machine with more than one uplink logs each one separately, which is how speedtest-cli's `--source` is used in practice. There is no workaround short of routing rules. |
| 8 | A limit on how long a run can take: on by default, and changeable with a switch. | Backlog 22, [mapping](speedtest-cli-to-NetPace-1.0) decision 3, [#523](https://github.com/FrankRay78/NetPace/issues/523), [#524](https://github.com/FrankRay78/NetPace/issues/524), [#533](https://github.com/FrankRay78/NetPace/issues/533), [#534](https://github.com/FrankRay78/NetPace/issues/534), [#549](https://github.com/FrankRay78/NetPace/issues/549), [#555](https://github.com/FrankRay78/NetPace/issues/555) | Today each download and upload request waits up to 100 seconds, so a server that stops responding can hold a scheduled run for tens of minutes. "Schedule and forget" needs a run that always ends, including for a user who never sets the switch. |
| 9 | Appending to a log without repeating the CSV header. | Backlog 14, [#463](https://github.com/FrankRay78/NetPace/issues/463), [#548](https://github.com/FrankRay78/NetPace/issues/548) | A scheduled run that appends to one file, with `>>` or with `--file`, writes the header every time today. |
| 10 | Which server and which machine each result came from: server columns in CSV, including the Ookla ID where there is one, and a device label with custom fields in CSV and JSON. | Backlog 11, 15, [#464](https://github.com/FrankRay78/NetPace/issues/464) | A log gathered from several machines, or across server changes, cannot be read without them. |
| 11 | Public IP address and ISP in CSV and JSON, and the existing `IPAddress` field renamed `LocalIPAddress`. | Backlog 12, [mapping](speedtest-cli-to-NetPace-1.0) decision 4 | Both describe the connection, not the server, so they are reported however the server was chosen. A log kept over weeks uses them to spot an ISP or address change. speedtest-cli's `IP Address` column is the public address; the rename stops a migrated dashboard from reading the LAN address in its place. |
| 12 | Bytes sent and received in CSV and JSON. | Backlog 13 | Shows what a schedule costs on a capped or metered line. |
| 13 | Threshold exit codes: `--min-download`, `--min-upload` and `--max-latency`. | Backlog 25, [#556](https://github.com/FrankRay78/NetPace/issues/556) | Turns a scheduled run into a check that cron, systemd or a monitoring tool can act on. |
| 14 | A LibreSpeed provider: the speed test runs against a LibreSpeed server, the open-source server anyone can host. | Backlog 27, Direction E14, [#537](https://github.com/FrankRay78/NetPace/issues/537), [#551](https://github.com/FrankRay78/NetPace/issues/551) | Without it, testing against your own server means running Ookla's server software. With it, NetPace no longer depends only on Ookla's endpoints. |
| 15 | A server list file: point NetPace at a file of servers, Ookla or LibreSpeed, each entry carrying its name and, for an Ookla server, its ID, and NetPace chooses among them as it does from Ookla's list. | Backlog 16 | A monitoring setup wants a fixed set of servers to compare over time, including its own, and a run that needs no discovery call. It is also where a self-hosted server gets a name. |
| 16 | Self-hosted test servers: supported Docker Compose setups for a LibreSpeed server and for an OoklaServer, documented and checked against NetPace in CI. | New | Gives the user a server on their own network in one command. LibreSpeed is the officially supported one; the OoklaServer setup stays a local build from Ookla's own download. |
| 17 | A *Migrating from speedtest-cli* guide, built on the [mapping](speedtest-cli-to-NetPace-1.0): each switch and output field mapped to NetPace, the fields that keep a name but change meaning, and a ported cron line. | Backlog 6 | The moment of switching is where users are lost. Full parity is not the goal; a guide that makes the switch take minutes is. |
| 18 | A *Running NetPace unattended* guide: a cron entry and a systemd timer, appending to a log, alerting on a threshold, keeping a schedule within a data cap with `--profile`, and testing against a self-hosted server. Written from the maintainer's own Raspberry Pi deployment. | New | Shows the main use case working end to end, on real hardware. |
| 19 | A README that opens with the promise, single binary and no Docker, the one-line installs, and links to both guides, with a screen recording of a real usage scenario in place of the screenshot. The recording is generated from a script in the repository, so it can be re-recorded whenever the output changes. | Backlog 7, Direction E13 | The current README sells a one-off test, and its screenshot is from August 2025. A recording shows what NetPace does faster than any text, and one that can be regenerated never goes stale. |
| 20 | A pass over the public surface before tagging: option names, CSV and JSON fields, `NetPace.Core` members. | This page, [#457](https://github.com/FrankRay78/NetPace/issues/457), [#462](https://github.com/FrankRay78/NetPace/issues/462), [#495](https://github.com/FrankRay78/NetPace/issues/495) | Everything is frozen at the tag; see below. |

Already shipped and part of the case for switching: one-line installs through Homebrew, winget and `dotnet tool`; Native AOT binaries for Linux, Windows and macOS on x64 and ARM64; numbers-only CSV and JSON; data-capped profiles; and `--loop`, `--count`, `--delay`, `--file` and `--fail-on`.

## What 1.0 does not contain

Named so that nobody re-argues it. Each may be worth doing; none is needed for someone to switch.

- The "how it feels" verdict, the live graph and the result card. Direction E4 and E6 to E8. Research in October 2026 found the terminal grade-and-dashboard slot already taken by several tools released that year, and little demand for a verdict in comparable projects' issue trackers. The direction page keeps the design.
- The monitor, `netpace monitor`. Direction E9 to E11.
- Themes. Direction E12, and the colour-theme issue already raised, [#459](https://github.com/FrankRay78/NetPace/issues/459).
- Quick test mode. Backlog 28.
- HTTPS for discovery and tests. Backlog 23. Promoted only if Ookla's move to HTTPS stops plain HTTP from working.
- Full switch-for-switch parity with `speedtest-cli`. The [mapping](speedtest-cli-to-NetPace-1.0) records what does not carry over, and the migration guide covers it.
- Naming a server by matching its name. Considered and rejected: several servers share a name, in different places.
- A display name for a server named by URL (`--server-name`). Dropped: an ID resolves its own sponsor, the server list file names each entry, and a server named only by URL shows `(Unknown)` because that is what NetPace knows about it.
- Everything under *Parked* in the backlog: IoT, cloud service, MSP, and the narrower measurement ideas.

## Open questions

- **32-bit ARM.** A Raspberry Pi running 32-bit Raspberry Pi OS cannot run the ARM64 binary. Native AOT supports 32-bit ARM Linux from .NET 9, and NetPace compiles for it: a local publish for `linux-arm` generated native code and stopped only at linking, for want of an ARM cross-linker. The binary would need ARMv7 or later and glibc 2.35 or later, so Raspberry Pi OS Bookworm on a Pi 2 or newer, never a Pi Zero or Pi 1. GitHub has no 32-bit ARM runners, so a release build means cross-compiling with an ARM toolchain and smoke-testing on an ARM64 runner. Open: whether enough users run 32-bit Raspberry Pi OS to justify a seventh release target. Drafted as [#547](https://github.com/FrankRay78/NetPace/issues/547).

## What tagging 1.0 means

The constitution's pre-1.0 stance ends when 1.0.0 is tagged. From then on a breaking change to the CLI or to `NetPace.Core` is discussed first, deprecated before removal, and classified under semantic versioning. So:

- Every option name, every CSV column and JSON field, and every public member of `NetPace.Core` is frozen at the tag. Item 20 above is the pass that settles them, and any rename that is still wanted happens before it. For a tool whose output feeds other people's logs and dashboards, this freeze is part of the promise.
- The standing pre-1.0 notice comes out of the README and the NuGet README at the tag.
- The launch is part of the release, not something after it. It goes where people running scheduled speed tests already talk, such as homelab and self-hosting communities, and the migration guide is what gets posted. Where exactly is decided before tagging.

## How this page is used

Issues for 1.0 are drafted from the rows above, in order, through the usual chain. An item that turns out to be bigger than one issue is split here first. Anything proposed for 1.0 that is not on this page is added to the backlog or the direction page instead, and this page stays short.
