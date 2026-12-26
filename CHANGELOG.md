# Changelog

## Unreleased

Pigment in Codex. Pigment works there now, so the setup helper asks about it in Codex as it does in Claude Code, with the same reasons, and adds it only on a yes. It gives the steps to install it, and the project offers Pigment to teammates in both tools (`.claude/settings.json` and `.agents/plugins/marketplace.json`). It also runs Pigment's team server setup from where that script lives now.

A team can keep Pigment's numbers in a folder it already shares (OneDrive, Google Drive, Dropbox or a network drive), not only in its own cloud. The setup asks which, says what each means, and the person chooses the folder in Pigment. Someone joining is told what they need for the place the team chose.

The setup's own key (`KEY-0`) ends with the setup. Its last pull request closes it, so the commit hook and the ticket-key check accept only real tasks from then on, and the rule file says every change starts with its own task, docs and plans included. Before, `KEY-0` stayed open and became the key for any work without a task. The hook and the check now read the pattern from the last commit and the base branch, so the change that closes it still passes.

Codex installs the setup helper as a plugin, from the ChatGPT desktop app with nothing to type in a terminal (Plugins, Add, Add a marketplace, `Alcagoita/brush-frame`), or with the `codex` command. The same `plugin/` folder and skill serve Claude Code and Codex. Copying the skill by hand still works.

One rule file, for the tool you set up with: `CLAUDE.md` in Claude Code, `AGENTS.md` in Codex, instead of both every time. Both appear only when a project already has the other tool's file, or when someone joins with the other tool, with the rules kept in one place.

One task at a time is no longer a rule for everyone. The setup asks: someone alone chooses one task at a time or several, and a team can let each developer choose, kept in that person's own memory, with the question asked again when someone joins. People new to building start with one at a time and can change it. Each task still has its own branch and pull request.

Pigment in the setup, always asked first: recommended for a team (the sprint by task, who's working now, time against estimates, worked time to Jira), and offered with its reasons to someone alone (it says when a conversation is getting long, so they can carry on fresh with Optimize now). The project's settings offer it to everyone who opens the project, so it installs from the desktop app too.

## 0.4 — 2026-11-22

The setup helper, for people who have never built software, tried by a non-technical person on a real project.

No name yet? The helper offers to find one after hearing the idea, with a quick look at whether it's taken. After the idea, it offers a first-look mockup in the browser, in Brush's calm design unless the person describes their own, and asks whether it's what they had in mind.

The setup helper now asks first whether you've built software before. For a first-timer it speaks in plain words, one question at a time, gives each technical word a plain meaning, runs each command with you, decides the technical choices from what you're building, and tells the practice change as a short story. Jira setup uses Claude's Atlassian connector when it's signed in, with the API token only as a fallback.

Tasks can live anywhere with a workflow: Jira (recommended, where the framework was proven), GitHub, Trello, Linear or another tool, on a board with To do, In development, Testing and Done; where the setup can't build the board, it gives the steps. The rule file now spells out Gitflow step by step (task branches, releases with tags and notes, urgent fixes), so the AI runs it without guidance and the person only says merge or publish. First steps per computer (Mac, Windows, Linux) are written out, and a new script sets your commit name and GitHub's private email and lets Git push with your GitHub login.

## 0.3 — 2026-11-20

A name: **Brush Frame**, a human-led way to build software with AI. Setup in one command (the setup kit, for Claude Code and Codex), with the first idea handed to a brainstorm or a design. Setup now covers tidying an existing rule file, memory rules, skills for what you build, an optional cost view, and joining a project that is already set up.

## 0.2 — 2026-11-19

Pace, roles, secrets and access, defining 1.0, when something breaks, AI sessions, first public release, cost review, hotfix, big technical changes, pitfalls, a worked example and changing this framework. Promise 7 now covers how the product makes money.

## 0.1 — 2026-11-19

First draft. Principles, gates, the decider, when it fits, costs, steps 1 to 8, adoption, glossary and templates.
