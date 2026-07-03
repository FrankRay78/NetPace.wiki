<html>
<body>
<!--StartFragment-->
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Phase 1 — NetPace Cloud (aggregation backend)</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the end user gets</h4>
<p class="font-claude-response-body break-words whitespace-normal">Today, NetPace runs a test, prints results to stdout or a file, and forgets. If you run it 100 times, you have 100 CSV files. There's no way to see trends, share results with anyone, or answer questions like "what was my connection like on Tuesday afternoon?"</p>
<p class="font-claude-response-body break-words whitespace-normal">Phase 1 adds an optional <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">--upload</code> flag that posts the test result to a cloud service. Users get:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Personal history dashboard</strong> — a simple web page at <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">netpace.bettersoftware.uk</code> (or similar) where a user logs in and sees every test they've run, sortable by date, filterable by location, downloadable as CSV. The equivalent of Fitbit for network testing.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Shareable test results</strong> — a public URL for any individual test that a user can send to their ISP as evidence when contesting a service issue. "My connection at 14:23 GMT was 12 Mbps down against a 100 Mbps plan — here's the test."</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Multi-device consolidation</strong> — if a user runs NetPace on their laptop, their partner's laptop, and a Raspberry Pi at home, all results land under one account. They can see whether the "slow internet" complaint is location-specific, device-specific, or genuinely a line issue.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Baseline detection</strong> — after a few weeks of data, the dashboard shows "your typical download speed is 47 Mbps ± 5 Mbps" so anomalies become visible without user effort.</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the developer gets (for the NuGet package audience)</h4>
<p class="font-claude-response-body break-words whitespace-normal"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">NetPace.Cloud.Client</code> library that developers can drop into their own applications to send test results to their own account. Immediate use case: developers building customer support tools who want to log connection quality when a user reports "the app is slow." Two lines of code and their support tickets now include actual network conditions rather than guesswork.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Whether this ships as a useful thing on its own</h4>
<p class="font-claude-response-body break-words whitespace-normal">Yes, comfortably. Personal history dashboards and shareable results are genuinely useful features that don't exist in NetPace today. If you stopped at Phase 1, NetPace would be materially better as a product, and the "give me a link to prove my ISP is throttling me" use case alone would drive some adoption.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Phase 2 — AWS IoT Core integration (fleet/IoT features)</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the end user gets</h4>
<p class="font-claude-response-body break-words whitespace-normal">This is where NetPace pivots toward the IoT roadmap you've written. The end user changes — no longer a single person testing their home broadband, but an operator running a fleet of devices.</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Fleet dashboard</strong> — a view showing all devices reporting in, their locations on a map, their current connection quality, and which ones haven't checked in recently (potential offline devices). This is what IoT operators pay real money for today.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Multi-carrier comparison at location</strong> — if a Raspberry Pi runs NetPace continuously with different SIM cards, the dashboard shows which carrier gives the best signal at that exact location. Directly useful for anyone deploying IoT devices who needs to pick the right SIM provider before shipping.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Coverage heatmap</strong> — points on a map coloured by signal quality, generated from all tests the fleet has run. Answers "will my device work at this location before I install it there." This is Feature 4 from your IoT roadmap.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Anomaly alerts</strong> — user configures "email me if any device signal drops more than 20 dBm from baseline" and the system fires when it happens. Matches Feature 13 from your roadmap. For a fleet operator with 100 devices, this is the difference between finding out about a problem when a customer complains and finding out an hour after it started.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Over-the-air configuration</strong> — user changes a test schedule from "hourly" to "every 15 minutes" via the dashboard, and the change propagates to the device without physical access. Matches the Device Shadow pattern in AWS IoT Core.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Remote firmware update</strong> — user pushes a new NetPace version to all their devices from the dashboard. High-value for anyone with devices in the field.</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Whether this ships as a useful thing on its own</h4>
<p class="font-claude-response-body break-words whitespace-normal">Yes, and this is where NetPace becomes potentially commercial. The IoT roadmap you've written already identified $99-999/month subscription pricing as viable for this feature set. Even without commercial intent, the fleet-operator persona has real pain that this addresses.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What justifies the ~8 weeks of work if you don't monetise</h4>
<p class="font-claude-response-body break-words whitespace-normal">Even purely as a hobby project, having a Raspberry Pi at home reporting continuous connection quality data with anomaly alerts is genuinely useful — you'd know within an hour if your ISP was underperforming, with evidence to raise it. And the dashboard itself is portfolio material.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Phase 3 — Infrastructure as Code</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the end user gets</h4>
<p class="font-claude-response-body break-words whitespace-normal">Nothing directly. This is the phase where the <em>user-facing value</em> is thinnest and the <em>training value</em> is highest. Worth being honest about.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the maintainer (you) gets</h4>
<p class="font-claude-response-body break-words whitespace-normal">The whole NetPace cloud can be brought up from cold in a fresh AWS account in under 10 minutes. This matters for three practical reasons:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Anyone who wants to run their own instance can.</strong> If a company doesn't want to send their test data to your cloud, they can deploy their own copy of the infrastructure in their own AWS account. <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">cdk deploy</code> and it's running. This is genuinely valuable for enterprise adoption — it removes "we can't put our data in your cloud" as an objection.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>You can nuke and rebuild without fear.</strong> If something goes wrong, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">cdk destroy</code> then <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">cdk deploy</code> and you're back to a clean state. Compare to hand-clicked infrastructure where the fear of breaking something means you tolerate mess indefinitely.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Cost stays under control.</strong> CDK makes it trivial to spin down non-production environments overnight. Solo hobby projects on AWS can quietly rack up bills; IaC makes them predictable.</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Whether this ships as a useful thing on its own</h4>
<p class="font-claude-response-body break-words whitespace-normal">Not in isolation, but it enables Phase 4 to scale without becoming operationally hostile. Also enables the "run your own copy" use case which is a real selling point if you ever pursue commercial adoption.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Honest framing</h4>
<p class="font-claude-response-body break-words whitespace-normal">If the training value evaporated, you'd still want Phase 3 because Phase 4 becomes painful without it. But it's the least "user visible feature" phase, and worth naming that.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Phase 4 — Observability and scaling</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the end user gets</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Reliability visible.</strong> A status page at <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">status.netpace.bettersoftware.uk</code> showing service uptime, current response times, incident history. Users can check "is the NetPace cloud down or is my connection down" — which is the exact question every user of every cloud service asks at some point.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Faster support.</strong> When a user reports "my test uploaded but didn't appear on the dashboard," you can trace the request through the system in X-Ray and find where it failed within minutes instead of hours.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Bulk device testing works.</strong> The IoT roadmap has a Feature 8 (Bulk Device Testing) for manufacturers who need to validate hundreds of devices simultaneously. Without container orchestration (EKS or ECS), that feature can't scale beyond a handful of parallel tests. With it, testing 500 devices in parallel becomes real.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Cost dashboards.</strong> Users on the enterprise tier can see their own usage and costs, matching the "carrier cost analysis" feature (Feature 17) in your IoT roadmap.</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">What the maintainer gets</h4>
<p class="font-claude-response-body break-words whitespace-normal">Confidence to leave the system running unattended. Right now if NetPace cloud existed and had users, you'd feel obliged to check it constantly because failures would be silent. With Phase 4 in place, the system tells you when it's unhappy, and you don't need to babysit.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Whether this ships as a useful thing on its own</h4>
<p class="font-claude-response-body break-words whitespace-normal">Yes, but the value depends on there being users. Observability with 3 users is overkill; observability with 300 users is essential. This is the phase where "if the product works, keep building; if it doesn't, stop here" is the right call. Don't do Phase 4 speculatively — do it when Phase 2 has produced enough real usage to justify it.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">A different way of reading the plan</h3>
<p class="font-claude-response-body break-words whitespace-normal">The four phases each carry a different balance of user-visible feature value vs. training value. Roughly:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Phase | Feature payoff | Training payoff
-- | -- | --
1 — NetPace Cloud | High | Solid
2 — IoT Core | Very high | Very high
3 — IaC | Low direct, high enabling | Very high
4 — Observability | High but user-count dependent | High

