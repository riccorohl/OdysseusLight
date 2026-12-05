# OdysseusLight

OdysseusLight gives a coding agent three skills for turning an idea, a brief, or an existing repository into an implementation plan. It writes plain Markdown, so you can hand the plan to a different agent or a teammate.

- Define what you’re building and map out milestones with concrete outcomes. [Plan a project](skills/odysseus-plan-project/SKILL.md)
- Specify one milestone’s requirements, acceptance examples, and open decisions for the person or agent implementing it. [Plan a milestone](skills/odysseus-plan-milestone/SKILL.md)
- Check a plan for inconsistencies or revise it when decisions or implementation evidence change. [Review a plan](skills/odysseus-review-plan/SKILL.md)

Plans go in `docs/planning/` by default. See what a finished planning pack looks like in the [Draftbook example](examples/draftbook/INDEX.md).

## Install in Codex

Clone the repository and copy the three folders from `skills/` into `~/.agents/skills/`. Keep each folder intact so the skill can find its templates.

In PowerShell:

```powershell
git clone https://github.com/riccorohl/OdysseusLight.git
Set-Location OdysseusLight
$skillDirectory = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skillDirectory | Out-Null
Copy-Item -Path './skills/odysseus-*' -Destination $skillDirectory -Recurse
```

Start a new Codex chat in the project you want to plan.

For another agent, open your project and point it to the relevant `SKILL.md` in the cloned repository. Give the agent access to the whole skill folder so it can read the linked templates.

## Try it

Start from your brief or open an existing project and ask:

> Use odysseus-plan-project to define the product and draft a milestone roadmap. Inspect any existing code and docs first, and ask me about decisions that affect the scope.

When you’re ready to specify the first milestone, ask:

> Use odysseus-plan-milestone to detail M01. Include acceptance examples and an implementation handoff.

To revisit a plan after a decision or an implementation change, ask:

> Use odysseus-review-plan to compare the plan with the latest decisions and implementation evidence. Update the documents that need to change.

## Windows installer and backups

The [bundled PowerShell installer](scripts/manage-installation.ps1) also adds a managed planning block to `~/.codex/AGENTS.md`. It backs up affected files before changing them and removes any of the older skill folders it manages if they are present. Run it from the cloned repository:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/manage-installation.ps1
```

Keep the backup path printed by the installer. To update a script-managed install, pull the latest changes and pass the current backup path. If the update applies changes, save the new backup path it prints.

```powershell
git pull --ff-only
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/manage-installation.ps1 -Action Update -PreviousBackupPath '<current-backup-path>'
```

To undo an install or update, pass the backup path printed by that operation:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/manage-installation.ps1 -Action Restore -BackupPath '<backup-path>'
```

Start a fresh Codex chat after installing, updating, or restoring.

## Development

Run `npm test` on Windows with Node.js 18 or later and Windows PowerShell to validate the documentation and test the installer.
