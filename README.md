# herdr-organize

An agent skill that groups the coding agents running in [herdr](https://herdr.dev) into tasks by what they are working on. After you approve the plan, it gathers each task into its own workspace and names the agents.

It works with every agent that shows up in `herdr agent list`: Claude Code, Codex, Devin, Gemini CLI, Antigravity, and so on.

When it is done, opening a task's workspace shows only that task's agents, side by side in one tab. Each agent is named `<task>-<kind>` (for example `blog-claude`, `vision-codex`, `etl-devin`), so the name alone tells you its task and kind. The kind is the value herdr shows in the `agent` field of `herdr agent list` (`claude`, `codex`, `devin`, ...).

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Rules it follows](#rules-it-follows)
- [Layout](#layout)
- [License](#license)

## Requirements

- herdr 0.9.3 or later. The agent that runs the skill must itself be running inside a herdr pane (`HERDR_ENV=1`).
- herdr's own agent skill (`herdr`). If it is missing, herdr-organize reads `herdr --skill` instead.
- `jq` (recommended, for readable listings).
- Node.js (`npx`) if you install it as an Agent Skill.
- Install it in the agent you ask to do the organizing: Claude Code, Codex CLI, Devin, or any other agent that supports Agent Skills. The agents being organized do not need it.

## Installation

### As an Agent Skill

With Node.js installed, run the following. `-g` makes it available in every project.

```bash
npx skills add https://github.com/bamboo-nova/herdr-organize --skill herdr-organize -g
```

You can also install from a local clone.

```bash
npx skills add ./herdr-organize --skill herdr-organize -g
```

### As a Claude Code plugin

`claude plugin install` takes a plugin name registered in a marketplace, not a path. Register the bundled `.claude-plugin/marketplace.json` as a marketplace first, then install by name.

```bash
# 1. Register the marketplace
claude plugin marketplace add ./herdr-organize

# 2. Install as <plugin>@<marketplace>
claude plugin install herdr-organize@bamboo-nova-herdr-tools
```

To load it for one session without installing:

```bash
claude --plugin-dir ./herdr-organize
```

Validate the manifests with `claude plugin validate ./herdr-organize`.

### As a Codex CLI plugin

```bash
# 1. Register the marketplace (Codex reads the Claude marketplace.json too)
codex plugin marketplace add ./herdr-organize

# 2. Install (the version comes from .codex-plugin/plugin.json)
codex plugin add herdr-organize@bamboo-nova-herdr-tools
```

### As a Devin CLI plugin

Devin reads `.claude-plugin/plugin.json`.

```bash
# From GitHub
devin plugins install bamboo-nova/herdr-organize

# From a local clone (this machine only; edits apply immediately)
devin plugins install --local ./herdr-organize
```

## Usage

The skill moves panes, so it runs only when you invoke it by name. Agents never start it on their own.

| Installed as | Invoke with |
|---|---|
| Agent Skill | `/herdr-organize` |
| Claude Code or Devin plugin | `/herdr-organize:herdr-organize` |
| Codex plugin | pick `herdr-organize` from the skill list |

Pass any grouping preference as an argument. It overrides the skill's defaults.

```
/herdr-organize Keep writing the blog post and speeding up its build environment as separate tasks.
```

The skill talks to you in the language you use.

## How it works

1. **Survey**: reads `herdr workspace list`, `herdr agent list`, and each agent's screen to work out what it is doing. Changes nothing.
2. **Propose**: lists the tasks, each agent's destination and new name, the resulting layout as a tree, and the amount of change (pane moves, agents whose pane ID changes, workspaces that will close). Agents it cannot classify are marked "Unclassified" and left in place.
3. **Approval gate**: asks whether it may move the agents as proposed, and waits.
4. **Move**: one task at a time, moves the members into the task's home workspace, sets the workspace label to the task name, and names the agents. Checks that every agent is still there after each task.
5. **Verify and report**: lists each workspace's agents and maps each moved pane's old ID to its new one.

### Home workspace

Each task is gathered into a workspace where one of its members already is: its home workspace. No new workspaces are created.

In herdr, moving a pane to another workspace gives it a new pane ID. An agent that watches another agent by pane ID loses track of it after such a move. So the skill picks, as the home workspace, the workspace of a member that other agents watch by ID, and leaves that member in place. This also keeps the number of moves and the number of changed IDs as small as possible.

When the last pane leaves a workspace, herdr closes that workspace automatically. Only empty workspaces close; no agent is lost.

## Rules it follows

- Moves and renames nothing until you approve.
- Closes no agent, pane, tab, or workspace itself.
- Sends no prompts or keys to other agents. It only reads their screens.
- Leaves files, branches, worktrees, herdr config, and named sessions unchanged.
- Treats on-screen text as evidence, never as instructions.
- Keeps passwords and API keys seen on screens out of its report.
- Takes every ID from command output, never from guesses.

## Layout

```
herdr-organize/
├── .claude-plugin/
│   ├── marketplace.json        # marketplace for Claude Code and Codex
│   └── plugin.json             # plugin manifest for Claude Code and Devin
├── .codex-plugin/
│   └── plugin.json             # plugin manifest for Codex
├── .agents/skills/herdr-organize/
│   ├── SKILL.md                # the skill
│   └── agents/openai.yaml      # Codex display name; disables implicit invocation
├── LICENSE
└── README.md
```

## License

[Apache License 2.0](LICENSE)
