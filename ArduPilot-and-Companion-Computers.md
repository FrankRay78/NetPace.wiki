This page records research into whether NetPace has a place in the ArduPilot ecosystem: where a speed test could run on an ArduPilot vehicle, what NetPace already offers there, four possible opportunities and the evidence of demand for them. Last reviewed 4 December 2026.

## Summary

ArduPilot is an open-source autopilot for drones, planes, rovers, boats and submarines. NetPace cannot run on the flight controller itself, but it fits the companion computer beside it, the small Linux board that carries a vehicle's network links.

- **The fit.** NetPace already runs natively on the boards companion computers use, keeps to a data cap on cellular links, and gives a pass or fail exit code against speed and latency targets.
- **The best opportunity.** A pre-flight check of a vehicle's 4G link. It mostly works today, and the one missing piece, binding to a source address, is already row 7 of the [Road to 1.0](Road-to-Version-1.0).
- **Worth a separate project later.** A BlueOS extension. None of the 65 extensions in the BlueOS store runs an internet speed test.
- **Distinctive but parked.** Reading the vehicle's position over MAVLink to map coverage at altitude, and sending results to the ground station. It revives the parked IoT location-tagging idea and needs a MAVLink dependency.
- **Ruled out.** A Mission Planner integration. Mission Planner targets .NET Framework 4.7.2, which cannot load `NetPace.Core`.
- **Demand.** Real but small. Forum threads ask about MAVLink packet loss and tether bandwidth, not internet speed tests.

## Where NetPace could run

An ArduPilot vehicle has three places where networking happens.

