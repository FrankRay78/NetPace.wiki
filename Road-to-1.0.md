This page is the release plan for NetPace 1.0: who it is for, the one promise it makes, what is in it, what is deliberately not, and what tagging 1.0 changes. It exists to say no. The detail behind each item stays where it is, in the [Consolidated Backlog](NetPace-Consolidated-Backlog) and the [Terminal Experience Direction](Terminal-Experience-Direction); this page holds only the decision. Last reviewed 28 October 2026.

## Who 1.0 is for

Someone whose connection stutters. A video call that freezes while someone else in the house downloads, a game that lags in the evening, a line that is fast on paper and bad to use. They want to know whether the line is the problem and how bad it is, from a terminal, on whatever machine they have, without installing a runtime.

It is not for the scripting audience, who are already served by every speed test tool including this one, and not for the fleet, IoT or MSP audiences, which are parked in the backlog. Those users are welcome; they are not who 1.0 is built for.

## The promise

**NetPace tells you how your connection will feel, not just how fast it is.**

That sentence opens the README, and every item below exists to make it true.

## What 1.0 contains

In build order. Each item is one row or one E-number elsewhere, and becomes one issue.

| Order | Item | Source | Why it is in |
| --- | --- | --- | --- |
| 1 | The small fixes already on the board: a completed run ends on its result, latency on the server line, `--server-url` and `--server-name`. | Issues 450, 451, 452 | They touch the lines the result card will own, and the rename is pre-1.0 work by definition. |
| 2 | Latency under load, measured in `NetPace.Core` and reported in every output format. | Backlog 26, Direction E5 | The measurement that makes NetPace different. Nothing else on this page is possible without it. The probing it needs is built as a standalone library capability, latency over time at a cadence for as long as asked, with the under-load figure being that capability run alongside a transfer, so the monitor after 1.0 reuses it rather than extracting it. |
| 3 | Jitter, idle and under load. | Backlog 24 | It falls out of the same samples. |
| 4 | Verdict research: the scale chosen from the candidates under *Open questions* on the direction page, thresholds sourced and cited. | Direction E6 | A research spike, not code. |
| 5 | The verdict itself. | Direction E7 | The thing a user repeats to someone else. |
| 6 | The live view and the result card for those figures. | Direction E4, E5, E8 | Designed once the data exists, not before. The card is the screenshot, and the screenshot is how the promise travels. |
| 7 | A README that opens with the promise and an animated demo generated from a script in the repository. | Backlog 7, Direction E13 | Nobody has seen NetPace. The current screenshot is from August 2025. |
| 8 | A pass over the public surface before tagging: option names, CSV and JSON fields, `NetPace.Core` members. | This page | Everything is frozen at the tag; see below. |

Items 2 and 3 are library work first and need no terminal design. The terminal design waits for them, because every attempt to design it without real traces produced layouts nobody liked.

## What 1.0 does not contain

Named so that nobody re-argues it. Each is worth doing; none makes the promise truer.

- The monitor, `netpace monitor`, and its pace control and non-interactive form. Direction E9 to E11. It may become what NetPace is known for, and it comes after the speed test can show how a connection feels.
- Themes. Direction E12. The theme-ready foundation (E2) is built only if the live view and card need it on the way.
- A LibreSpeed provider. Backlog 27, Direction E14.
- Quick test mode. Backlog 28.
- Custom server list file. Backlog 16. `--server-url` with `--server-name` covers the single self-hosted server; several servers from a file is a follow-on.
- Threshold exit codes. Backlog 25. For the scripting audience.
- Everything under *Parked* in the backlog: IoT, cloud service, MSP, and the narrower measurement ideas.
- Naming a server by Ookla ID or by matching its name. Considered and rejected: an ID resolves only when the server is in the nearby subset Ookla returns, so the URL stays the handle.

## What tagging 1.0 means

The constitution's pre-1.0 stance ends when 1.0.0 is tagged. From then on a breaking change to the CLI or to `NetPace.Core` is discussed first, deprecated before removal, and classified under semantic versioning. So:

- Every option name, every CSV column and JSON field, and every public member of `NetPace.Core` is frozen at the tag. Item 8 above is the pass that settles them, and any rename that is still wanted happens before it.
- The standing pre-1.0 notice comes out of the README and the NuGet README at the tag.
- The launch is part of the release, not something after it. Where it is posted and to whom is decided before tagging, and the demo in item 7 is what gets posted.

## How this page is used

Issues for 1.0 are drafted from the rows above, in order, through the usual chain. An item that turns out to be bigger than one issue is split here first. Anything proposed for 1.0 that is not on this page is added to the backlog or the direction page instead, and this page stays short.
