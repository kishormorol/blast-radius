# blast-radius

An [Agent Skill](https://code.claude.com/docs/en/skills) for the moment before a bulk
write: archiving users, revoking access, deleting rows, mailing a batch.

It exists because a query is a claim about rows, and a bulk operation is a claim about
the world — and those come apart more often than they look like they will.

## Why

Every example in the skill is real. In one afternoon of ordinary admin work on a
research lab's internal platform:

- "Archive everyone with no Discord account" would have archived the **Research
  Director**, a Lead Researcher with four publications, and a physician hired three
  weeks earlier. Discord absence measured *never joined*, not *left*.
- "Revoke the 98 stale permission grants" would have cut off the **service account** and
  the team leads. Only 18 of the 98 were actually stale.
- "These are new candidates" — both were already in the database from five days earlier.
  Creating them again would have duplicated live records.
- One offer letter would have gone to someone who **already had one**, rotating their
  token and killing the accept link sitting in their inbox. Their status still read
  `shortlisted`, because status could not tell you who had been offered.
- "78 of 80 file weekly reports, so they are working" — 3,037 of 3,392 reports were
  auto-created drafts. The signal was noise.

None of these were caught by being careful. They were caught by classifying every row
before touching any of them.

## Install

**Personal** (available in every project):
```bash
git clone https://github.com/kishormorol/blast-radius ~/.claude/skills/blast-radius
```

**Project** (committed, shared with the team):
```bash
mkdir -p .claude/skills && cp -r blast-radius .claude/skills/
```

Then `/blast-radius`, or let the agent invoke it when a request implies a bulk write.
The format is [Agent Skills](https://agentskills.io), so it also works with other agents
that read `SKILL.md`.

## What it is not

Not a linter, not a framework, not code. It is a checklist that runs in the agent's head
at the one moment that matters, and it mostly tells you to **split a count into named
rows** before you trust it.

## License

Apache-2.0.