</div>
<p class="font-claude-response-body break-words whitespace-normal">If you were to prune this plan by feature value alone, Phase 2 is the strongest — it's where NetPace becomes an IoT product rather than a network speed test tool, and the AWS IoT skills it builds are directly saleable in the FS market. Phase 1 is necessary infrastructure to make Phase 2 work. Phase 3 is enabling but doesn't ship visible features. Phase 4 is contingent on Phase 2 succeeding.</p>
<p class="font-claude-response-body break-words whitespace-normal">If you were to prune by training value alone, the order is Phase 2 &gt; Phase 3 &gt; Phase 1 &gt; Phase 4. Phase 3 is a stronger training payoff than Phase 1 because the AWS Solutions Architect Professional syllabus leans heavily on IaC.</p>
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Recommended pruning if energy is limited</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>If you only do one phase</strong>, do Phase 1 and stop. It produces a shippable NetPace improvement and covers foundational AWS services.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>If you do two</strong>, do Phases 1 and 2. Phase 2 is where NetPace becomes materially more interesting as a product and where the AWS IoT expertise becomes credible on the CV. This is the highest-value stopping point.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>If you do three</strong>, add Phase 3 for the training payoff and the "run your own copy" feature. Skip Phase 4 unless real usage justifies it.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Only do all four</strong> if Phase 2 has produced enough traction that Phase 4 is genuinely warranted — not as a training exercise.</li></ul><!--EndFragment-->
</body>
</html>