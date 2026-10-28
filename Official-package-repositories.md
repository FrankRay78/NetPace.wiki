This page records whether NetPace can get into the official, distribution-run package repositories — homebrew-core, and the Debian and Ubuntu archives behind apt — rather than repositories NetPace runs itself. It complements [Distribution and signing](Distribution-and-signing), which covers the channels NetPace already ships through. Last reviewed 28 October 2026.

## Summary

- **homebrew-core: possible, not yet.** The rules allow a .NET CLI and Homebrew's `dotnet` is on .NET 10. The blocker is popularity: NetPace is well below the bar. When NetPace does get in, it will very likely ship without Native AOT.
- **Debian archive: no.** Debian does not package .NET, so there is nothing to build NetPace with.
- **Ubuntu archive: in theory, at high cost.** Ubuntu ships .NET 10 with Native AOT support. The cost is packaging every NuGet dependency for a build machine with no internet access, plus finding a sponsor. It would reach Ubuntu only.
- **Recommendation.** Keep the NetPace Homebrew tap as the main Homebrew channel and grow the user base. For apt, run a NetPace-owned, GPG-signed apt repository serving the existing AOT `.deb` — the only apt route that ships the AOT binary and reaches both Debian and Ubuntu.

## homebrew-core

### What the rules require

- **Build from source.** A formula "must either build from source or install portable, platform-independent output such as Java bytecode". Platform-specific binary-only software belongs in a cask. The tap formula, which downloads NetPace's prebuilt release archives, would not be accepted as it stands: Homebrew compiles the source on its own CI and serves the result as bottles.
- **Popularity.** A GitHub project must have at least one of the following. Repositories under 30 days old are normally not eligible; NetPace's is from December 2024.

| Who submits | Needed (any one of) | NetPace on 28 October 2026 |
| --- | --- | --- |
| Someone else | 75 stars, 30 forks or 30 watchers | 12 stars, 3 forks, 0 watchers |
| The repository owner | 225 stars, 90 forks or 90 watchers | |

The usual route is for a user to submit NetPace once it passes the lower bar.

### Building NetPace in core

- **The toolchain is ready.** Homebrew's `dotnet` formula is source-built and was on 10.0.403 at review, so it can build a `net10.0` project.
- **Expect Native AOT to be turned off.** No formula in core builds with Native AOT. The closest precedent is `undercutf1`, a .NET CLI whose upstream publishes self-contained builds intended for AOT. Its .NET 10 update ([homebrew-core #267056](https://github.com/Homebrew/homebrew-core/pull/267056)) first tried a self-contained build, then reverted to `--no-self-contained` with `-p:PublishAot=false` and `-p:PublishTrimmed=false`, because "homebrew formulae explicitly avoid self-contained for dotnet". The reviewer approved the revert.
- **What that means for users.** NetPace in core would be the published DLLs plus a launcher script, with `depends_on "dotnet"`. Users would install the full .NET runtime alongside NetPace and get a slower start than the tap's AOT binary.
- **Not tested.** Whether Homebrew's source-built SDK can produce a Native AOT build at all. It is moot unless a reviewer would accept one.

### Why not a cask

Casks accept prebuilt binaries, but their Linux support is limited, and the official cask list wants signed and notarised software. Casks also carry the macOS quarantine flag that formulae avoid, which is why the tap ships a formula ([CIR](https://github.com/FrankRay78/NetPace/blob/main/docs/change-intent-records/2026-10-21-homebrew-tap-ships-the-aot-archives.md)).

## apt

apt is only the client; what matters is which repository the package lives in.

| Repository | Possible? | Why |
| --- | --- | --- |
| Debian archive | No | Debian has no `dotnet` source package, so no .NET toolchain to build NetPace with. |
| Ubuntu archive | In theory | `dotnet10` is in main for 24.04, 26.04 and 26.10, and builds a `dotnet-sdk-aot-10.0` package, so an AOT build is possible with the archive's own toolchain. Against that: Ubuntu's build machines have no internet access, so every NuGet dependency (Spectre.Console, System.CommandLine and their dependencies) must be packaged or vendored. A new package also needs an Ubuntu developer to sponsor it. Ubuntu only. |
| Launchpad PPA | Yes | No popularity bar or sponsor. It still builds from source with no internet access, so the same dependency problem applies. Ubuntu only. |
| NetPace-owned apt repository | Yes | Package the existing AOT binary as a `.deb`, sign the repository with GPG, and host it on GitHub Pages or a hosted service with a free open-source tier. Works on Debian and Ubuntu. Users add the repository once, then run `apt install netpace`. Many CLIs, including GitHub's `gh`, are distributed this way. |

The archive facts above were checked against Debian Sources and Launchpad's published-package data. Ubuntu's sponsorship process was not looked up in detail.

## When to revisit

| Trigger | Action |
| --- | --- |
| NetPace passes 75 stars, 30 forks or 30 watchers | Ask a user to submit a homebrew-core formula, framework-dependent unless reviewers will accept AOT |
| NetPace passes 225 stars, 90 forks or 90 watchers | Submit the homebrew-core formula directly |
| A homebrew-core formula builds with Native AOT | Revisit the "expect AOT to be turned off" finding above |
| Debian gains a `dotnet` source package | Revisit the Debian archive |

## Sources

- [Homebrew: Acceptable Formulae](https://docs.brew.sh/Acceptable-Formulae)
- [Homebrew: Package Acceptance Policy](https://docs.brew.sh/Package-Acceptance-Policy)
- [homebrew-core `dotnet` formula](https://github.com/Homebrew/homebrew-core/blob/main/Formula/d/dotnet.rb)
- [homebrew-core #267056: undercutf1 and .NET 10](https://github.com/Homebrew/homebrew-core/pull/267056)
- [Ubuntu `dotnet10` source package](https://launchpad.net/ubuntu/+source/dotnet10)
- [Debian Sources](https://sources.debian.org/)
