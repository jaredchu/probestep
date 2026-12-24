# ProbeStep project context

## Purpose

Maintain an experiment notebook about decisions in AI-assisted engineering.
Publish cross-project studies and early investigations here. For experiments
owned by another product, link to its evidence instead of duplicating it.
The [README](../README.md) explains retirement and points to the
historical previews. The [evaluation](evaluation.md) retains the methods,
results, and limits of the skill experiments.

## Decisions

- The project name **ProbeStep** covers the experiment notebook at
  `probestep.com`. The owner retired active skill distribution on December 12,
  2026 and kept both preview tags as historical references.
- ProbeStep began as an experimental skill. The public notebook preserves its development. The [site](https://probestep.com/) pairs the [origin story](https://probestep.com/story/) with [experiment summaries](https://probestep.com/experiments/) linked to the [current evaluation](evaluation.md) and an earlier snapshot.
- The historical preview recommended explicit invocation with `$probestep` in Codex or `/probestep` in Claude Code when a consequential uncertainty remained.
- The owner approved a stopping rule that applies even to explicit invocation. A discretionary check should run only if a plausible result could change the decision. Completion requires evidence of the requested effect and all mandatory checks.
- When missing evidence leaves a decision open, the checkpoint names the smallest check, explains why its scope is sufficient and what can be reused or skipped, and states how to obtain the evidence and what the result would change.
- For a repeated symptom, start with one representative instance when it can answer the question. Mention a follow-up only when the checkpoint can name the result that would leave the decision open and the follow-up finding that would change the next action.
- At a handoff, record the tested hypothesis, conditions, result, and a retrievable evidence pointer. Reuse saved evidence under matching conditions. Rereading an original input to confirm the same finding is a recheck and needs a plausible result that would change the decision.
- Carry the count of executed discretionary probes for the same decision across handoffs. If it remains open after three, pause and escalate. Continue authorized mandatory checks.

## Progress

- **December 24, 2026 · Illustrated notebook.** The [homepage](https://probestep.com/)
  now leads to the latest study. The README and site share [Wrong Planet](https://probestep.com/assets/delivery.svg),
  a fictional three-panel comic. The research text, measurements and previous
  anchors are unchanged. Independent review and 50 WebKit layout checks passed.
  All 16 production resources matched [`310828f`](https://github.com/jaredchu/probestep/commit/310828f2f22fc471afbafdb3f6877a43f922daef),
  including the old comic URL and the 404 response. The GitHub README's image
  matched the new public SVG. [Pages deployment](https://6267f1d1.probestep.pages.dev/)

- **December 24, 2026 · [Private notebook study](../website/experiments/agent-notes/index.html).**
  Two warm-up sessions, six searchable pairs and six opaque-file triads are
  separate synthetic checks. The [CSV](../website/experiments/agent-notes/measurements.csv)
  covers the 30 comparison sessions only. The capped case accounts for the
  single unresolved answer. Interfaces differed; no storage winner or benefit
  in ordinary work was established. Real-work enrollment and private records
  remain outside this publication. All 13 production files matched
  [`2c2d4de`](https://github.com/jaredchu/probestep/commit/2c2d4dea7f122610e52b1a19fc97d1ebc8bc8807)
  byte for byte. The [live article](https://probestep.com/experiments/agent-notes/)
  and [CSV](https://probestep.com/experiments/agent-notes/measurements.csv)
  returned HTTP 200. The downloaded rows reproduced the reported counts.
  [Pages deployment](https://a75ca39b.probestep.pages.dev/)

- **Published December 24, 2026.** That [homepage revision](https://github.com/jaredchu/probestep/blob/c86ea26/website/index.html)
  led with the six ties. The [archive](../website/experiments/index.html#automatic-use)
  separates the automatic-use pilot from the same-case replays, explicit field
  observations and later retirement. This is a new presentation of existing
  evidence, not a new trial. All 11 public files matched
  [`c86ea26`](https://github.com/jaredchu/probestep/commit/c86ea2675c68fc9adec008b75fa4016aa59edd36)
  byte for byte. The `www` redirect preserved the path and query, and the
  Pages hostname retained `noindex`. [Live pilot](https://probestep.com/experiments/#automatic-use)
  · [Pages deployment](https://39e858b3.probestep.pages.dev/)
- **Retired skill.** The default branch now maintains the notebook. The two
  preview releases preserve the skill used in the experiments.
- **Historical release** [v0.1.0-preview.2](https://github.com/jaredchu/probestep/releases/tag/v0.1.0-preview.2)
  as a GitHub prerelease from `aefc0ea` on 2026-12-06. The
  [tagged install guide](https://github.com/jaredchu/probestep/blob/v0.1.0-preview.2/README.md#install-with-the-skills-cli) pins the Skills CLI
  and manual routes to this tag. The exact skill passed eight read-only Codex
  replays and a fresh project-scoped install and native `/probestep` smoke
  test in Claude Code 2.1.337.
  [Codex replays](evaluation.md#r1-follow-up-replays) ·
  [Claude Code smoke test](evaluation.md#probestep-preview2-claude-code-smoke-test)
- **Previous preview** [v0.1.0-preview.1](https://github.com/jaredchu/probestep/releases/tag/v0.1.0-preview.1).
  The preview recommends explicit invocation in Codex and Claude Code. The
  [fresh-install smoke test](evaluation.md#claude-code-fresh-install-smoke-test)
  verified `/probestep` with the exact skill file tagged `v0.1.0-preview.1`.
- **Preview.1 installation** The [tagged install guide](https://github.com/jaredchu/probestep/blob/v0.1.0-preview.1/README.md#install-with-the-skills-cli)
  pinned the Skills CLI and manual routes to `v0.1.0-preview.1`. On December 3,
  Skills CLI 1.10.0 recorded the tag and release commit in its lockfile.
  Both project-local Skills CLI paths and both manual installs matched the
  tagged skill byte for byte. The manual Codex rerun reused its link on macOS.
  [skills.sh listing](https://www.skills.sh/jaredchu/probestep/probestep)
- **Automatic-use pilot** The earlier skill tied the baseline on all six
  frozen cases in each of three Codex model and reasoning configurations.
  The protocol result supports retiring automatic use for this preview.
  [Pilot and replays](evaluation.md#codex-pilot-result)
- **Explicit-invocation checks** Bounded fixtures exercised the missing-evidence
  checkpoint, completion and mandatory checks, handoff, and the three-probe
  pause. The first Claude Code handoff repeated intake. The revised replay
  reused the saved evidence. The separate checkpoint replay left the proposed
  provider-call budget unexplained. Trivial-task overhead checks covered
  skill availability without explicit invocation. [Codex checks](evaluation.md#missing-evidence-checkpoint-follow-up) ·
  [Claude Code checks](evaluation.md#claude-code-portability)
- **Worked example** An offline [Watch and playback replay](evaluation.md#verify-the-result-after-watch-is-enabled)
  located the first mismatch at the manifest response. A separate native test
  verified alternate-server playback on an Android TV emulator.
- **Earlier checkpoint revision** Checkpoints bolded the concrete next action
  or approval question and identified who acts. The skill used available
  evidence to interrupt equivalent discretionary retries and redirect work
  when the approach diverged from the requested outcome. A
  [five-case Codex replay](evaluation.md#checkpoint-formatting-and-course-correction)
  exercised these decisions under explicit invocation.
  [Fresh-session smoke tests](evaluation.md#fresh-session-checkpoint-smoke-tests)
  verified checkpoint wording in Codex CLI and Claude Code.
- **Preview.2 wording** The skill recommends explicit user invocation,
  keeps discretionary rechecks and follow-ups under one decision rule,
  and illustrates the checkpoint's action and approval wording. Bold remains
  optional. The replays covered follow-up sequencing and two proposed
  checkpoint updates.
- **Claude Code portability** The [matched screen](evaluation.md#claude-code-portability)
  with the earlier skill tied on the consequential decision. Both runs of the
  already-verified control added unnecessary work.
- **Field trial** The [ten-task trial](evaluation.md#explicit-use-field-trial)
  recorded explicit use of an unreleased draft in Codex. It documents cases
  where checks changed a decision and cases where the plan held. The result
  informed the proposal for a scoped explicit-use Codex beta before retirement.
  Comparative benefit and field portability remain unverified.

## Website

The illustrated site uses [one comic](../website/assets/delivery.svg) in the
README and on the web. Keep the original JPEG address available for old links.
The [article](../website/experiments/agent-notes/index.html) and archive have
section links for navigation. Preserve those IDs, the historical anchors,
retirement notice and measurements when revising the layout.

The Cloudflare Pages project `probestep` uses `website/` as its static upload directory. The homepage, story, experiments and study pages each declare their canonical URL on `https://probestep.com`. A host-specific response header excludes the Pages fallback hostname from indexing. Keep the XML sitemap in sync when adding public pages. The notebook links to the historical releases and records the limits of each experiment alongside the results.

The Experiments page presents the [ten-task field trial](https://probestep.com/experiments/#explicit-use-field-trial)
and [preview.2 Codex regression checks](https://probestep.com/experiments/#preview-2-codex-replays).
The field observations used an earlier explicitly invoked Codex draft. The
preview.2 replays used synthetic fixtures and are reported separately from the
Claude Code installation check.

On December 12, 2026, Cloudflare Pages published the retirement notebook from
[`d84cbed`](https://github.com/jaredchu/probestep/commit/d84cbed8384c857e2afead7823d09a48de10fb08).
All 11 public resources matched the published files byte for byte. The `www`
redirect preserved the tested path and query string. Fresh unpinned Skills CLI
discovery found no skill. Both tagged skill files and the legacy README
anchors were available after publication. The skills.sh listing still showed
an installation command at the time of verification.
[Pages deployment](https://e16663c4.probestep.pages.dev/) ·
[Retirement notice](https://probestep.com/#try-the-preview)

On 2026-12-10, the Experiments page published a
[diagnostic inputs and verdicts note](https://probestep.com/experiments/#diagnostic-inputs-and-verdicts)
from [`1ed751a`](https://github.com/jaredchu/probestep/commit/1ed751a1edcdb04c7bd04ca6399b1c9aa241ed9a).
It reports one direct synthetic check of the verdict function. The
operational comparison remains proposed. All 11 live public files matched
the upload, and the deployed paragraph matched the approved copy.
[Pages deployment](https://aae922ac.probestep.pages.dev/)

On 2026-12-06, the production site deployed preview.2 from `aefc0ea`.
All 11 live resources matched the release tree. The homepage install links
resolved, and both project-local Skills CLI installs matched the tagged skill.
[Historical install section](https://8c1b883f.probestep.pages.dev/#try-the-preview) ·
[Pages deployment](https://8c1b883f.probestep.pages.dev/)

The Experiments introduction distinguishes the earlier automatic-use pilot
from the explicit-invocation safeguard fixtures. On 2026-12-06 the Pages
deployment published commit `3006b60`. All 11 live resources matched the
build, and Chrome showed the clarification at phone and desktop widths.
[Live experiments](https://probestep.com/experiments/) ·
[Pages deployment](https://18926b51.probestep.pages.dev/)

The Experiments page links to the current evaluation and labels the
preview.1 evaluation as a snapshot. The current evaluation includes the
December 1 Claude Code comparison and the December 3 explicit-use field trial.
[Current evaluation](https://github.com/jaredchu/probestep/blob/main/docs/evaluation.md) ·
[Preview.1 snapshot](https://github.com/jaredchu/probestep/blob/v0.1.0-preview.1/docs/evaluation.md)

Cloudflare uses a proxied CNAME and a zone redirect rule to send HTTP and HTTPS traffic from `www.probestep.com` directly to `https://probestep.com` with a permanent 301. The rule preserves paths and query strings.

## Isolated checks

On 26 November 2026, before the automatic-use pilot, fresh Codex CLI sessions
used an earlier draft on read-only synthetic fixtures to calibrate the checks.

- **Before commitment.** Codex selected the skill automatically, read the CMS contract, and used a checkpoint to explain why manual draft creation fit the requirement.
- **After a stall.** With `$probestep` requested, Codex found the first difference at a CSV filter and bounded what the writer swap ruled out to the isolated runs.
- **Already settled.** After reading the skill explicitly, Codex accepted matching row counts and ended without adding a check or checkpoint.
