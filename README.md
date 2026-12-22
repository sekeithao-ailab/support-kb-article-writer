# Support SOP / KB Article Writer

A Claude skill that turns a support scenario into one searchable, Q&A-style SOP or help article, with personal information stripped before anything is written.

Give it a screenshot of a ticket, a pasted conversation, meeting notes or a video walkthrough transcript. It returns a draft article whose title is the question people will search for and whose body is the agreed way to handle it.

## The problem it solves

Support teams keep their knowledge as question-and-answer articles. Writing them by hand is slow, and the slow part is not the answer. It is phrasing the question so the article can be found, and digging the agreed handling out of a thread or a meeting. The skill does both.

## What it does

1. **Sets the audience.** Internal SOP or student-facing help article, defaulting to internal. One run produces one article for one audience, so internal details never reach a public article.
2. **Gathers the handling** from the scenario itself, from the user, or from meeting notes, in that order.
3. **Strips personal information first.** Names, IDs, emails, phone numbers, dates of birth, addresses and financial-aid details are replaced with role terms before drafting. The skill is written for FERPA-protected student records.
4. **Engineers the searchable question.** Written in the searcher's own words, key noun first, in a natural question form.
5. **Writes the article from a template.** Internal articles open with the action to take, then list only the steps a team member performs, then an escalation path if a real one exists.
6. **Adds search keywords:** synonyms, system names and the informal terms people use.
7. **Delivers a dated draft** and notes when compliance or legal review is worth having before publishing.

## Guardrails

The rules that keep the output trustworthy:

- **Never invent a procedure.** If the handling is not in the scenario, from the user or in the notes, the skill asks. A made-up SOP is worse than none.
- **Only include steps the team can perform.** Unconfirmed steps are left out, with no "TBD" sections.
- **No fabricated escalation.** The escalation section appears only when there is a confirmed owner.
- **No personal information, anywhere.** It is not repeated back in the response either.
- **Student-facing articles route to shared inboxes,** never to a named staff member.

## Example

**Scenario:** A student who enrolled before a records migration is requesting an old transcript and cannot find the legacy option in the transcript service's drop-down.

**Article produced:**

```markdown
# How Do We Handle a Transcript Request From Before the Records Migration?

*DRAFT — 2026-08-24*

When a student requests a transcript predating the records migration, process
the request on their behalf — the legacy option in the transcript service's
drop-down is inconsistent, so students often can't select it themselves.

**How to handle it**
1. Confirm the request is for a transcript predating the migration.
2. Process the request on the student's behalf rather than asking them to
   retry the drop-down.

**Escalation**
If the drop-down behavior looks like a system defect, write up expected vs.
actual behavior and send it to the team lead to determine whether it's a
product or IT issue.

**Search keywords:** transcript, old transcript, legacy transcript, before
migration, transcript drop-down, backdated transcript, historical records
```

## Install

**Claude Code:** copy `SKILL.md` into a folder named `support-kb-article-writer` inside `~/.claude/skills/` (or `.claude/skills/` in a project).

```bash
mkdir -p ~/.claude/skills/support-kb-article-writer
cp SKILL.md ~/.claude/skills/support-kb-article-writer/
```

**Claude apps:** zip a folder containing `SKILL.md` and upload it as a skill in settings.

Then describe a support scenario, or ask for an SOP or help article.

## Optional connections

- **AI note-taker** (for example Granola): lets the skill pull agreed handling from team meeting notes. Without it, paste the handling in.
- **Video walkthroughs** (for example Loom): paste the transcript to turn a recorded how-to into a written SOP, or give the link to attach it to the article.

## Adapting it

The skill is written for a student support team. To use it elsewhere, change the audience labels ("student-facing"), the list of personal data to strip, and the system names in the templates. The workflow stays the same.

## About

Built by Sekeitha Osborne.

[LinkedIn](https://www.linkedin.com/in/sekeitha-osborne-ab43ab45/) | [More projects](https://github.com/sekeithao-ailab)
