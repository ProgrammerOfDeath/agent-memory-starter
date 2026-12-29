# Agent Memory Starter

Keep the current task short and the reasoning behind a decision easy to find. This small Markdown example follows a fictional question about test evidence. The oldest screenshot might be the only one that shows an open bug. Should a cleanup job delete it?

## Try it

1. Choose **Use this template → Create a new repository** on GitHub. Choose private visibility for working notes. Clone your copy, or use **Code → Download ZIP** and unzip it locally.
2. Open [CLAUDE.md](CLAUDE.md) in a text editor. Follow [active work](memory/index.md) to the task and [decisions](decisions/index.md) to the architecture decision record (ADR). All paths are relative to the note containing the link.
3. Optionally start a fresh Claude Code session in the folder and ask:

> Read CLAUDE.md and follow the links. Which check is pending? Why was a fixed age cutoff rejected? Cite the notes you read. Do not edit anything.

Check the answer against the [task](memory/evidence.md) and [ADR 001](decisions/001-evidence.md). An open case could lose its only evidence. The fixture check is still pending. A link alone does not load its target into a model or grant file access.

## Archive a task without losing its rationale

Try this in a disposable copy. Assume the fictional check passed and the case was closed.

- Record the result in the task. Move it from `memory/evidence.md` to `memory/archive/evidence.md` and remove its entry from `memory/index.md`.
- In the moved note, change the decision target to `../../decisions/001-evidence.md`. In ADR 001, change the origin target to `../memory/archive/evidence.md`. Update the task link in this README to `memory/archive/evidence.md` too.
- Keep ADR 001 in the decision index. Start from CLAUDE.md again and follow the decision index to the ADR, then to the archived task and back. The active index can be empty.

For a new task, add one line to the active index. For a new decision, record the context, choice, rejected alternatives and consequences. Add it to the decision index. If it supersedes an older decision, link the records in both directions.

## Keep project data safe

Obsidian is optional. You can open the folder as a vault. Before enabling Obsidian Sync, check the destination vault, who can access it and what will sync. Graph and search filters do not restrict file access. Review repository visibility, staged files and agent permissions separately. Keep credentials, customer data and raw test artifacts out of the notes. Follow the retention requirements that apply to your project.

[MIT License](LICENSE)
