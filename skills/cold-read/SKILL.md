---
name: cold-read
description: Check whether a document or doc set accurately communicates to someone with no prior context. Dispatches a fresh-context cold-reader subagent to read the named files and explain/apply them back, then you grade its answers to locate exactly where the doc fails. Use before anyone relies on a standalone doc — spec, runbook, onboarding guide, README, dispatch template — after a rewrite or terminology change, or whenever you suspect a doc only "reads fine" to its author.
---

# Cold-read a document

You are the **validator** — the oracle who knows what the document is *meant*
to say. You dispatch a **cold reader**: a fresh-context, read-only subagent
whose entire knowledge of the subject is the files you name. Then you grade
what comes back. An author rereading their own doc cannot test it — their
context silently fills the gaps in the text, so it always reads fine to the one person
least able to judge. The cold reader has no such context, so wherever it
stumbles or confidently misreads, the doc has a defect, located precisely.

## Procedure

1. **Enumerate the inputs.** Pick the exact files and a reading order. The
   reader gets these paths and *nothing else* — in particular, **no summary of
   what the docs are for**. A summary leaks your interpretation and invalidates
   the test. (A bare topic label — what *kind* of document it is — is fine, and
   goes in the dispatch's `{subject}`; a summary of what it *says* is not.)

2. **Dispatch the cold reader.** Use the `cold-reader` agent type if it exists
   (it bakes in the discipline); otherwise any read-only subagent told to use
   only the named files and no prior knowledge. Ask for three sections:

   - **Recite** — explain the system in its own words, *no quoting* (quoting
     hides non-comprehension; paraphrase exposes it). Have the reader identify
     and explain what *it* takes to be the load-bearing concepts. 
     Hold your own list of what they should be: a concept the reader omits is 
     itself a finding, meaning that the document is under-signaling what matters.
   - **Apply** — walk a small concrete hypothetical *you invented* (never one
     of the doc's own examples — a reused example invites pattern-matching, not
     comprehension); keep it small but make it exercise the load-bearing
     mechanics. Step by step, citing the section that governs each step, and
     flagging unsureness inline at the point it occurs.
   - **Confusion report** — every ambiguity, undefined term, dangling
     reference, contradiction, or instruction that can't be followed
     mechanically; each citing file + section, what was understood vs. what was
     unclear, rated MAJOR (would cause wrong behavior) or MINOR (friction only).
     Tell it not to flatter the doc.

3. **Grade the answers.** Compare the recitation and application against what
   you meant. **An unflagged error in the recitation or application outranks
   everything in the confusion report** — it is a silent misreading the reader
   *believed*, which is exactly what will happen to the real audience. The
   confusion report is where it knew it was lost; the application is where it
   didn't.

4. **Triage the confusion report** into three bins:

   - **Defect** — the doc is wrong, ambiguous, or missing something the
     audience genuinely needs. Fix it.
   - **Judgment space** — deliberately unspecified; the reader wanted certainty
     where flexibility is intended. Leave it, or add one line marking the
     flexibility as deliberate so the next editor doesn't "fix" it.
   - **Over-specification** — asks for formats, SOPs, or worked examples for
     things that are inherently per-case or obvious in practice. Decline.
     Fixing everything a cold reader asks for bloats the doc, and bloat is its
     own comprehension failure.

5. **Fix CAREFULLY — modify only enough that the proper context is communicated, and
   no more — then re-run only if the fixes were structural or more than a sentence or two, 
   with a new cold reader.** The first reader is contaminated by its own reading and can never
   be cold again. Skip the re-run for one-line clarifications.

## Dispatch prompt

> You have been handed a documentation set as your ONLY introduction to
> {subject}. Read exactly these files, in this order, and nothing else — no
> other file, no directory listing, no prior knowledge about the projects that
> host them:
>
> {numbered absolute paths}
>
> Then produce three sections:
>
> **1. Explain it** (in your own words, not quotes). Identify what *you* take to
> be the load-bearing concepts and core ideas of this document — the ideas the rest depends on,
> the ones that make you act wrongly if you get them wrong — and explain each one.
>
> **2. Apply it.** {a small concrete hypothetical you invented.} Walk through
> what you would actually do, step by step, citing the sections you follow.
> Where the docs leave you unsure, SAY SO inline at that step, then proceed with
> a labeled guess.
>
> **3. Confusion report (the most important section — be harsh).** Every point
> that was ambiguous, undefined, contradictory, circular, or that you had to
> guess: terms used before definition or never defined, references that don't
> resolve, instructions you can't follow mechanically, places two docs disagree.
> For each: cite file + section, say what you understood vs. what was unclear,
> rate MAJOR or MINOR. Do not flatter the documents — the authors want
> comprehension failures surfaced.

## Grading notes

- If confusion items cluster on vocabulary, the terms are wrong; if none is
  about vocabulary, the terminology passed — regardless of other ratings.
- Correct recitation + wrong application = a procedural gap: the doc explains
  *what* but not *when / who / in what order*. Fix the procedure, not the
  concepts.
- Severity is your call. Cold readers systematically over-rate missing
  specificity and under-rate their own silent misreadings.
