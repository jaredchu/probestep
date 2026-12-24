# ProbeStep

[Notebook](https://probestep.com/) · [Experiments](https://probestep.com/experiments/) · [Origin story](https://probestep.com/story/) · [Historical previews](#historical-previews)

**An engineering notebook about coding agents.** We publish the question, the comparison and the decision the evidence changed. The original skill was retired on December 12, 2026.

![A robot says “Sent!” A letter crosses space. But delivered? An alien holds it up and asks, “Is this for Earth?”](website/assets/delivery.svg)

*Wrong Planet* · A fictional example. A receipt confirms submission. Check the intended destination before calling it a delivery.

## From the notebook

[When does a coding agent need a private notebook?](https://probestep.com/experiments/agent-notes/)
compares resource discovery with a job log, a Markdown list and a SQLite
prototype. The [measurements](https://probestep.com/experiments/agent-notes/measurements.csv)
cover two synthetic comparisons, not the warm-up or a real-world trial.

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