- **The flight controller.** A microcontroller board such as a Pixhawk or CubePilot, running ArduPilot's firmware. Since ArduPilot 4.5 some boards have Ethernet, or PPP over a serial port, and Lua scripts can open network ports ([Ethernet / Network Setup](https://ardupilot.org/copter/docs/common-network.html)). It cannot run .NET, so NetPace has no place here.
- **The companion computer.** A small single-board computer on the vehicle, typically a Raspberry Pi, Raspberry Pi Compute Module or NVIDIA Jetson, connected to the flight controller over MAVLink ([Companion Computers](https://ardupilot.org/dev/docs/companion-computers.html)). It usually runs one of two open-source management systems: [BlueOS](https://ardupilot.org/dev/docs/companion-computer-blueos.html), from Blue Robotics, or [Rpanion-server](https://github.com/stephendade/Rpanion-server). Both configure networking, route telemetry and stream video, and both document 4G/LTE setups ([BlueOS LTE](https://ardupilot.org/dev/docs/companion-computer-blueos-lte-telem.html), [Rpanion LTE](https://ardupilot.org/dev/docs/companion-computer-rpanion-lte-telem.html)). This is where NetPace fits.
- **The ground control station.** The laptop or tablet running [Mission Planner](https://github.com/ArduPilot/MissionPlanner), QGroundControl or MAVProxy.

Between them run the links: SiK and other telemetry radios, Wi-Fi, 4G/LTE (often through a ZeroTier VPN so the ground station can reach the vehicle), a tether on underwater vehicles, and satellite ([Telemetry landing page](https://ardupilot.org/copter/docs/common-telemetry-landingpage.html)). Only the IP links matter to NetPace: Wi-Fi, LTE, tether and Starlink.

## What NetPace already offers

- **Native binaries for the boards.** `linux-arm64` and 32-bit `linux-arm` builds with no runtime to install. The 32-bit build's release smoke test runs it on a stock Debian 12 armhf install, the base of Raspberry Pi OS.
- **A data cap for cellular links.** `--profile tiny` uses at most 1 MiB a run.
- **A pass or fail answer.** `--min-download`, `--min-upload` and `--max-latency` exit 3 when a target is missed.
- **A test against your own server.** `--provider librespeed --server-url <address>` measures the path to a server you host, so a LibreSpeed server at the ground station end measures the vehicle-to-operator path rather than the path to an Ookla server.
- **Labels for shared logs.** `--device-id` and `--custom-field` tell vehicles and flights apart in CSV and JSON output.
- **Latency under load**, shown in the default output. The video from a vehicle goes up the link, so upload speed and loaded latency matter more here than download.

## Opportunities

### 1. A pre-flight link check

**The need.** An operator flying over 4G needs to know before take-off whether the link can carry the video and telemetry. A go or no-go answer is what a pre-flight checklist wants.

**What works today.** A command such as the one below, run on the companion computer against a LibreSpeed server at the ground station end, almost does the job. The exit code is the go or no-go answer. `tiny` keeps the data cost down at the expense of a noisier figure; a larger profile trades data for accuracy.

```bash
netpace --provider librespeed --server-url http://<ground-station>/ --profile tiny --min-upload 5Mbps --max-latency 150ms
```

**The gap.** A companion computer usually has Wi-Fi, used for set-up on the ground, alongside the LTE modem, so the check must be able to say which connection to test. That is binding to a source address, backlog item 20, already row 7 of the [Road to 1.0](Road-to-Version-1.0) and not yet started. This use case adds weight to that row rather than creating new work. One thing to check when it is built: on Linux, binding a socket to the LTE interface's address may not send the traffic over the LTE interface unless there is a routing rule for that source address, so binding to an interface by name may be what this case needs.

**The work.** Item 20, then a User Guide section on running NetPace on a companion computer. Small.

### 2. A BlueOS extension

**The gap.** BlueOS has an extension store. Of its 65 extensions, none runs an internet speed test. The networking ones are a cellular modem manager, ZeroTier, a network scanner and tether diagnostics ([extension manifest](https://github.com/bluerobotics/BlueOS-Extensions-Repository/blob/gh-pages/manifest.json)). BlueOS's own network test measures only the link between the vehicle and the operator's computer, which on an underwater vehicle is the tether. Blue Robotics staff acknowledge that test is still being improved and suggest iperf3 for a cleaner figure ([Bandwidth and latency testing](https://discuss.bluerobotics.com/t/bandwidth-and-latency-testing/7560), [Strange network test results](https://discuss.bluerobotics.com/t/strange-network-test-results/15631)).

**What it takes.** An extension is a Docker image with a small web interface, described by Docker labels ([BlueOS extensions](https://blueos.cloud/docs/latest/development/extensions/)). NetPace's native ARM binaries would keep the image small, but the web interface is new work, and it would live in a repository of its own rather than in NetPace.

**Who it serves.** Blue Robotics underwater vehicle and boat owners, and anyone running BlueOS on an LTE-connected vehicle. Real, but niche.

**The work.** Medium, outside this repository.

### 3. MAVLink position tagging and ground-station figures

**The idea.** On a companion computer, NetPace could read MAVLink, the protocol the flight controller, companion computer and ground station use to talk to each other. That enables two things:

- **Coverage mapping at altitude.** Record the vehicle's position and altitude with each result. Cellular networks are aimed at the ground, and ArduPilot's own UAVcast page warns that coverage is mostly built for 200 to 300 feet above ground, so flights higher up may lose it ([UAVcast 3G/4G](https://ardupilot.org/copter/docs/common-uavcast-telemetry.html)). A series of results tagged with position would map where the link holds.
- **Results in the ground station.** Send each result to the ground station as a named value, the way ArduPilot's LTE modem driver already sends its signal strength ([LTE modem driver](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Scripting/drivers/LTE_modem.md)). The figures would then show live in Mission Planner and QGroundControl and be kept in the flight's telemetry log.

**Why it stays parked.** This is the location tagging the backlog parked under IoT ([Background research](Background-research#iot-research)), now with a source for the position. It needs MAVLink support. The main .NET library, [Asv.Mavlink](https://www.nuget.org/packages/Asv.Mavlink), pulls in DynamicData and ZLogger among others, which puts trimmed and native builds at risk. Encoding and decoding the two or three messages needed by hand is small but still a protocol to maintain. Either way it belongs in a separate package or the console application, never in `NetPace.Core`.

**A cheaper first step.** A documented script that reads the position with pymavlink or MAVProxy and passes it to NetPace through `--custom-field`. That costs nothing to build and would show whether anyone wants the feature.

### 4. Mission Planner integration (ruled out)

Mission Planner is written in C# and accepts plugins, which makes it look like a natural host for `NetPace.Core`. It targets .NET Framework 4.7.2, though, and `NetPace.Core` targets .NET 10 only, so Mission Planner cannot load the library. A plugin could only run the NetPace command and read its output. And the ground station's own internet connection is rarely the link that fails. Not worth pursuing.

## Demand

No source found asks for an internet speed test on a vehicle. What operators ask about is close to it but not the same:

- **Packet loss and latency of MAVLink over LTE**, which NetPace does not measure ([MAVLink over LTE with a high loss rate](https://discuss.ardupilot.org/t/route-mavlink-packets-to-the-cloud-via-lte-4g-with-high-loss-rate/121521), [Controlling over 4G/LTE](https://discuss.ardupilot.org/t/controlling-over-4g-lte/64710)).
- **Tether bandwidth on underwater vehicles**, measured between the vehicle and the operator's computer ([FathomX tether below 30 Mbit/s](https://discuss.bluerobotics.com/t/fathomx-tether-consistently-achieving-below-30mbits-s-with-all-video-streams-disabled-entirely/12891)).
- **Signal strength and coverage on LTE builds** ([UAVcast-Pro 4G](https://discuss.ardupilot.org/t/uavcast-pro-4g-lte-telemetry-and-video/36168)).

The audience is real but small, which is the same reason the IoT direction was parked.

## Recommendation

1. **Now.** Nothing beyond the Road to 1.0. Row 7, binding to a source address, is the one prerequisite and is already planned. When it is built, include the companion computer case among its scenarios, and check the routing point under opportunity 1.
2. **After row 7.** Write the User Guide section on running a pre-flight link check on a companion computer, then post it on [discuss.ardupilot.org](https://discuss.ardupilot.org/) and the [Blue Robotics forum](https://discuss.bluerobotics.com/) to gauge interest.
3. **Only if that draws interest.** The BlueOS extension, then the pymavlink recipe, then MAVLink support itself.

## Open questions

- Does binding to a source address on Linux send traffic over the intended interface without a routing rule, or does this case need binding to an interface by name?
- Which profile gives a trustworthy go or no-go answer on LTE for the least data? `tiny` may be too noisy for a 5 Mbps upload target.
- Would a BlueOS extension be better maintained by Blue Robotics' community than by this project?
