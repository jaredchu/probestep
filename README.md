# ProbeStep

ProbeStep is an experimental, open-source debugging skill for Codex and Claude Code. It helps an agent choose the smallest check that could change the next action when a task stalls or a consequential assumption remains untested.

The [ProbeStep notebook](https://probestep.com/) tells [the story behind the skill](https://probestep.com/story/) and reports [the experiments and their limits](https://probestep.com/experiments/).

For example, before building a CMS integration, check whether its API supports the one draft operation the project depends on. When an acceptance test fails despite passing unit tests, compare their conditions and find where the behavior first differs.

![A quick CMS test says “Drafts unsupported.” A coding agent starts erasing its integration blueprint and says, “Good thing I wrote the plan in pencil.”](website/assets/quick-test-comic.jpg)

**Preview.** Invoke ProbeStep explicitly when the next action depends on a consequential uncertainty. Automatic selection remains experimental.

The earlier Codex pilot tied the baseline on all six cases across three model configurations. Later fixture tests exercised completion evidence, handoffs, and the pause after three discretionary probes. Field benefit on new tasks remains unmeasured. [Evaluation methods and results](docs/evaluation.md)

## Install with the Skills CLI

[Browse ProbeStep on skills.sh](https://www.skills.sh/jaredchu/probestep/probestep).
With Node.js 22.20+ and Git, run this from the project where you want to use the
[v0.1.0-preview.2 release](https://github.com/jaredchu/probestep/releases/tag/v0.1.0-preview.2).
Keep the agent names for the clients you use.

```sh
npx skills add jaredchu/probestep@v0.1.0-preview.2 --skill probestep --agent codex claude-code
```

Start a fresh session and invoke `$probestep` in Codex or `/probestep` in Claude Code.

## Clone the preview for manual installation

Run this once in the directory where you want to keep the release checkout.

```sh
git clone --depth 1 --branch v0.1.0-preview.2 https://github.com/jaredchu/probestep.git probestep-preview
```

## Try it in Codex

Run this from the parent of the [release checkout](#clone-the-preview-for-manual-installation).

```sh
(
  set -e
  preview_skill=$(cd ./probestep-preview/skills/probestep && pwd -P)
  codex_skills="$HOME/.agents/skills"
  installed_skill="$codex_skills/probestep"
  mkdir -p "$codex_skills"
  if [ -L "$installed_skill" ] && [ "$(readlink "$installed_skill")" = "$preview_skill" ]; then
    exit 0
  fi
  ln -s "$preview_skill" "$codex_skills/"
)
```

Rerunning the command reuses the existing link to this checkout. If the install
path is occupied by another copy, move that copy aside before installing the
preview. Keep the release checkout in place while Codex uses the link.

Start a fresh Codex session and invoke `$probestep`.

## Try it in Claude Code

Run this from the project where you want to use ProbeStep. Replace
`/path/to/probestep-preview` with the path to the
[release checkout](#clone-the-preview-for-manual-installation).

```sh
mkdir -p .claude/skills/probestep
cp "/path/to/probestep-preview/skills/probestep/SKILL.md" .claude/skills/probestep/SKILL.md
```

Start a fresh Claude Code session and invoke `/probestep`.

See the [skill source](skills/probestep/SKILL.md) for the workflow, the [evaluation](docs/evaluation.md) for Codex and Claude Code test results, and the [project context](docs/context.md) for current status.

## Credits and license

Created and maintained by [Jared Chu](https://github.com/jaredchu), with development and evaluation contributions from [OpenAI Codex](https://github.com/codex) and Anthropic Claude.

Licensed under the [MIT License](LICENSE).
