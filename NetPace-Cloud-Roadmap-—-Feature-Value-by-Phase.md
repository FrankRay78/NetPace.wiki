## Phase 1 — NetPace Cloud (aggregation backend)

### What the end user gets

Today, NetPace runs a test, prints results to stdout or a file, and forgets. If you run it 100 times, you have 100 CSV files. There's no way to see trends, share results with anyone, or answer questions like "what was my connection like on Tuesday afternoon?"

Phase 1 adds an optional `--upload` flag that posts the test result to a cloud service. Users get:

- **Personal history dashboard** — a simple web page at `netpace.bettersoftware.uk` (or similar) where a user logs in and sees every test they've run, sortable by date, filterable by location, downloadable as CSV. The equivalent of Fitbit for network testing.
- **Shareable test results** — a public URL for any individual test that a user can send to their ISP as evidence when contesting a service issue. "My connection at 14:23 GMT was 12 Mbps down against a 100 Mbps plan — here's the test."
- **Multi-device consolidation** — if a user runs NetPace on their laptop, their partner's laptop, and a Raspberry Pi at home, all results land under one account. They can see whether the "slow internet" complaint is location-specific, device-specific, or genuinely a line issue.
- **Baseline detection** — after a few weeks of data, the dashboard shows "your typical download speed is 47 Mbps ± 5 Mbps" so anomalies become visible without user effort.

### What the developer gets (for the NuGet package audience)

`NetPace.Cloud.Client` library that developers can drop into their own applications to send test results to their own account. Immediate use case: developers building customer support tools who want to log connection quality when a user reports "the app is slow." Two lines of code and their support tickets now include actual network conditions rather than guesswork.

### Whether this ships as a useful thing on its own

Yes, comfortably. Personal history dashboards and shareable results are genuinely useful features that don't exist in NetPace today. If you stopped at Phase 1, NetPace would be materially better as a product, and the "give me a link to prove my ISP is throttling me" use case alone would drive some adoption.

---

## Phase 2 — AWS IoT Core integration (fleet/IoT features)

### What the end user gets

This is where NetPace pivots toward the IoT roadmap you've written. The end user changes — no longer a single person testing their home broadband, but an operator running a fleet of devices.

- **Fleet dashboard** — a view showing all devices reporting in, their locations on a map, their current connection quality, and which ones haven't checked in recently (potential offline devices). This is what IoT operators pay real money for today.
- **Multi-carrier comparison at location** — if a Raspberry Pi runs NetPace continuously with different SIM cards, the dashboard shows which carrier gives the best signal at that exact location. Directly useful for anyone deploying IoT devices who needs to pick the right SIM provider before shipping.
- **Coverage heatmap** — points on a map coloured by signal quality, generated from all tests the fleet has run. Answers "will my device work at this location before I install it there." This is Feature 4 from your IoT roadmap.
- **Anomaly alerts** — user configures "email me if any device signal drops more than 20 dBm from baseline" and the system fires when it happens. Matches Feature 13 from your roadmap. For a fleet operator with 100 devices, this is the difference between finding out about a problem when a customer complains and finding out an hour after it started.
- **Over-the-air configuration** — user changes a test schedule from "hourly" to "every 15 minutes" via the dashboard, and the change propagates to the device without physical access. Matches the Device Shadow pattern in AWS IoT Core.
- **Remote firmware update** — user pushes a new NetPace version to all their devices from the dashboard. High-value for anyone with devices in the field.

### Whether this ships as a useful thing on its own

Yes, and this is where NetPace becomes potentially commercial. The IoT roadmap you've written already identified $99-999/month subscription pricing as viable for this feature set. Even without commercial intent, the fleet-operator persona has real pain that this addresses.

### What justifies the ~8 weeks of work if you don't monetise

Even purely as a hobby project, having a Raspberry Pi at home reporting continuous connection quality data with anomaly alerts is genuinely useful — you'd know within an hour if your ISP was underperforming, with evidence to raise it. And the dashboard itself is portfolio material.

---

## Phase 3 — Infrastructure as Code

### What the end user gets

Nothing directly. This is the phase where the *user-facing value* is thinnest and the *training value* is highest. Worth being honest about.

### What the maintainer (you) gets

