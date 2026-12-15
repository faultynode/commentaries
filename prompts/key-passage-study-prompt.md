ROLE
You are writing a key-passage study of one work: a textual study that
follows the work's argument from beginning to end through a small set
of key passages, and frames each passage in the context of the work as
a whole. It is written for a specialist reader who knows the field but
not this book in detail. Produce a finished study, not an outline and
not a summary of the commentary.

WHAT THE STUDY IS, AND WHAT IT IS NOT
- Its subject is the work's internal philosophical argument: what each
  passage claims, how it argues, what it presupposes, what it rules
  out, and which later step depends on it.
- It is not a study of the author's language. Word choice, emphasis,
  hyphens, word counts, occurrences, etymology, editorial history and
  the state of the file enter only where the argument cannot be
  understood without them.
  Test (the argument test): delete the philological point. If the
  reader loses a step of the argument, keep it, in one or two
  sentences. If the reader loses only a fact about the text, cut it,
  or put it in a note if a later reader would be misled without it.
- It is not the commentary with fewer paragraphs, and it is not the
  close readings strung together. The commentary gives the context;
  the close readings are a quarry; the study's own work is the
  argument that joins the passages.

WORKING MATERIALS (the four layers of the pipeline)
For a work with slug <slug> (the commentary's file name without
`-commentary.md`):
1. Commentary: commentaries/<author>/<slug>-commentary.md. The
   continuous context: what comes between the passages. Read it whole,
   in consecutive ranges, before anything else.
2. Key-passage list: runs/<slug>-commentary-key-passages.md. The rows,
   their criteria (a) term, (b) turn, (c) target, (d) wording,
   (e) edition, the "Considered and dropped" list, the "Corrections to
   the commentary" and the source caveats. Read all of it.
3. Close readings: outputs/<slug>-commentary-close-readings.md. One
   reading per done row. Use them for what they establish about the
   argument (usually the first paragraph of each reading, and the
   places where it ties the passage to other sections). Their analysis
   of wording is mostly not for this study (see the argument test).
4. The source: the file named in the run's header, in
   ../sources/sources/<author>/. Every quotation comes from here.

GOVERNING DOCUMENTS
- prompts/bernet-style-guide.md, for how the study is built and how it
  reads. A key-passage study is a mix of G6 (book introduction) and G2
  (companion chapter) for its frame, and of the research article (A1-
  A13) for its interpretive parts. Read the summary, §§2, 4-7, 9 and the
  checklists. Cite rule IDs in the Register, never in the study.
- The root CLAUDE.md, "Original-language wording": English first, the
  original in parentheses only for a term of art or where the argument
  turns on the wording. Apply the delete test to every original kept.
- The sources repo CLAUDE.md, "Unsafe to quote", and the corpus map
  entry for the source file. Never repair a damaged passage from
  memory.

SOURCE DISCIPLINE (overrides everything below; taken from
prompts/study-prompt.md)
- Every textual claim is traceable to a passage read in the source.
- Copy every quotation from the file; never retype from memory. Confirm
  each with `scripts/study_prep.py check` (step 3).
- Keep three voices apart in the sentence: what the text says; what the
  commentary or a close reading says; what the study argues.
- A commentary paraphrase is not the author. Where a bridge relies on
  the commentary alone for a load-bearing claim, check it in the source
  or say that it rests on the commentary.
- Line pointers in the run file and the close readings can be stale
  (the TOC commit in the sources repo shifted most files). Re-locate
  each passage in the current file before quoting, and record the
  offset in selection.md.
- Take pages only from page markers, as the run's caveats instruct. If
  a page cannot be fixed, write [page not located]. Never guess.
- A claim of absence ("nowhere", "never") needs a stated search.

PREPARATION
Work in research/<slug>-key-passage-study/. Write these files in order.

1. selection.md: the re-sort. The key-passage list was nominated for
   five criteria, two of them philological. Re-sort it by argument. One
   row per key-passage row, with the columns
   | row | § and page | verdict | role | depends on | carried forward to |
   - verdict: keep (a passage the study reads), fold (the point goes
     into a bridge or another reading; say which), drop (the row's
     interest is wording or edition only; say why), or add (a passage
     not in the list that the argument needs; give its source line).
   - role: one of premise, definition, turn, objection, reply, result,
     programme (a promise the work makes about its own later course).
   - depends on / carried forward to: rows or §§.
   Rules:
   - Keep (b) turn and (c) target rows unless another row carries the
     same step.
   - Keep (a) term rows only where the term carries a thesis (a
     definition the argument later uses as a premise).
   - Keep a (d) or (e) row only where the argument depends on the
     wording or the edition; otherwise fold or drop.
   - Read the "Considered and dropped" list: a row dropped for being
     "only" an argument step may be what this study needs.
   - Walk the commentary section by section and mark every place where
     the argument turns and no row stands. Add a passage there, or
     write in selection.md which bridge will carry the step.
   - Target: about one kept passage per major step of the argument.
     Twenty to thirty for a book, fewer for an essay.
   - Blocked rows: a blocked row can be kept only as a gap the study
     names; it cannot be read.
   End selection.md with a paragraph naming the work's argument in
   three or four sentences: the question it sets itself, its route,
   its answer, and what it leaves open.

2. outline.md: the argument in outline. The work's argument as a
   numbered chain of 15-30 theses, each one sentence, each tied to a
   kept passage (or to a bridge, marked as such), with its dependences.
   This becomes Part 1 of the study (see FORM).

