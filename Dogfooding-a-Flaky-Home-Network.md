Working notes, not a finished article. This page collects everything from dogfooding NetPace on a flaky home network: the plan, the commands, what was learned and the product ideas it raised. When the investigation is done it becomes the source for a public guide that others can follow.

## The problem

- A 1 Gbps internet connection that sometimes delivers only around 5 Mbps.
- It happens on a wired PC and on a mobile on Wi-Fi.
- Two-storey house with two Wi-Fi boosters.
- Hardware to hand: one Raspberry Pi, with a second one possible.

## The approach: measure each section of the path separately

A slow result can come from any of three places:

1. **The internet line**: ISP to router.
2. **The house network**: router, boosters, and the Wi-Fi or cabling to each device.
3. **The device itself.**

A normal speed test (Ookla) measures all three at once. NetPace can also test against a LibreSpeed server on the home network (`--provider librespeed`), which measures the house network alone. Run both over time, log them, and compare: the logs show which section fails.

## Step 1: Pi #1 wired directly into the router

**a) Log the internet line on its own** (status: starting with a 24-hour run). The Pi sits next to the router, so no booster or Wi-Fi is involved.

First pin a server, so every run is comparable. Without `--server-url` NetPace picks a server on each run, and a busy server looks like a slow line.

```bash
netpace servers -l
```

Then run the loop, keeping errors in their own log:

```bash
netpace --loop --delay 00:15:00 --csv --device-id pi-router \
  --server-url <chosen-url> -f ~/internet.csv 2>> ~/internet-errors.log
```

- Run it under `tmux`, cron or a systemd service so it survives logging out.
- Use the `linux-arm64` release archive, or `linux-arm` if `dpkg --print-architecture` says `armhf` (see INSTALLATION.md).
- A failed run writes its error to standard error and adds **no row** to the CSV. An outage therefore shows as a gap in the timestamps, not as a zero, and `internet-errors.log` says when and why.

**b) Host a LibreSpeed server** as the local target for steps 2 and 3:

```bash
docker run -d --restart unless-stopped --name librespeed -p 8080:8080 ghcr.io/librespeed/speedtest
```

**What step 1 tells you:** if `pi-router` also drops to around 5 Mbps when the devices do, the line or the router is at fault, and that is evidence for the ISP. If it stays fast while the devices crawl, the problem is inside the house.

## Step 2: Test the house network from the problem devices

On the wired PC, alternate a local test and an internet test into one log:

```bash
# House network only (PC to the Pi at the router)
netpace --provider librespeed --server-url http://<pi-ip>:8080/ --csv --device-id pc --custom-field path=lan -f ~/netpace.csv

# Full path (PC to the internet)
netpace --csv --device-id pc --custom-field path=internet -f ~/netpace.csv
```

Run each with `--loop --delay 00:15:00`, or from a scheduled task.

On the mobile there is no NetPace app. Open `http://<pi-ip>:8080/` in the phone's browser instead: LibreSpeed serves its own web test page, which gives the same house-network measurement.

## Step 3: Pi #2 as an unattended probe

Put a second Pi where the problem is, for example upstairs on a booster, and run the same LibreSpeed loop as the PC with `--device-id pi-upstairs`. That gives a 24/7 record of that section without leaving a PC running. Pi #1 at the router is the control; Pi #2 is the test.

## Reading the results

| pi-router (internet) | LAN test from device | Likely culprit |
|---|---|---|
| Slow | Fast | ISP line or router WAN |
| Fast | Slow | Booster, Wi-Fi or cabling inside the house |
| Fast | Fast, but device's internet test slow | The device, or a router/DNS problem |
| Slow | Slow | The router itself (check it is not overheating or rebooting) |

Look at **when** dips happen as well as how deep they go:

- Same time on every device: something shared.
- Evening peak: ISP congestion.
- Random, one device only: Wi-Fi interference.

## Things to watch out for

- **What does "wired" mean?** If the PC's cable goes into a booster's Ethernet port or a powerline adapter, it is effectively on the booster's wireless or mains link, and would suffer just like the mobile. Plug it straight into the router once to check. This is the first suspect.
- **Pi limits.** A Pi 4 or 5 tops out around 940 Mbps over Ethernet, a Pi 3B+ around 300 Mbps, and Pi Wi-Fi is far slower still. Compare each Pi with its own normal figure, not with the 1 Gbps plan.
- **Don't let tests collide.** Stagger the loops (for example Pi #1 on the hour, Pi #2 at :07) so two tests don't fight over one link.
- **Data usage.** Each run moves real data. Every 15 minutes is plenty; `--profile small` is lighter if testing more often.
- **Catching drop-outs.** `--fail-on partial` exits non-zero when requests fail, and `--diagnostics 2> diag.log` records per-request detail.