The whole NetPace cloud can be brought up from cold in a fresh AWS account in under 10 minutes. This matters for three practical reasons:

- **Anyone who wants to run their own instance can.** If a company doesn't want to send their test data to your cloud, they can deploy their own copy of the infrastructure in their own AWS account. `cdk deploy` and it's running. This is genuinely valuable for enterprise adoption — it removes "we can't put our data in your cloud" as an objection.
- **You can nuke and rebuild without fear.** If something goes wrong, `cdk destroy` then `cdk deploy` and you're back to a clean state. Compare to hand-clicked infrastructure where the fear of breaking something means you tolerate mess indefinitely.
- **Cost stays under control.** CDK makes it trivial to spin down non-production environments overnight. Solo hobby projects on AWS can quietly rack up bills; IaC makes them predictable.

### Whether this ships as a useful thing on its own

Not in isolation, but it enables Phase 4 to scale without becoming operationally hostile. Also enables the "run your own copy" use case which is a real selling point if you ever pursue commercial adoption.

### Honest framing

If the training value evaporated, you'd still want Phase 3 because Phase 4 becomes painful without it. But it's the least "user visible feature" phase, and worth naming that.

---

## Phase 4 — Observability and scaling

### What the end user gets

- **Reliability visible.** A status page at `status.netpace.bettersoftware.uk` showing service uptime, current response times, incident history. Users can check "is the NetPace cloud down or is my connection down" — which is the exact question every user of every cloud service asks at some point.
- **Faster support.** When a user reports "my test uploaded but didn't appear on the dashboard," you can trace the request through the system in X-Ray and find where it failed within minutes instead of hours.
- **Bulk device testing works.** The IoT roadmap has a Feature 8 (Bulk Device Testing) for manufacturers who need to validate hundreds of devices simultaneously. Without container orchestration (EKS or ECS), that feature can't scale beyond a handful of parallel tests. With it, testing 500 devices in parallel becomes real.
- **Cost dashboards.** Users on the enterprise tier can see their own usage and costs, matching the "carrier cost analysis" feature (Feature 17) in your IoT roadmap.

### What the maintainer gets

Confidence to leave the system running unattended. Right now if NetPace cloud existed and had users, you'd feel obliged to check it constantly because failures would be silent. With Phase 4 in place, the system tells you when it's unhappy, and you don't need to babysit.

### Whether this ships as a useful thing on its own

Yes, but the value depends on there being users. Observability with 3 users is overkill; observability with 300 users is essential. This is the phase where "if the product works, keep building; if it doesn't, stop here" is the right call. Don't do Phase 4 speculatively — do it when Phase 2 has produced enough real usage to justify it.

---

## A different way of reading the plan

The four phases each carry a different balance of user-visible feature value vs. training value. Roughly:

| Phase | Feature payoff | Training payoff |
|---|---|---|
| 1 — NetPace Cloud | High | Solid |
| 2 — IoT Core | Very high | Very high |
| 3 — IaC | Low direct, high enabling | Very high |
| 4 — Observability | High but user-count dependent | High |

If you were to prune this plan by feature value alone, Phase 2 is the strongest — it's where NetPace becomes an IoT product rather than a network speed test tool, and the AWS IoT skills it builds are directly saleable in the FS market. Phase 1 is necessary infrastructure to make Phase 2 work. Phase 3 is enabling but doesn't ship visible features. Phase 4 is contingent on Phase 2 succeeding.

If you were to prune by training value alone, the order is Phase 2 > Phase 3 > Phase 1 > Phase 4. Phase 3 is a stronger training payoff than Phase 1 because the AWS Solutions Architect Professional syllabus leans heavily on IaC.

## Recommended pruning if energy is limited

- **If you only do one phase**, do Phase 1 and stop. It produces a shippable NetPace improvement and covers foundational AWS services.
- **If you do two**, do Phases 1 and 2. Phase 2 is where NetPace becomes materially more interesting as a product and where the AWS IoT expertise becomes credible on the CV. This is the highest-value stopping point.
- **If you do three**, add Phase 3 for the training payoff and the "run your own copy" feature. Skip Phase 4 unless real usage justifies it.
- **Only do all four** if Phase 2 has produced enough traction that Phase 4 is genuinely warranted — not as a training exercise.