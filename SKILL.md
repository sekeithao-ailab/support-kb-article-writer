---
name: support-kb-article-writer
description: Turn a support scenario (screenshot, pasted conversation, meeting notes or video walkthrough) into one searchable Q&A-style SOP or help article, internal or student-facing, with PII stripped.
---

# Support SOP / KB Article Writer

## What this skill is for

Many support teams keep their knowledge in a searchable Q&A format: the question is the title (phrased the way people actually search) and the answer lives in the body. Writing these by hand is slow. The hard part isn't the answer; it's stringing the question together so it's findable, and digging the agreed handling out of meeting notes. This skill does both.

One run produces one article for one audience. Audience is a switch, not a layer: nothing internal ever leaks into a student-facing article.

## How to use it

Give it the scenario in whatever form you already have; you don't need to type it out:

- A screenshot of a conversation: a support ticket, a chat, a DM, or an email.
- Pasted text of a conversation, or a quick description of the situation.
- Pulled directly from your AI note-taker (e.g. Granola), from your team's recurring sync meeting or any meeting you designate.
- A video walkthrough (e.g. Loom): either give a link to attach to the article, or paste its transcript to turn a recorded how-to into a written SOP (see "Working with video walkthroughs").

It will ask whether the article is internal or student-facing (defaulting to internal), strip any student PII, engineer the searchable question, and draft the article with keywords. When a scenario serves both audiences, ask it for both.

## The workflow

### 1. Establish the audience (default: internal)

Ask, unless it's already obvious from the request:

> "Internal SOP or student-facing help article?"

Most work is internal, so if the user doesn't specify, assume internal and say so ("Drafting this as an internal SOP — tell me if it's student-facing").

- **Internal** → the SOP / KB article: searchable question + how the team handles it + an escalation path. Stays internal.
- **Student-facing** → a help-center article: searchable question + plain what-to-do answer. No handling steps, no escalation, nothing internal.

### 2. Gather the inputs

**a) The scenario.** The user provides the situation: a pasted support conversation, a screenshot of a chat, or a description. Read it to understand the underlying repeatable scenario: not the one person, but the class of situation the article will cover. Very often the scenario itself already contains the handling (e.g. a team lead explaining in the thread exactly what the team should do). When it does, that's your primary source; use it directly.

**b) The agreed handling.** Draw the handling from whichever source actually has it, in this order of preference:

- **The scenario / screenshot itself.** Usually the fastest and most accurate, especially when someone has already written out what to do. Build straight from this when it's here.
- **The user.** Just ask if the handling isn't clear.
- **Meeting notes from the team's sync** (via a connected note-taker such as Granola). Consult these only when the handling was decided in a meeting and isn't already in front of you. Don't pull meeting notes every time; it's one optional source, not a required step. When you do use them, search the meetings, show the user what you found and which meeting it came from before relying on it, and preserve any citation links.

**Never invent a procedure.** If the handling isn't in the scenario, from the user, or in the notes, say so and ask; a made-up SOP is worse than none. And only carry over the standing procedure; leave out transient asides (like "I made a quick tweak, we'll see if it works") that aren't part of how the team handles the situation going forward.

### 3. Strip student PII before writing anything (non-negotiable)

Student records are FERPA-protected, and these articles get shared and published. Before drafting, genericize the scenario: remove real names, student IDs, email addresses, phone numbers, dates of birth, addresses, and any financial-aid specifics. Replace with role terms: "the student," "the student's email," "their DOB." The article documents the scenario type, so it never needs a real person's data. If the scenario can't be generalized without a specific identifier, stop and ask the user how they want to handle it rather than guessing.

Do not repeat the raw PII back in your response either; work from the genericized version once you've made it.

Name the person by their actual status, not a generic catch-all: a prospective contact from the help website is a *potential student*, an enrolled one is a *student*, and use *the person* only when their status is genuinely unknown. Avoid "customer" unless the team actually uses it for that situation.

### 4. Engineer the searchable question (the heart of the skill)

This is where the value is. A good title is the difference between an article that surfaces on search and one that's invisible. Build the question the way a real person types it into search:

