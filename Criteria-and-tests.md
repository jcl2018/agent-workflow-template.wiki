# Criteria and tests

One-time snapshot of every criterion and the tests that enforce it. It is generated from the feature pages and the regression table, and it is not kept up to date automatically.

## Delivery

**DEL-5** (Unreviewed): Every goal starts from done lines that can't change once it starts.

- `DEL-1` (land, seen failing 2026-11-07)
- `frozen-done-lines` (land, seen failing 2026-11-07): a changed done line stops the goal

**DEL-6** (Unreviewed): A goal gets the process its risk needs, and every level starts with a design.

- `DEL-2` (land, seen failing 2026-11-07)
- `DEL-3` (land, seen failing 2026-11-07)
- `design-every-level` (land, seen failing 2026-11-07): every level starts at design

**DEL-7** (Unreviewed): No agent judges its own work, and a judge always has a change to read.

- `no-self-judging` (land, seen failing 2026-11-07): the judge sees only its pack in an empty folder
- `DEL-4` (land, seen failing 2026-11-07): judge refuses an empty diff

**DEL-8** (Unreviewed): A goal that keeps failing stops and says why.

- `stop-after-3-tries` (land, seen failing 2026-11-07): three failed tries stop the goal with a finding

**DEL-9** (Unreviewed): The loop stops at a pull request, and only the owner merges.

- `never-merges` (land, seen failing 2026-11-07): no script calls gh pr merge

## Documentation

**DOC-4** (Unreviewed): A page that has fallen behind the code is caught before it reaches the wiki.

- `DOC-1` (land, seen failing 2026-11-07): stale found
- `DOC-2` (land, seen failing 2026-11-07): publish refused stale
- `stale-merge-order` (land, seen failing 2026-11-07): clean after the merge, with the parents the other way round

**DOC-5** (Unreviewed): Wiki pages written elsewhere stay as they are unless the owner names them.

- `DOC-3` (land, seen failing 2026-11-07): refused to replace

**DOC-6** (Unreviewed): Every feature page has the same four sections and a chart for every command.

- `four-sections` (land, seen failing 2026-11-07): wrong sections fail
- `flow-charts` (land, seen failing 2026-11-07): a bullet command with no chart fails

**DOC-7** (Unreviewed): Every criterion names the tests that enforce it.

- `names-enforcer` (land, seen failing 2026-11-07): unenforced criterion fails

**DOC-8** (Unreviewed): Anyone reading a page can see which criteria the owner hasn't reviewed.

- `unreviewed-banner` (land, seen failing 2026-11-07): an Unreviewed criterion needs the banner

**DOC-9** (Unreviewed): A reviewed criterion that changes goes back to Unreviewed and is named in the report, and no check blocks the change.

- `returned-on-change` (land, seen failing 2026-11-07): sync returns it
- `returned-in-report` (land, seen failing 2026-11-07): report names a returned criterion
- `change-not-blocked` (land, seen failing 2026-11-07): no check blocks a changed criterion

## Monitoring

**MON-14** (Unreviewed): What waits on the owner comes first, retired work leaves it, and the board reports only real changes.

- `MON-2` (land, seen failing 2026-11-07): a retired goal leaves Waiting on you
- `waits-first` (land, seen failing 2026-11-07): six sections in order, with content
- `MON-11` (land, seen failing 2026-11-07): (a field the old board lacks|gh failing to answer) is no change

**MON-15** (Unreviewed): Goals that would collide never run together, and what each waits on stays on the map.

- `MON-1` (land, seen failing 2026-11-07): the overlapping goal is held
- `dependencies-on-map` (land, seen failing 2026-11-07): a dependency survives its goal starting

**MON-16** (Unreviewed): One failure stops only its own goal.

- `one-failure` (land, seen failing 2026-11-07): a failed goal leaves the others running

**MON-17** (Unreviewed): Every session is tracked, and a goal that has landed or been taken over is left alone.

