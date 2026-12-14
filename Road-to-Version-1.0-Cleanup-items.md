This page goes with [Road to Version 1.0](Road-to-Version-1.0). It lists the findings still open from the two standing audits, [#361](https://github.com/FrankRay78/NetPace/issues/361) (codebase audit of `ea7738a`) and [#372](https://github.com/FrankRay78/NetPace/issues/372) (process review of `785161e`), and ranks them against the 1.0 plan. It holds no new findings: every item is one of theirs, cited by its number there, and the detail stays in the issue. Each item was checked against `main` at `b3ce309` on 9 November 2026, and its status rechecked at `1821ac9` on 4 December 2026: of sections 1 to 5, items 9 and 13 are done, 7, 11 and 12 are done in part, and the rest are open. Rechecked at `a68e2be` on 14 December 2026: item 2 is now done as well, three of item 1's members have gained a consumer, and the other open items stand as they did, some at new line numbers.
Three things from the 1.0 page decide the order. Tagging 1.0 freezes every option name, CSV and JSON field and public `NetPace.Core` member, so anything that would break a user if changed later comes first. The promise is a scheduled run that always ends and a log that can be trusted. And the user runs NetPace unattended on a home server or Raspberry Pi, so the release itself has to be sound on every platform it ships for.

## 1. Before the tag: public library surface

Changing any of these after 1.0 breaks a `NetPace.Core` consumer. Together they are most of the groundwork for 1.0 item 20, the pass over the public surface.

1. **Public members nothing uses** (#361, *Questions for the maintainer*). Decide, for each, whether it stays and gets tests, becomes internal, or goes: `GetSpeedStringParts`, called only from tests; `LatencyTestProgress`, with no consumer outside `NetPace.Core` and its tests, while `ISpeedTestService` has grown to 10 overloads; `IDelayProvider` and `OoklaServerList`, public with no outside use; four settings nothing sets (`ServerDiscoverySettings.ServersUrl`, `LatencyTestSettings.HttpTimeoutMilliseconds`, `OoklaSpeedtestSettings.ProxyAddress` and `ProxyCredential`); and `OoklaServer`'s `Id`, `Latitude` and `Longitude`, whose absence makes server-list parsing throw. `--server-id` (1.0 item 3) gives `Id` a consumer. *Open on 4 December:* all still public. The proxy and timeout settings now sit on the shared `SpeedTestSettings`, and `ServersUrl` on `OoklaSpeedtestSettings`. *On 14 December:* `GetSpeedStringParts` and `LatencyTestProgress` are now used by the CLI's live table, and `OoklaServer.Id` by `--server-id`. `IDelayProvider`, `OoklaServerList`, the four settings, and `Latitude` and `Longitude` still have no use outside `NetPace.Core`, and `ISpeedTestService` has grown to 16 overloads.
2. **`OoklaSpeedtest` is not disposable** (#361, *Questions*). It creates its own `HttpClient` when none is supplied. Adding `IDisposable` after 1.0 changes how consumers must hold it. *Done* by [#657](https://github.com/FrankRay78/NetPace/pull/657) for [#652](https://github.com/FrankRay78/NetPace/issues/652): `ISpeedTestService` is now `IDisposable`, so both providers are.
3. **`NullProgress<T>` is in the global namespace** (#361 item 21). NuGet publishes it there, where it can collide with a consumer's types. *Open on 4 December.*
4. **Two unreachable `scale = SpeedScale.Auto` defaults** (#361 item 29). `SpeedTestExtensions.cs:29` and `:88`. *Open on 4 December, and now four:* `SpeedTestExtensions.cs:50`, `:93`, `:117` and `:141`, each shadowed by an overload without `scale`.
5. **Zero parallel tasks hangs forever** (#361 item 22). `DownloadParallelTasks` or `UploadParallelTasks` set to 0 creates a semaphore with no permits (`OoklaSpeedtest.cs:642`). The CLI bounds `--connections` to 1–32; the library does not. *Open on 4 December:* the semaphore is now at `SpeedTestProviderBase.cs:980`, still unguarded. *On 14 December:* `:1030`, still unguarded.
6. **Two test doubles import the Ookla provider** (#361 item 28). `SpeedTestStub` and `FaultySpeedTester` still carry `using NetPace.Core.Clients.Ookla;`. [#457](https://github.com/FrankRay78/NetPace/issues/457) made the doubles a supported surface, so they freeze with the rest. *Open on 4 December.*

## 2. Before the tag: CLI behaviour

7. **Numeric options accept values they should reject** (#361 item 5). `--count 0` and `--count -3` each run one test and exit 0; a negative `--delay` and `--downloadsize 0` are accepted. Rejecting them after 1.0 breaks cron lines that pass them today. *In part on 4 December:* `--downloadsize` and `--uploadsize` refuse unusable values ([#611](https://github.com/FrankRay78/NetPace/pull/611)), and `--delay` goes through the duration parser ([#604](https://github.com/FrankRay78/NetPace/pull/604)). `--count 0` still runs one test, which [#552](https://github.com/FrankRay78/NetPace/pull/552) now pins with a test, so it needs a decision rather than a fix.
8. **The hidden `--test` switch** (#361, *Absences that may be the design*). The released binary recognises an undocumented `--test` and prints fabricated measurements. Decide whether it is documented or kept out of release builds before the CLI is frozen. *Open on 14 December:* `Program.cs:902`.

## 3. Before the tag: groundwork for the run-time limit and exit codes

9. **The run block in `SpeedTestCommand` exists three times** (#361 item 15). 1.0 items 8 (a limit on how long a run can take) and 13 (threshold exit codes) both change these exit and cancellation paths, and no test drives the `--loop` handlers. Extract the block once, cover it once, then build items 8 and 13 on it. *Done* by [#552](https://github.com/FrankRay78/NetPace/pull/552), before items 8 and 13 were built.

## 4. Before the tag: a release that can be trusted

10. **Platforms not tested before release** (#361 item 11 and its addendum comment). Tests run on `ubuntu-latest` only. Only the 6 Native AOT archives are smoke-tested; the other 12 self-contained and framework-dependent archives, including both macOS ones, are never executed. Either smoke-test every archive or drop variants before 1.0, since dropping one afterwards breaks whoever installs it. *Open on 4 December:* the step is still "Smoke test (AOT only)", now over 7 AOT archives with 32-bit ARM.
11. **Supply-chain and release gaps** (#372 item 3, all three parts). (c) `publish-nuget.yml` runs no tests and publishes even when the binary release fails. (b) No tag-triggered workflow runs the known-vulnerable-package check. (a) Dependabot does not bump GitHub Actions versions. *In part on 4 December:* (a) is done, with Dependabot bumping Actions ([#622](https://github.com/FrankRay78/NetPace/pull/622)). (b) and (c) are open: the vulnerable-package check runs only in `dotnet.yml` on pull requests, and `publish-nuget.yml` still runs no tests.
12. **No workflow lint** (#372 item 2). Add actionlint to CI, after replacing `softprops/action-gh-release@v1` (`release-binaries.yml:293`), which runs on a deprecated runtime and could fail at the moment of release. *In part on 4 December:* the release uses `softprops/action-gh-release@v2` (`release-binaries.yml:397`); actionlint is not yet in CI.
13. **Packages behind** (#361 item 33). Runtime packages are still on `System.CommandLine` 2.0.9 and `Spectre.Console` 0.57.1. Better not to ship 1.0 on them. *Done* by [#623](https://github.com/FrankRay78/NetPace/pull/623): `System.CommandLine` 3.0.0 and `Spectre.Console` 0.57.2.

## 5. Before the tag: documents the self-hosting work and the launch lean on

14. **"Overload" in the sizing doc** (#361 item 16, remaining half). `docs/architecture/download-upload-size-controls.md:67` and `:159` still speak of a "`--downloadsize` overload"; the cap comes from settings. *Open on 4 December:* now `:72` and `:164`.
15. **Two documents that disagree with the code** (#361 item 32 (a) and (c)). `server-screening-and-measurement.md` says `servers` rows keep their discovered order, but the command sorts them by location; `src/NetPace.sln:43` lists a `.claude/CLAUDE.md` that does not exist. *Open on 4 December:* neither line has changed.

## 6. After 1.0: breaks nobody

16. **Move the test projects to xunit v3** (#361 item 12). Test-only, but the move grows with every test added.
17. **The proxy path has no test** (#361 item 23). Moves up to section 1 if the surface pass keeps the proxy settings.
18. **The `ClientInfoProvider` tests cannot fail** (#361 item 25).
19. **Dead code and an unused dependency** (#361 items 18, 19). `TimeSpanFormatter`, and the `ByteSize` package, which ships in the non-AOT archives.
20. **Small code fixes** (#361 items 26, 27, 30, 31). The benchmark's .NET 8 moniker (done by 14 December: it targets `net10.0`), the unexplained catch-all in `CustomHelpProvider`, the stale `UpdateProgress` comment, and the test-only doubles in the console assembly.
21. **One unread snapshot left** (#361 item 17). `NetPaceConsoleTests.Should_Cancel_Multiple_Speed_Tests_When_User_Requests_count=2_delay=00-01-00.verified.txt`.
22. **Test-suite decisions** (#361 items 6, 13, 14). The legacy `SCENARIO:` markers (45 test files carry markers), the three structure-pinning tests, and `.github/hooks/context-mode.json`.
23. **Remaining maintainer questions** (#361, *Absences that may be the design*). The `count - 1` delay assertions, `resources/images/`, and the case-count floor in the shell matrices.
24. **Memory** (#372 item 4 (a), (b)). `feedback_read_source_before_designing` still calls the server probe a sequential `for` loop; decide whether the deleted memory about fixing a whole class of failure comes back.

## Discarded

- **Resolved:** #361 items 1–4, 7, 8, 20 and 34–42; item 24, since [#460](https://github.com/FrankRay78/NetPace/issues/460) removed `--csv-delimiter`; item 32 (b), by [#494](https://github.com/FrankRay78/NetPace/issues/494), and 32 (d), now executable; item 36, whose docs half went to [#448](https://github.com/FrankRay78/NetPace/issues/448). #372 item 1, by [#503](https://github.com/FrankRay78/NetPace/issues/503).
- **No longer NetPace's:** #361 items 9 and 10, and #372 item 5 (a)–(c), concern commands and scripts that now come from the gaffer plugin; raise them there if they still hold. #372 item 4 (c)–(f) cite `docs/agentic-workflow-NetPace.md`, which has been deleted.

## How this page is used

This page is where these findings are tracked: #361 and #372 were closed on 9 November 2026 in its favour. Each open item becomes its own issue when it is picked up, in the order above, and is marked here with that issue's number. An item that turns out not to matter for 1.0 moves to section 6 rather than off the page.