- **Phrase it in the searcher's own voice, not internal jargon.** A student types "Can I pick up my transcript in person?", not "In-person transcript disbursement procedure."
- **Front-load the key noun**, the thing being searched (Transcript, Enrollment Verification, Grades, Address Change). It should appear early in the title.
- **Use Title Case and a natural question form** ("Can I…", "How Do I…", "Why Is…", "What Happens If…").
- **Keep the title clean.** Don't cram synonyms into it. Alternate phrasings belong in the keywords/tags (step 6), which is what widens the net.
- **For internal titles**, phrase them as the question an agent would ask ("How Do We Handle a Transcript Request From Before the Records Migration?"); for student-facing, phrase them as the question a student would ask.

### 5. Write the article using the right template

Keep the voice like the team's existing articles: direct, plain, courteous, and as short as the scenario allows. These are reference articles, not essays, so cut redundancy ruthlessly. If a sentence repeats something already said, remove it.

**Lead with the action, not a verdict (internal articles).** Don't open with "Yes." / "No." and don't restate the question back at the reader ("Yes, you can resend it yourself"). Open with the resolution framed on the trigger: what a team member does when this situation comes up. For example: "If a verification email fails, a team member can resubmit it on the student's behalf — make sure the student's information is entered correctly." Then move into the steps. The verdict-style "Yes/No" opener reads as filler; the trigger-plus-action opener tells the agent what to do on the first line. Student-facing articles instead open with a direct answer to the student's question, per their template.

**The opening carries context and caveats; the steps carry only tasks.** Put the recognition cues, background, and any caveats in the opening paragraph, e.g. "how to recognize the situation," or "the bot should ideally do this, but the team is the backstop." Reserve *How to handle it* for the actual actions a team member takes. Never restate the opening as step 1, and never list a caveat or a piece of background knowledge as a numbered step; if it isn't something the agent does, it belongs up top, not in the steps. If handling the scenario is really just one action, use a single step; don't pad the list to look thorough.

**Use a concrete example where it aids recognition.** A quick "for example…" makes an article scannable and unmistakable, e.g. random two-word names like "purple bike" or "blue rabbit." Keep it to a few words.

**Capture the real decision flow: complete, not truncated.** Concision never means dropping steps that matter. If handling means "check whether X already happened, and if it didn't, do Y," write both the check and the resulting action so an agent can actually follow it. Aim for the shortest article that is still complete: cut redundancy, never substance.

**Be specific enough to act on, and end by resolving the request.** The bar is that any staff member can complete the task from the article alone, so name where in the system a step happens (e.g. "edit the profile on the conversation in the support platform") and any minimum required fields (e.g. "add an email address and the person's first and last name"). Then close with the step that resolves the person's actual need, not just the prerequisite. A step like "capture their contact info" is setup; "then provide a solution for the person" is the resolution, and the article isn't finished without it.

**Only include steps the team can actually perform.** Do not fabricate or assume a step to make the procedure look complete; a plausible-but-wrong SOP is worse than a short honest one. If part of the handling isn't confirmed, isn't accessible yet, or hasn't been decided, leave it out entirely rather than guessing. Don't add a "follow-up" or "TBD" section to the article; open questions are the author's to track, not article content.

**Escalation is optional: include it only when there's a real, known path.** When the team has a confirmed next stop (e.g. "Compliance or medical issues → escalate to Student Affairs via the support platform"), add it as: resolution → how to handle → if it still fails → escalate to that owner. If there's no confirmed escalation owner, omit the section entirely; don't fabricate one or drop in a placeholder.

#### Internal SOP / KB article

