---
title: Agent skills
description: Install global skills, understand RTK integration, and explicitly invoke the documentation interview workflow.
---

## Install or refresh

Review `runs/skills/skills`, install Node with `npx` available, and preview the exact target:

```bash
./run --dry '^runs/skills/skills$'
./run '^runs/skills/skills$'
```

The installer uses the skills CLI to install **globally**, for GitHub Copilot and Claude Code.
It accepts installation prompts unattended and stops on command failures.
Rerunning it refreshes the selected skills from their sources.

## Sources

- All available skills from [mattpocock/skills](https://github.com/mattpocock/skills).
- ASD-STE100 for controlled-language writing.
- Five Caveman skills for terse output and related workflows.
- Cloudflare's security-audit skill.
- [`stack-diagram`](https://github.com/caru-ini/stack-diagram) for technology-stack and system-architecture diagrams.
- Six [official Obsidian skills](https://github.com/obsidianmd/obsidian-skills): `obsidian-markdown`, `obsidian-bases`, `json-canvas`, `obsidian-headless`, `defuddle`, and `knap`.
  The installer excludes `obsidian-cli`.
- [`socratic-tutor`](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) for Socratic tutoring.
  The vendored copy is from [revision `7c6715c`](https://github.com/janestreet/agent_skills/tree/7c6715c29548a3b39d4a9545c698ee4fd17a7213/socratic-tutor).
  Update the local copy and its MIT license to refresh it.
- Personal skills in this repository: `pr-review`, `show-me`, `meeting-to-jira`, `route-planner`, `hpbw-adr`, `mountain-trainning`, `zepp`, and `strava`.

The `mountain-trainning` skill summarizes four training books, a climbing course, and a trail-running case study. It also supports concise plan creation and athlete-approved revisions.
The repository contains neither the books nor the course files. Its `.gitignore` excludes local Markdown conversions of the books, the unpacked course folder `sources/`, and zip files.
If you keep those files in the skill folder, installation can copy them into global skill directories.
Check your rights to the files before you share an installed copy.
The skill works without them. Its references are summaries.

Upstream names and availability can change because the installer selects all Matt Pocock skills.
Inspect installation output rather than assuming a skill is already available in the active agent session.
Use the host agent's skill discovery or reload mechanism after installing.

## Interview with design documentation

The upstream workflow is named **`grill-with-docs`**.
Invoke it explicitly in an agent that supports the installed skill, for example:

```text
/grill-with-docs Design a safer installation workflow for this repository.
```

It combines `grilling` and `domain-modeling`.
The interview settles dependent design questions, sharpens project terms,
and records meaningful decisions when an ADR is justified.
It is not automatically required for routine fixes.

Repository-specific agent and maintainer guidance lives in the
[internal documentation](https://github.com/carseven/.dotfiles/tree/main/docs),
outside this public site.

## Global RTK changes

:::caution[Installation can change agent settings]
This installer does more than copy skills when `rtk` is available.
Review and back up existing global agent settings and hooks first.
:::

With RTK available, the script runs `rtk init --global --auto-patch`,
which updates Claude integration and writes RTK instructions.
It also overwrites `~/.copilot/hooks/rtk-rewrite.json` with a `PreToolUse` hook
that calls `rtk hook copilot`, uses `.` as its working directory, and has a five-second timeout.

Without RTK, the script reports that RTK integration was skipped and exits successfully.
That is not a failure of the preceding skill installation.
The script does not install RTK itself.

## Obsidian skills

The Markdown, Bases, and JSON Canvas skills guide agents working with Obsidian file formats.
The installer does not install or configure Obsidian.

The `obsidian-headless` skill covers syncing and publishing without the desktop app.
It requires Node.js 22 or newer, the `ob` command, and an Obsidian Sync or Publish subscription.
`defuddle` requires its CLI; `knap` requires Node.js 20 or newer and either its CLI or `npx knap`.
The installer does not install these tools, configure synchronization, or publish a vault.

Agents can read or change vault files when given access.
Headless workflows can also sync or publish notes.
Review tool permissions and back up the vault before synchronization or bulk changes.

## HPBW architecture decision records

`/hpbw-adr` drafts an ADR and implementation plan for the HP Build Workspace platform.
It reads Jira, Confluence, and Figma through the user's logged-in browser, finds facts in the repositories at `origin`,
and runs a `grilling` interview before it writes the ADR in `aec_documentation`.
It needs the `grilling` skill, `gh`, and the Chrome DevTools MCP server.

AWS access is read-only by design.
The skill asks before it reads AWS, and sends every call through `runs/skills/personal/hpbw-adr/scripts/aws_ro.py`.
The guard runs only `describe-*`, `list-*`, and `get-*` operations that do not return secrets or stored data, plus `s3 ls`, and refuses everything else.
It protects against mistakes and does not replace a read-only AWS role.
Database access stays with the user: the skill asks for `SHOW`, `DESCRIBE`, or `SELECT` results and never asks for credentials.

Run its guard tests with `python3 -m unittest discover -s runs/skills/personal/hpbw-adr/scripts/tests`.

## Personal-skill dependencies

Personal skills can contain Python helpers or require external services.
The `zepp` skill syncs a local cache with a CLI that needs `uv` and a Zepp session token stored in the system keychain.
The `strava` skill reads the athlete's logged-in browser through chrome-devtools and needs no credentials.
Follow the selected skill's own instructions for those dependencies.
Their [source instructions](https://github.com/carseven/.dotfiles/tree/main/runs/skills/personal)
are authoritative for skill-specific workflows.
Root `./test` does not discover their implementation tests.
Do not publish service credentials or personal activity data in documentation.
