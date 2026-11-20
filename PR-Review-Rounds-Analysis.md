Working notes, not a decision. This page looks at why a pull request that was developed and tested carefully still comes back from the automatic `/gaffer:review-pr` with things to fix. It lists what the review history shows and suggests some directions. Nothing here has been acted on yet.

Analysed on 19 November 2026, over 23 pull requests (#535 to #577: 15 merged, 8 open). That is 45 review rounds and about 180 inline comments, each lined up against the branch's commits.

## How a pull request flows today

1. `/gaffer:build` builds the issue test-first.
2. `/gaffer:verify` runs the suite, then **Review A**: the generic `pr-review-toolkit` reviewers plus `/gaffer:review-slop`, over one round. It fixes and commits what they find. Its findings appear only in the terminal report.
3. `/gaffer:raise-pr` opens the pull request, and **Review B** (`/gaffer:review-pr`) runs in CI against `REVIEW.md`.
4. The maintainer asks "help me decide, what if any, PR review comments we should address", then "proceed as you recommend". The fixes are made in the terminal or by `@claude` on GitHub. A `review-followup` round may follow.

## Findings

### 1. Review A and Review B judge against different rules

Every pull request carries an "apply /gaffer:verify review findings" commit, yet Review B still found at least one Major in 13 of 23. Review A uses the generic `pr-review-toolkit` reviewers. Only Review B reads `REVIEW.md`, whose *Severity* section makes any breach of a `CONVENTIONS.md` rule a Major. So about a third of the Majors are things Review A cannot see by design.

The 24 first-round Majors, sorted by kind:

| Kind | Count | Examples |
|---|---|---|
| Breaks a NetPace rule | 8 | `Assert.Contains` on output instead of a snapshot (#541, #542, #546); an invented `SCENARIO:` marker (#541); a test that pins mechanism (#564); RED-GREEN evidence not recorded (#550, #561); the Windows hand check not done (#572) |
| Missing test, or a test that cannot fail | 9 | "no test fails if this is reverted" (#535, #560, #564 twice, #565, #575 twice); assertions met by the usage text alone (#561) |
| Real behaviour bug | 7 | a probe timeout treated as Ctrl-C (#541); the Pinging row missing until the first answer (#541); LibreSpeed uploads skipping the redirect probe (#546); non-Unicode column width (#562); failed requests reported as never run (#575) |

Only the last row is the kind of finding a second, independent review exists to catch. In #550, Review B's one Major was about Review A's own fix commit.

### 2. Fixes made after the review create the next round's findings

Almost every follow-up round found something new in the fix itself:

| Pull request | New in the follow-up round |
|---|---|
| #535 round 2 | 1 Major (the fix had no test) and 2 Minor |
| #546 round 2 | 2 Major (both fixes untested) |
| #539 round 2 | 5 Minor, on a setting added mid-review |
| #542 round 2 | 4 Minor |
| #564 rounds 2 and 3 | 4 Minor, then 2 Minor |
| #541 round 2 | 2 Minor |

`/gaffer:verify` dropped its own repeated review rounds because they "fed themselves". The same loop now runs on the pull request.

### 3. The `@claude` fix jobs on GitHub work blind

The jobs say so themselves:

- "I couldn't run the tests or reply on the thread" (#536).
- "Nothing has been built or tested yet… I edited four snapshots by hand, because I couldn't regenerate them" (#536).
- "I couldn't build, test or run the link check" (#539).
- "This job can't run the rebase" (#538).

Untested fixes land on the branch, and the next review round picks up what they got wrong.

### 4. The manual triage repeats work the review already did

Every review already ends with **Merge** or **Merge after addressing** named items, and separates blocking from optional. The maintainer's decisions fall into a few repeated shapes: Majors only (#536 round 1), Majors plus trivial Minors (#541), the Minors too with the simplest change (#536 round 2), or a list of item numbers (#538, #539). Reviews run to 4,000 to 10,000 characters, so working out which shape applies is the step that costs the time.

### 5. Some of the noise is already gone

On #536 to #541 (9 and 10 November) the review re-raised every unaddressed Minor inline ("Raising this once more…"). Since Minors became unverified notes in the summary, inline comments have fallen from about 28 per pull request to between 0 and 3. First-round Majors have fallen too: 5 of the first 7 pull requests had one, against 3 of the last 8.

### 6. The no-human verdict never changes

"Merge with no human review" read **no** on all 45 rounds. Any logic under `src/` is at least Medium, so in this repository the line carries no information.

## Recommendations

These are directions to discuss, not designs.

1. **Give Review A the same rules as Review B.** Let `/gaffer:verify`'s reviewers read `REVIEW.md` → *Severity* and the *Testing* and *Acceptance criteria* rules in `CONVENTIONS.md`, or run Review B's checks as Review A. Sharing the rules does not bias Review B, which still sees none of Review A's findings. This targets the 8 rule breaches, and it is a change to gaffer, not to NetPace.
2. ~~**Turn the rule checks a script can do into scripts.**~~ **Not worth doing**, decided on 20 November 2026. Checked against the code, few of the rule Majors can be matched by pattern:
   - *Snapshot rule.* The console tests already hold about 100 targeted `Assert.Contains` checks on output, across 27 files, and most are allowed by the carve-out in `CONVENTIONS.md` → *Testing* for "one specific line present or absent". The breaches in #541, #542 and #546 differ from those in intent, not in pattern, so a script could only guess.
   - *Invented `SCENARIO:` markers.* Leaving these to review was a deliberate decision, recorded in `scripts/traceability-check.sh` and `CONVENTIONS.md` → *Acceptance criteria*. A check limited to markers the branch adds would work, but it would have caught one Major (#541).
   - *The rest.* Missing RED-GREEN evidence, the Windows hand check and tests that pin mechanism cannot be scripted.

   At best this catches 1 to 4 of the 24 Majors, not the 8 first suggested. The dry-run review in recommendation 1 applies the same rules as Review B and catches the judgement cases too.
3. **Ask "would a test fail if this were reverted?" before the pull request.** That one question accounts for 9 Majors raised after the pull request opened. `pr-test-analyzer` does not ask it the way Review B's Tests pass does.
4. ~~**Fix review findings where the suite can run.**~~ **Not worth doing**, decided on 20 November 2026. `@claude` made review fixes on six pull requests (#536, #538, #539, #541, #561, #563), all between 9 and 17 November. Since #546, review fixes have mostly been made locally, where the suite runs, and recommendation 1 would move the Major fixes on chain-built pull requests there too. Letting the `@claude` job build and test would mean adding .NET, `dotnet` and `gh` permissions and a way to accept snapshots, for a use that has largely stopped. The working rule instead: make code fixes locally, and use `@claude` for questions. Revisit if code-fix requests to `@claude` come back.
5. **Decide what a follow-up round is for.** If it confirms the fixes and raises only Majors on the new changes, the chain ends. If it reviews the new changes in full, it keeps finding Minors in its own fixes.
6. **Only then, consider automating the "help me decide" step.** Once the first four cut the Major rate, what remains is mostly deciding which Minors are cheap. That could become a fixed policy or a command, but it is worth waiting until there is less to decide.

Suggested order: 1 first (largest effect), then 3, then decide on 5.

## Limits of this analysis

- Review A's findings were not visible, since by design they live only in `/gaffer:verify`'s terminal report.
- The maintainer's terminal triage conversations were not visible either. The triage pattern is inferred from `@claude` requests on the pull requests and the commits that followed.
- Severity counts come from each review's own summary. Where a summary gave no count line, findings were counted from the inline comments.