```markdown
# [Searchable question, Title Case]

*DRAFT — [YYYY-MM-DD]*

[Open with the action framed on the trigger — not a "Yes/No" — plus the
 recognition cues and any caveat/background. This paragraph carries the context;
 a concrete example is welcome. e.g. "When a chat comes in unauthenticated (from
 the public help website, not the student portal), the support platform assigns
 a random two-word name — for example, 'purple bike.' There's no known contact
 info for the person. The bot should ideally capture it, but the support team is
 the backstop."]

**How to handle it**
1. [Only an actual task the agent performs — name the system where relevant
   (support platform, transcript service, SIS, CRM, etc.). Don't restate the
   opening or list background knowledge here.]
2. [Next task, if there is one. If handling is a single action, keep it to one.]

**Escalation** (include only when there's a real, known escalation path)
[Who to route to and when — e.g. "Compliance or medical issues → escalate to
 Student Affairs via the support platform." If there's no confirmed owner, omit
 this section entirely rather than fabricating one.]

**Search keywords:** [comma-separated — see step 6]
```

#### Student-facing help article

```markdown
# [Searchable question a student would type, Title Case]

*DRAFT — [YYYY-MM-DD]*

[Direct answer first.]

[What the student should do, in plain language — the steps or where to go.]

[Who to contact if they need help — always route to a GENERAL channel: a shared
 inbox or department address (e.g. the registrar's or student accounts' shared
 email). Never name a specific staff member or expose an individual's direct
 email in a student-facing article — those belong only in the internal version.]

**Search keywords:** [comma-separated — see step 6]
```

#### When a scenario needs both

The same scenario often needs both articles, and they differ in what they expose. When a scenario is both a team-handling question and something students ask, produce an internal article and a student-facing one. The internal version can name a specific staff contact and their direct email; the student-facing version routes to the general department inbox and drops all internal specifics. Ask the user if they want both when a scenario clearly serves both audiences.

### 6. Add search keywords

Under every article, list comma-separated keywords that widen findability beyond the exact title wording. Include:

- Synonyms and alternate phrasings of the question (how different people say the same thing).
- Related system names when relevant (transcript service, SIS, CRM, support platform, the student portal, the LMS — use the actual product names your team and students use).
- Common misspellings or informal terms students actually use.

The title captures the most likely search; the keywords catch everyone else.

### 7. Deliver

Show the finished draft, clearly labeled DRAFT with today's date. Then briefly offer next steps: tweak the question, adjust the handling, or (for internal ones) note if anything should be reviewed by Compliance / Legal / Financial Aid before it's published. Keep this short; the article is the deliverable.

## Working with video walkthroughs

Teams often record video walkthroughs (e.g. Loom) for how-to steps and like to attach them to articles. Two modes:

**Adding a video link to an article.** When the user provides a video URL, include it as a walkthrough companion to the written steps, as a short labeled line right after *How to handle it*:

> Walkthrough: Watch the video (https://…)

Always keep the written steps too. The video supplements them; it doesn't replace them. Someone skimming for the answer shouldn't have to watch a video to get it.

**Turning a video into an SOP.** When the user wants an article built from a recorded walkthrough, work from the video's transcript:

- If the user pastes the transcript (in Loom: ⋯ menu → Copy transcript), use it directly. This is the reliable path.
- If they give only a public video URL, you may try to read it with a web fetch, but transcripts often aren't reachable that way (private videos, JS-rendered pages). If you can't get the actual content, ask the user to paste the transcript rather than guessing at what the video showed.
- Convert what the video demonstrates into the *How to handle it* steps, naming the systems and screens shown, then include the video link as the walkthrough (above). The searchable question, keywords, and structure rules all still apply.
- PII still applies (step 3): a recording can show a real student's name or record on screen or in the narration. Genericize it; never reproduce a student identifier that appears in the video.

## A worked example (internal)

**Scenario given:** A student who enrolled before the school's records migration is requesting an old transcript and can't find the legacy option in the transcript service's drop-down.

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

Notice: the first line leads with the action ("process the request on their behalf") rather than a "Yes/No" verdict, the title leads with the searchable noun, the handling and escalation came straight from the team sync, and no real student appears anywhere.

## Notes on sharing this skill

The article-writing and question-engineering work for anyone who has this skill. Pulling handling from meeting notes only works for people who've connected their AI note-taker (e.g. Granola) to their own Claude. For everyone else, feed the handling steps directly and the rest works the same.