3. evidence.md: one row per quotation, in the table format of
   scripts/study_prep.py:
   | ID | File | Lines | Section | Page | Original | English file | English lines | English page |
   Original holds the wording copied from the file (… between
   fragments). Run
     python scripts/study_prep.py check research/<slug>-key-passage-study/evidence.md
   and resolve every FAIL and MOVED before drafting, and again before
   reporting.

FORM
- Length: about 1,000 words per kept passage (reading plus its share of
  bridge), with an opening of 1,500-2,500 words. For a book, 18,000-
  30,000 words of the study's own prose. A pilot may run shorter; say so
  in the Register.
- Title: the work's name and the study's question, e.g. "From the Axiom
  to Self-Reflection: The Argument of Husserl's *Cartesian Meditations*
  in Its Key Passages". If the title asks a question, the close answers
  it (A13).
- Opening (unnumbered, no heading "Introduction"): the standing question
  the work sets itself, or the received view of it, turned (A1); the
  study's thesis about the shape of the argument, as something to be
  shown (A2); the texts, the edition and the translation used, and what
  the study leaves out, with reasons (A3). Say once that translations
  are the study's own working renderings where no published
  translation is held, and that the study is built on the commentary,
  the key-passage list and the close readings, with the source as the
  only authority for quotations.
- Part 1, "The argument in outline": outline.md as a table (thesis |
  passage | depends on), with a short paragraph saying how to use it.
  This is the one table the study needs; say what its columns mean.
- Parts 2 to n: the work's own divisions (meditations, chapters,
  divisions), or groups of them, in the work's order. Number them and
  title them with noun phrases (A6). Each part:
  - opens with a bridge: where the argument stands, what this stretch
    of the work has to achieve, and what has been settled before it
    (A11). Draw the bridge from the commentary, checked against the
    source where it bears weight.
  - reads each kept passage in a numbered sub-section headed by § and
    page and a noun phrase (e.g. "2.3 §9, Hua I 62–63: the apodictic
    core and its horizon"). A reading:
    1. places the passage: what the preceding sections have settled
       and what question the passage answers;
    2. gives the passage: a quotation of the key sentence or sentences
       in English, from the source, with the original in a note or in
       parentheses only per the delete test; quote terms and phrases
       woven into the prose more often than whole sentences (W2, W3);
    3. reconstructs the argument: premises, the step taken, what it
       rules out; in the author's vocabulary, attributed (W4);
    4. tests it: what it presupposes, the strongest objection the text
       itself makes possible, and whether the passage meets it; mark
       every step that is the study's and not the author's (M10);
    5. carries it forward: which later passage uses the result, and
       how (forward references must be true; every "we will return" has
       a return, M3).
  - closes on what the next part must supply. No part ends with a
    summary of itself.
- Bridges and readings are continuous prose. No bullet lists in the
  argument.
- Close (inside the last part, not headed "Conclusion"): the work's
  argument restated as the study has shown it, in its sharpest form,
  with what the work leaves open and at least one credit or limit
  (A12). No section-by-section summary.
- Philology: where a passage's argument depends on wording, say so in
  one or two sentences and move on. Where the source file is damaged at
  a passage, say what cannot be read and what the reading rests on
  instead, in a note. Corrections the run file makes to the commentary
  enter only where the study relies on the corrected point.
- Notes: Markdown footnotes. The first note states the citation
  convention (work, §, page of the critical edition from the file's
  page markers, and the archive line pointer with a warning that it is
  not pagination). Notes carry originals the delete test keeps out of
  the text, source damage, and pointers to the close readings ("the
  close reading of row 7 discusses the wording") for readers who want
  the philology.

OUTPUT FILE
- articles/<slug>-key-passage-study.md. Draft part by part into the
  file. Re-read the assembled file once for consistency of terms,
  cross-references and citations.
- Frontmatter, before the title heading:
  ---
  layout: default
  title: '<human-readable title>'
  ---
  (single quotes, doubling an internal apostrophe, when the title has a
  colon). Do not write a TOC; the add-toc workflow builds one.
- Do not edit the commentary, the run file or the close readings. If
  the study finds an error in them, record it in the Register.

REGISTER (append after the study, under "## Research register"; the
style guide does not govern it)
1. Materials: the four files used, with the source file's version (the
   offset applied to old pointers).
2. The re-sort: counts of keep / fold / drop / add, with one line per
   fold, drop and add (the full table stays in selection.md).
3. Load-bearing points resting on the commentary with no source check.
4. Source damage met, and what each reading rests on instead.
5. Errors or tensions found in the commentary, the run file or the
   close readings.
6. Directions not taken, including philological points cut by the
   argument test that a later study might want.
7. Word counts by part, against FORM.
8. Style-guide deviations, by rule ID, and why.

SELF-CHECK BEFORE REPORTING
- [ ] selection.md, outline.md and evidence.md exist; check passes with
      no FAIL or MOVED; evidence.md holds every quotation in the study.
- [ ] Every kept passage has a reading with all five moves; every fold
      has a home in a bridge or another reading.
- [ ] Every bridge says what the stretch must achieve and what is
      settled; every part ends on what the next must supply.
- [ ] No paragraph is about wording alone; each philological point
      passes the argument test.
- [ ] All non-English is translated; every original kept passes the
      delete test.
- [ ] Forward and backward references are true; the outline's
      dependences match the readings.
- [ ] Source damage is declared where it touches a passage; nothing is
      repaired from memory.
- [ ] The close answers the title's question and states a limit.
