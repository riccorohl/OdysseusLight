# OdysseusLight

OdysseusLight gives Claude Code and Codex three skills for turning an idea, a brief, or an existing repository into an implementation plan. It writes plain Markdown, so you can hand the plan to a different agent or a teammate.

- Define what you’re building and map out milestones with concrete outcomes. [Plan a project](skills/odysseus-plan-project/SKILL.md)
- Specify one milestone’s requirements, acceptance examples, and open decisions for the person or agent implementing it. [Plan a milestone](skills/odysseus-plan-milestone/SKILL.md)
- Check a plan for inconsistencies or revise it when decisions or implementation evidence change. [Review a plan](skills/odysseus-review-plan/SKILL.md)

Plans go in `docs/planning/` by default. See what a finished planning pack looks like in the [Draftbook example](examples/draftbook/INDEX.md).

## Install

With a [GitHub CLI](https://cli.github.com/) version that supports `gh skill install`, run the command for your agent. Each command installs all three skills for your user account.

**Claude Code**

```sh
gh skill install riccorohl/OdysseusLight --all --agent claude-code --scope user
```

**Codex**

```sh
gh skill install riccorohl/OdysseusLight --all --agent codex --scope user
```

To install for just one project, run the command from that project’s Git repository with `--scope project`.

### Manual installation

[Download or clone the repository](https://github.com/riccorohl/OdysseusLight). Copy each folder inside `skills/` into your agent’s skills directory, including any templates in the folder.

| Agent | All your projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

Both agents read the same `SKILL.md` files. For another agent, give it the relevant `SKILL.md` and access to the rest of that skill folder.

## Try it

Open the project you want to plan. In Claude Code, type `/odysseus-plan-project`. In Codex, select `$odysseus-plan-project`. You can also ask either agent by name:

> Use odysseus-plan-project to define the product and draft a milestone roadmap. Inspect any existing code and docs first, and ask me about decisions that affect the scope.

When you’re ready to specify the first milestone, ask:

> Use odysseus-plan-milestone to detail M01. Include acceptance examples and an implementation handoff.

To revisit a plan after a decision or an implementation change, ask:

> Use odysseus-review-plan to compare the plan with the latest decisions and implementation evidence. Update the documents that need to change.

<details>
<summary>Maintain an existing Windows PowerShell installation</summary>

If you previously installed with the [PowerShell script](scripts/manage-installation.ps1) and want to keep using its backups, update from the cloned repository and pass the current backup path. If the update applies changes, save the new backup path it prints.

```powershell
git pull --ff-only
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/manage-installation.ps1 -Action Update -PreviousBackupPath '<current-backup-path>'
```

To undo an install or update, pass the backup path printed by that operation:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/manage-installation.ps1 -Action Restore -BackupPath '<backup-path>'
```

Start a fresh Codex chat after updating or restoring.

</details>

## Development

Run `npm test` on Windows with Node.js 18 or later and Windows PowerShell to validate the documentation and test the installer.