## Analysing the log

A 24-hour run at a 15-minute delay is about 96 rows, which any spreadsheet handles easily. The hard part is reading the rows correctly, not the volume.

### The columns that matter

| Column | What it tells you |
|---|---|
| `DownloadSpeedBitsPerSecond` | The main figure. Divide by 1,000,000 for Mbps. |
| `DownloadFailed` / `UploadFailed` | Requests that dropped. Above zero means the connection failed, not just slowed. |
| `LatencyMilliseconds` vs `DownloadLatencyMilliseconds` | Latency at idle vs during the download. A big jump under load is bufferbloat (the router queuing too much traffic), which makes a fast line feel slow. |
| `ServerSponsor` | Should stay the same once the server is pinned. If it changes, the rows are not comparable. |
| Gaps between timestamps | Failed runs. Match them against `internet-errors.log`. |
| `IPAddress` | The machine's **local** address (for example `192.168.1.x`), not the public one, so it does **not** reveal ISP reconnects. It is renamed `LocalIPAddress` before 1.0 ([#643](https://github.com/FrankRay78/NetPace/issues/643)); the public address and ISP were dropped from 1.0 (backlog item 12). |

### Ways to analyse it, simplest first

1. **Look at the raw table:** `column -s, -t ~/internet.csv | less -S`. Enough to spot a slow patch or a gap.
2. **Spreadsheet** (Excel, LibreOffice, Google Sheets): a line chart of download Mbps against time, red highlighting under a threshold such as 100 Mbps, and a pivot table by hour of day to show a pattern such as evening congestion. The right level for most readers.
3. **A small script** (Python with pandas and matplotlib): repeatable, so any log gives the same chart and summary (median, worst 10%, runs under a threshold, slow hours). Easier for a guide's reader to copy than a list of spreadsheet clicks.
4. **Grafana:** built for live, ongoing dashboards, and it does not read a CSV file directly. It needs installing, a data-source plugin such as Infinity, and the file served over HTTP or loaded into a database. Too much setup for one day of data and too much to ask of a guide's readers. Worth it for weeks of data across several Pis, as an optional advanced chapter.

## Product idea: a `netpace report` summary command

Raised while working out how to read the log. Recommendation: there is merit, but build a **summary** before a **chart**, and only once the dogfooding run shows which questions people actually ask of the data.

**For:**

- NetPace collects (`--loop --csv -f`) but leaves understanding to the user. A guide is easy up to "you now have a CSV", then turns into spreadsheet instructions. `netpace report internet.csv`, showing typical speed, worst periods, failed runs, gaps and slow hours, would turn that half of the guide into one command.
- It does not collide with the backlog's parked items: those are *hosted* history and dashboards (cloud service, MSP product). Reading a local file needs no service.

**Why a summary before a chart:**

- The answer is a few numbers. Typical speed, how often it drops under a threshold, when, and whether runs failed answer "is my line flaky?" better than a picture.
- Terminal charts are weak for time series. Spectre.Console has bar and breakdown charts but no line chart, and a hand-drawn sparkline would also have to work under the `plain` theme and `NO_COLOR`.
- Readers already have spreadsheets and Grafana, which chart better than NetPace could. The summary is the part they cannot easily do themselves.

**Costs:**

- The CSV becomes an input contract as well as an output. Older logs, changing `--custom-field` columns and mixed headers all have to be handled (the user guide already warns that a log whose columns changed mid-file is unreadable).
- Library-first: the statistics would live in `NetPace.Core`, the command in the Console project.
- Spotting gaps means inferring the run interval, because the CSV does not record `--delay`.

**Next step:** analyse the 24-hour log with a throwaway script and note the questions actually asked of it. If the script would be run every time and would shorten the guide, those questions are the spec for `report`, and `/gaffer:draftissue` can turn them into an issue.

## Results log

Fill in as the investigation runs.

- **Step 1, 24-hour internet run:** not yet run.
- **Step 2, PC and mobile LAN tests:** not yet run.
- **Step 3, second Pi:** not yet bought.

## Dogfooding friction

Anything awkward found while using NetPace for real: setup steps, confusing output, analysis done by hand. Each is either a line for the guide or an issue for NetPace.

- Seen already: the CSV's `IPAddress` column looks like it could reveal ISP reconnects, but it is the local address. Fixed by renaming it `LocalIPAddress` ([#643](https://github.com/FrankRay78/NetPace/issues/643)); the public address itself was dropped from 1.0 (backlog item 12).
- Seen already: there is no way to read a log back with NetPace itself (see the `report` idea above).
