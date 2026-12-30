# AGENTS.md

Rules for any coding agent working in this repository. This file is the only
place they are written; tool-specific files such as `CLAUDE.md` just import it.

The repository holds hands-on guides for building a VM on NixOS. The owner
follows them by typing the commands, and the guides improve through
conversation about what happened.

## Workflow: issue first, then files

Questions and troubleshooting need no issue. As soon as the conversation leads
to a change in a file, and **before writing it**:

1. **Find or file an issue.** Look for an open one with `gh issue list`. If none
   fits, file one with `gh issue create`, without asking first. Use one issue
   per topic, and say:
   - **Why:** what the owner saw or asked, with the command and its output if
     there is one;
   - **What should change:** which guide, and how;
   - **Done when:** how to tell that it is finished.

   Give it exactly one label, as defined in [Issue labels](#issue-labels).
2. **Make the change**, and only what the issue covers. If something else turns
   up, file another issue for it. If the plan changes, comment on the issue.
3. **Test the commands you write**, as described below.
4. **Commit on `main`**, without asking. Every commit message refers to its
   issue on a line of its own: `Refs #N`, or `Closes #N` in the commit that
   finishes it.
5. **Report** the issue number, the commit hash and what was tested. **Never
   push**: the owner does, and that is when `Closes #N` closes the issue.

If an issue cannot be filed, for example because `gh` is not logged in, stop
and tell the owner instead of writing files without one.

### Issue labels

The label says what kind of work the issue is. Take the first one that fits:

| Label | The issue is about |
|---|---|
| `question` | something the owner must decide before work can start |
| `workflow` | how the repository is run: `AGENTS.md`, hooks, labels |
| `bug` | a guide that is wrong: a step fails, or its result differs from the text |
| `enhancement` | something the guides do not cover yet: a new guide, section or environment |
| `documentation` | a guide that is correct but unclear, incomplete or badly ordered |

When a `question` is decided, replace its label with the one for the work that
follows, or close the issue if there is none. Name the guide in the title, such
as "Guide 3: …", when the issue is about one. Do not create a new label without
the owner's agreement.

### The commit hook

`.githooks/commit-msg` refuses a commit without a `Refs #N` or `Closes #N` line.
Git does not turn it on by itself, so run this once in each clone, and check it
before the first commit of a session:

```sh
git config core.hooksPath .githooks
```

Do not get past a refusal with `--no-verify`. Fix the message instead.

## Writing the guides

- Write in plain English: files, issues and commit messages.
- Explain how and why, not only what to type. For the owner, understanding is as
  important as reaching the goal. Say how a new tool or setting works, why it was
  chosen, and what the alternatives were. Keep it short, and keep the steps
  themselves quick to follow.
- Run commands before documenting them, in a scratch copy outside `vm/`. State
  in the report, and in the issue, anything that was not run.
- Follow the prompts defined in `README.md`: `host$`, `root@vm#`, `dev@vm$`.
- Nix only provides QEMU on the host. Inside the VM, use `apt` and plain config
  files.
- When adding, renaming or removing a guide, update the table in `README.md` and
  the `Next:` links.

## Safety

- `vm/` holds the owner's VM, disks and keys. Do not change or delete anything
  in it, and do not start or stop that VM, unless the owner asks.
- Do not change the host outside this repository. Propose it to the owner.
- This repository and its issues are public. Leave out passwords, keys, tokens,
  host names, addresses and personal paths, including in pasted output.
