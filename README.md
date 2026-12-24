# ProbeStep

ProbeStep is an [experiment notebook](https://probestep.com/) about AI-assisted
engineering. We report what we compared, what happened, and which decision
the evidence changed. The standalone skill was retired on
December 12, 2026. The [story](https://probestep.com/story/) and
[experiments](https://probestep.com/experiments/) describe what we tried, what
the tests showed, and which questions stayed open.

[When does a coding agent need a private notebook?](https://probestep.com/experiments/agent-notes/)
compares resource discovery with a job log, a Markdown list and a SQLite
prototype. The [measurements](https://probestep.com/experiments/agent-notes/measurements.csv)
cover two synthetic comparisons, not the warm-up or a real-world trial.

> Run the smallest authorized check on the actual path that could change your
> next action. Then act on the result.

For example, before building a CMS integration, check whether its API supports the one draft operation the project depends on. When an acceptance test fails despite passing unit tests, compare their conditions and find where the behavior first differs.

![A quick CMS test says “Drafts unsupported.” A coding agent starts erasing its integration blueprint and says, “Good thing I wrote the plan in pencil.”](website/assets/quick-test-comic.jpg)

The [earlier Codex pilot](https://probestep.com/experiments/#automatic-use) tied the baseline on all six cases across three model configurations. Later fixture tests exercised completion evidence, handoffs, and the pause after three discretionary probes. [Evaluation methods and results](docs/evaluation.md)

<a name="install-with-the-skills-cli"></a>
<a name="clone-the-preview-for-manual-installation"></a>
<a name="try-it-in-codex"></a>
<a name="try-it-in-claude-code"></a>

## Historical previews

The [preview.1](https://github.com/jaredchu/probestep/releases/tag/v0.1.0-preview.1)
and [preview.2](https://github.com/jaredchu/probestep/releases/tag/v0.1.0-preview.2)
releases preserve the original experiment. The [tagged preview.2 README](https://github.com/jaredchu/probestep/blob/v0.1.0-preview.2/README.md)
and [skill source](https://github.com/jaredchu/probestep/blob/v0.1.0-preview.2/skills/probestep/SKILL.md)
document the historical setup.

If you installed the skill with the Skills CLI, use `npx skills remove probestep`
in the same project or add `--global` for a global install. For a manual
install, remove the ProbeStep-specific link or copied folder from the client’s
skill directory. Start a fresh session and check that the skill no longer
appears. [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

## Credits and license

Created and maintained by [Jared Chu](https://github.com/jaredchu), with development and evaluation contributions from [OpenAI Codex](https://github.com/codex) and Anthropic Claude.

Licensed under the [MIT License](LICENSE).