- `MON-3` (land, seen failing 2026-11-07): record marked external, no process started
- `sessions-tracked` (land, seen failing 2026-11-07): a tracked session has a lane, a box, an arrow and a row in Runs
- `MON-9` (land, seen failing 2026-11-07): (a landed goal with an empty pr field|a mender running after its goal lands)
- `MON-10` (land, seen failing 2026-11-07): a goal a session has taken over gets no mender
- `MON-13` (land, seen failing 2026-11-07): a failed goal waits before a mender starts
- `no-pid-left-alone` (land, seen failing 2026-11-07): (report never marks a goal with no pid failed|watch never marks a goal with no pid failed|a goal with no pid is never mended)

**MON-18** (Unreviewed): The governing session only governs: every POC and goal runs somewhere else.

- `MON-4` (land, seen failing 2026-11-07): start: no line runs in the governing session
- `MON-8` (land, seen failing 2026-11-07): skills/workflow-delivery/SKILL.md says the operation session governs only

**MON-19** (Unreviewed): A POC answers without changing the repo, and only a finished answer can become a goal.

- `MON-5` (land, seen failing 2026-11-07): a POC that writes is marked failed
- `MON-6` (land, seen failing 2026-11-07): the board shows the POC finished with its answer
- `MON-7` (land, seen failing 2026-11-07): promote refuses a POC that has not finished
- `MON-12` (land, seen failing 2026-11-07): promote keeps the goal in the same session

## Regression

**REG-4** (Unreviewed): A test counts only after it has been seen failing.

- `REG-1` (land, seen failing 2026-11-07): unproven row blocks
- `tests-seen-failing` (land, seen failing 2026-11-07): a test that can.t fail stays unproven

**REG-5** (Unreviewed): A failure already known doesn't block work or open an issue.

- `REG-2` (land, seen failing 2026-11-07): known doesn.t block or open an issue

**REG-6** (Unreviewed): Without a GitHub token, nothing reaches GitHub.

- `REG-3` (land, seen failing 2026-11-07): no token: dry run, no gh call

**REG-7** (Unreviewed): A failing test keeps one issue until it passes.

- `one-issue` (land, seen failing 2026-11-07): failure opened an issue

**REG-8** (Unreviewed): Every test belongs to exactly one criterion.

- `one-link` (land, seen failing 2026-11-07): a test with no criterion fails

## Release

**REL-4** (Unreviewed): Every release says how to verify it by hand.

- `REL-1` (land, seen failing 2026-11-07)

**REL-5** (Unreviewed): A release is only ever a draft, and it merges nothing.

- `REL-2` (land, seen failing 2026-11-07)

**REL-6** (Unreviewed): An unattended goal cuts a release only if the owner turned that on or said so.

- `REL-3` (land, seen failing 2026-11-07)

**REL-7** (Unreviewed): A release is refused while a criterion is unmet.

- `refused-unmet` (land, seen failing 2026-11-07): cut refuses a missing row

**REL-8** (Unreviewed): A breaking change always asks the owner.

- `breaking-asks` (land, seen failing 2026-11-07): breaking change waits

**REL-9** (Unreviewed): Docs-only work never releases.

- `docs-only` (land, seen failing 2026-11-07): docs only leaves

## Health

**HLT-1** (Unreviewed): Running the check twice on a repo that hasn't changed prints exactly the same lines.

- `HLT-1` (land, seen failing 2026-11-07): two runs print the same lines

**HLT-2** (Unreviewed): A script over 20 KB is a failure, and one at 90 percent of that or more is a warning, each with a line saying how to fix it.

- `HLT-2` (land, seen failing 2026-11-07): over 20 KB is a FAIL with a fix

**HLT-3** (Unreviewed): A stale or missing wiki page shows up as a line naming the page.

- `HLT-3` (land, seen failing 2026-11-07): a stale page shows as a docs row naming it

**HLT-4** (Unreviewed): A criterion with no regression test shows up as a failure naming the criterion.

- `HLT-4` (land, seen failing 2026-11-07): a criterion with no row is a FAIL

**HLT-5** (Unreviewed): When a rule can't read what it needs, it says so and the verdict is never green.

- `HLT-5` (land, seen failing 2026-11-07): no sibling script: UNREAD and not green

**HLT-6** (Unreviewed): The check changes nothing: no file, commit, branch or stash.

- `HLT-6` (land, seen failing 2026-11-07): check writes no file and makes no commit

