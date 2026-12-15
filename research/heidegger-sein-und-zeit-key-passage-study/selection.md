# Selection: *Sein und Zeit* key-passage study

Re-sort of `runs/heidegger-sein-und-zeit-commentary-key-passages.md` (91 rows, all done) by argument, per `prompts/key-passage-study-prompt.md`.

**Source and offset.** `sources/heidegger/heidegger-sein-und-zeit.md`. The run file's pointers were checked against the current file on 2026-12-01, after the TOC commit (2026-11-30, `4d0fb6b`) and the restoration of 30 pages (2026-10-27, `d7a1170`). Offset applied: **0**. Spot-checked 2026-12-15 at :405, :441, :453, :535, :575, :596, :600, :610, :661, :777, :945, :1031, :1232, :2294, :2635, :2647, :3087, :3172, :3847, :3892, :4422, :4448, :5027, :5045, :5327, :5394, :5901, :6844, :7102: all match. The close readings' pointers come from the same check and carry the same offset. Every quotation is re-located by `scripts/study_prep.py check` in any case (evidence.md).

**English.** Welch's annotated translation (`heidegger-being-and-time.md`) is held, but it has no page markers and renders the terms of art in its own vocabulary ("being-there" for *Dasein*, and so on). The study's quotations are its own working renderings from the German, in the conventional English vocabulary; evidence.md gives Welch's line for each kept passage's key sentence where it was located.

Columns: verdict (keep / fold / drop / add); role (premise, definition, turn, objection, reply, result, programme); the reading (§ of the study) that carries the row.

| row | § and page | verdict | role | depends on | carried forward to | study |
|---|---|---|---|---|---|---|
| 1 | Vorbem., SZ [v] | fold | programme | — | 91 | opening; 9.4 (the torso: Part One, Division Three and Part Two never appeared) |
| 2 | SZ 1 | fold | premise | — | 3, 91 | opening (the double deficit: no answer and no perplexity). Epigraph OCR-damaged (*Verlegung* for *Verlegenheit*); the sentences quoted lie outside the damaged words and are checked against the file (evidence Q01); the damage is recorded in note s0a |
| 3 | §1, SZ 4 | keep | turn | 2 | 4, 7 | 2.1 |
| 4 | §2, SZ 5–7 | keep | definition | 3 | 5, 7, 15, 53, 91 | 2.2 |
| 5 | §2, SZ 7–8 | fold | reply | 4 | 43, 70 | 2.2 (the circle objection answered), 5.3, 8.2 |
| 6 | §3, SZ 9 | fold | premise | 4 | 8 | 2.3 placing (ontological priority: sciences rest on regional ontologies, which rest on the meaning of being) |
| 7 | §4, SZ 12 | keep | definition | 4, 6 | 8, 16 | 2.3 |
| 8 | §4, SZ 13 | fold | programme | 7 | 9, 57 | 2.3 (fundamental ontology in the existential analytic) |
| 9 | §5, SZ 17, 19 | keep | programme | 8 | 11, 57, 73, 78, 91 | 3.1 |
| 10 | §6, SZ 22 | fold | programme | 9 | 11, 25 | 3.2 (destruction defined and guarded) |
| 11 | §6, SZ 25–26 | keep | premise | 9, 10 | 87, 91 | 3.2 |
| 12 | §7, SZ 27–28 | fold | premise | — | 15 | 3.3 placing (the maxim) |
| 13 | §7 A, SZ 28–29 | fold | definition | — | 15 | 3.3 (formal concept of phenomenon; the derivation is etymological but only the result is used) |
| 14 | §7 B, SZ 32–33 | fold | definition | — | 15, 55 | 3.3 (*logos* as letting be seen; carried to 6.4) |
| 15 | §7 C, SZ 35, 38 | keep | definition | 12–14 | 23, 54, 70 | 3.3 |
| 16 | §9, SZ 42 | keep | definition | 7 | 17, 33, 50 | 4.1 |
| 17 | §9, SZ 42–43 | fold | definition | 16 | 37, 57, 62 | 4.1 (mineness; authenticity and inauthenticity as modes) |
| 18 | §9, SZ 44 | fold | definition | 16 | 26 | 4.1 (existentials vs categories); the forensic etymology cut by the argument test |
| 19 | §10, SZ 48–49 | fold | objection | 16 | — | Part 4 bridge (anthropology's inherited guides; destruction in miniature) |
| 20 | §12, SZ 53 | fold | definition | 16 | 23, 50 | 4.2 placing (unitary phenomenon, three moments) |
| 21 | §12, SZ 54 | drop | — | — | — | wording only (*innan*, *bin*/*bei*); the thesis (in-being as dwelling-alongside, not spatial containment) is carried in 4.2 without the etymology; restored page |
| 22 | §12, SZ 56–57 | drop | — | — | — | coinage of *Besorgen* from everyday senses; term used, the derivation not needed; restored page |
| 23 | §13, SZ 62 | keep | turn | 20 | 52, 53, 54, 77 | 4.2 |
| 24 | §14, SZ 64–65 | fold | definition | 16 | 27 | Part 4 bridge, 4.3 placing (the four senses of "world") |
| 25 | §15, SZ 68 | fold | objection | 24 | 26 | 4.3 placing ("thing" refused as a starting point) |
| 26 | §15, SZ 69 | keep | definition | 18, 25 | 27, 77 | 4.3 (with §16 added) |
| add-a | §16, SZ 74–75 (:1387–:1411) | add | turn | 26 | 27, 48 | 4.3: the world "announces itself" in the disturbance of reference; the step from equipment to world, which no row carries |
| 27 | §18, SZ 84 | keep | definition | 26, add-a | 29, 78 | 4.4 |
| 28 | §18, SZ 85 | fold | programme | 27 | 78 | 4.4 forward pointer (a priori perfect; the commentary's link to §69a is its own — run file correction §18.5) |
| 29 | §18, SZ 87 | fold | result | 27 | 42, 78 | 4.4 (significance as worldhood) |
| 30 | §23, SZ 105 | fold | definition | 27 | 32, 79 | Part 4 close (de-severance and directionality); the hyphen cut by the argument test |
| 31 | §23, SZ 109–10 | drop | — | — | — | Kant's orientation essay: a confirmation of row 32's thesis against one target; mentioned in a note only |
| 32 | §24, SZ 111 | fold | result | 30 | 79 | Part 4 close (space neither in the subject nor the world in space) |
| 33 | §25, SZ 117 | fold | premise | 16 | 37, 72 | 5.1 placing; carried to 8.3 (self-constancy) |
| 34 | §26, SZ 118 | fold | definition | 20 | 37 | 5.1 placing (being-with) |
| 35 | §26, SZ 119–20 | drop | — | — | — | Humboldt's locative pronouns: support from wording only |
| 36 | §26, SZ 122 | fold | definition | 34 | 68 | 5.1 (two extremes of solicitude; the leaping-ahead returns with resoluteness, 7.5) |
| 37 | §27, SZ 128 | keep | result | 33, 34 | 47, 61, 88 | 5.1 |
| 38 | §28, SZ 132–33 | fold | programme | 20 | 39, 54 | 5.2 placing (Dasein *is* its disclosedness, the clearing) |
| 39 | §29, SZ 135 | keep | definition | 38 | 48, 50, 66 | 5.2 |
| 40 | §31, SZ 145 | fold | definition | 38 | 42, 62 | 5.3 (understanding as projection upon possibilities) |
| 41 | §32, SZ 150 | fold | definition | 40 | 57 | 5.3 (fore-structure; audited in §45, 7.1) |
| 42 | §32, SZ 151 | keep | definition | 40, 41 | 73, 91 | 5.3 |
| 43 | §32, SZ 153 | fold | reply | 5, 42 | 70 | 5.3 (the circle entered rightly); 8.2 |
| 44 | §33, SZ 158 | keep | turn | 42 | 54 | 5.4 |
| 45 | §34, SZ 163 | fold | definition | 44 | 64 | Part 5 bridge after 5.4 (discourse as the articulation of intelligibility; hearing and keeping silent, needed by conscience) |
| 46 | §36, SZ 171 | fold | — | 37 | 47 | Part 5 close (curiosity); Augustine cut by the argument test |
| 47 | §38, SZ 175–76 | fold | definition | 37, 45, 46 | 48 | Part 5 close and 6.1 placing (falling defined, theological sense refused). Folded rather than kept: its step (falling as flight) is used only by anxiety, and 6.1 must begin from it |
| 48 | §40, SZ 186–87 | keep | turn | 39, 47, add-a | 50, 58, 65 | 6.1 (restored page: emphasis checked only against the file) |
| 49 | §40, SZ 188–89 | fold | result | 48 | 65 | 6.1 (uncanniness as not-at-home; the gloss stated as a result, the etymology not argued from) |
| 50 | §41, SZ 192 | keep | result | 20, 39, 40, 47, 48 | 57, 73 | 6.2 (restored pages) |
| 51 | §42, SZ 196–99 | fold | reply | 50 | — | 6.2 test (the pre-ontological attestation, and its weight) |
| 52 | §43 a, SZ 205 | fold | objection | 23 | 53 | 6.3 placing (the scandal turned) |
| 53 | §43 c, SZ 212 | keep | result | 4, 23, 52 | 56, 91 | 6.3 |
| 54 | §44 a, SZ 217–18 | keep | turn | 15, 23, 44 | 55, 56 | 6.4 |
| 55 | §44 b, SZ 219–22 | fold | result | 14, 54 | 70 | 6.4 (truth as unconcealment, and wrested; the privative etymology kept in one sentence as Heidegger's own warrant) |
| 56 | §44 c, SZ 226–30 | fold | result | 53, 54 | 91 | 6.4 close (truth "is there" only while Dasein is; being and truth) |
| 57 | §45, SZ 231–35 | keep | programme | 41, 50 | 58, 62, add-b, 73 | 7.1 |
| 58 | §47, SZ 240 | fold | objection | 57 | 60 | 7.2 placing (the death of others no substitute) |
| 59 | §48, SZ 245 | fold | reply | 58 | 60 | 7.2 placing (being toward the end, not ending) |
| 60 | §50, SZ 250–51 | keep | definition | 57–59 | 61, 62, 88 | 7.2 |
| 61 | §51, SZ 252–54 | fold | result | 37, 60 | 62, 88 | 7.2 (the "one dies" as evasion) |
| 62 | §53, SZ 262 | keep | turn | 60, 61 | add-b, 76 | 7.3 |
| 63 | §53, SZ 266 | fold | result | 62 | add-b | 7.3 (the gathering sentence; "only ontological possibility" kept as the limit) |
| 64 | §56, SZ 273 | fold | definition | 45 | 65 | 7.4 (the call says nothing) |
| 65 | §57, SZ 275–78 | keep | result | 48, 49, 64 | 66 | 7.4 |
| 66 | §58, SZ 283–85 | keep | definition | 39, 65 | 68, add-b | 7.4 (read together with 65: who calls and what the call gives to understand) |
| 67 | §58, SZ 288 | fold | result | 66 | 68 | 7.4 close (wanting to have a conscience) |
| 68 | §60, SZ 296–97 | keep | definition | 67, 36 | 69, add-b | 7.5 |
| 69 | §60, SZ 299–300 | fold | definition | 68 | 76 | 7.5 (the situation) |
| add-b | §62, SZ 305–10 (:4996–:5027) | add | turn | 62, 68 | 70, 73 | 8.1: anticipation and resoluteness joined; the "factical ideal" objection raised by the text itself (:5027). No row carries §62: row 63 points to it and the "Considered and dropped" list drops §62.14 only |
| 70 | §63, SZ 311–15 | keep | reply | 5, 43, add-b | 73 | 8.2 |
| 71 | §64, SZ 319–20 | fold | objection | 33 | 72 | 8.3 placing (Kant's "I think": world missing) |
| 72 | §64, SZ 322 | fold | result | 33, add-b | 73 | 8.3 placing (self-constancy as anticipatory resoluteness; the hyphen cut by the argument test) |
| 73 | §65, SZ 325–26 | keep | result | 42, 50, add-b, 70 | 75, 78 | 8.3 |
| 74 | §65, SZ 329 | fold | definition | 73 | 78 | 8.3 (the ecstases; priority of the future) |
| 75 | §65, SZ 331 | fold | result | 73, 74 | 78, 88 | 8.3 (the four theses) |
| 76 | §68 a, SZ 338 | fold | definition | 62, 69 | 88 | Part 9 bridge (the moment of vision as the authentic present) |
| 77 | §69 b, SZ 362–63 | fold | result | 23, 26 | 78 | 9.1 placing (the genesis of theory in the projection of nature) |
| 78 | §69 c, SZ 365–66 | keep | programme | 9, 27, 73–75 | 91 | 9.1 |
| 79 | §70, SZ 367–69 | drop | — | — | — | wording (*nimmt Raum ein*); the derivation of spatiality from temporality is mentioned in the Part 9 bridge |
| 80 | §71, SZ 370–71 | fold | — | — | — | Part 9 bridge (everydayness itself still a problem) |
| 81 | §72, SZ 374–75 | fold | objection | 57, 73 | 83 | 9.2 placing (the "between" of birth and death; Dasein stretched along) |
| 82 | §73, SZ 380–81 | fold | result | 81 | 83 | 9.2 placing (Dasein primarily historical; the antiquities) |
| 83 | §74, SZ 384 | fold | definition | 62, 68, 81 | 84 | 9.2 (fate and destiny; recorded without loading, as the run asks) |
| 84 | §74, SZ 385–86 | keep | definition | 83 | 91 | 9.2 |
| 85 | §77, SZ 399–403 | drop | — | — | — | Yorck and Dilthey: a confirmation from the tradition; the formula "generic difference between the ontic and the historical" mentioned in a note |
| 86 | §79, SZ 407 | fold | definition | 73 | 88 | 9.3 placing (datability) |
| 87 | §81, SZ 421 | fold | target | 11, 86 | 88 | 9.3 placing (Aristotle's definition read as the now-time) |
| 88 | §81, SZ 424–25 | keep | reply | 37, 60, 75, 86, 87 | 91 | 9.3 |
| 89 | §82, SZ 428–34 | fold | target | 88 | 90 | 9.4 placing (Hegel's now-time) |
| 90 | §82, SZ 435–36 | fold | target | 89 | 91 | 9.4 placing (spirit does not fall into time) |
| 91 | §83, SZ 436–37 | keep | programme | 1, 9, 42, 53, 78 | — | 9.4 (close) |

## Counts

Kept 30, added 2, folded 55, dropped 6 (rows 21, 22, 31, 35, 79, 85; none blocked). Readings: 30. The 30 kept rows make 29 readings (rows 65 and 66 are read together in 7.4); add-b is the thirtieth (8.1); add-a is read with row 26 in 4.3. Rows 1 and 2 are folded into the opening.

## Rules applied, and where they bit

- **(b) turn / (c) target rows.** Kept unless another row carries the step: 3, 23, 44, 48, 54, 62, 88 kept as turns; 5, 43 folded (the circle has one reading, 5.3, and returns in 8.2); 52 folded into 53; 56 folded into 54; 87, 89, 90 folded (Aristotle and Hegel are contrasts the argument of §§81–82 uses, not steps of their own); 85 dropped (Yorck confirms §§72–76 from outside).
- **(a) term rows** kept only where the term carries a thesis the later argument uses as a premise: 7 (existence), 16 (essence in existence), 26 (readiness-to-hand), 27 (involvement), 39 (thrownness), 42 (meaning), 60 (death), 66 (guilt), 68 (resoluteness), 84 (repetition). Folded: 17, 18, 24, 34, 36, 40, 41, 74, 76, 83, 86.
- **(d) and (e) rows.** Kept only where the argument depends on the wording: none is kept *for* its wording. Row 13 (the etymology of *phainomenon*) is folded because §7 uses only its result, the formal concept. Row 55's privative *a-lētheia* is kept in one sentence in 6.4, because Heidegger offers the word as the warrant for the existential concept of truth, and the reading must say how much it carries. Dropped as wording only: 21, 22, 35, 79.
- **Considered and dropped.** Re-read: §7C.4 (what is concealed "in an exceptional sense" is the being of beings, :941) is an argument step the study needs; it is quoted in 3.3 as part of row 15. §52.13 (the full existential concept of death) is folded into 7.2. §62.14 ("sober joy") stays out. §20.4/§21.8 (Descartes' being as constant presence-at-hand) is carried by the Part 4 bridge, in one sentence.
- **Commentary walk: turns with no row.** §16 (the world announces itself in disturbance) is added (add-a). §62 (anticipatory resoluteness, and the factical-ideal objection) is added (add-b). §8 (the outline of the treatise) carries the plan the book does not complete: the opening and 9.4 carry it, from the source (:983–:997), not as a reading. §39 (the question of the structural whole) is carried by the 6.1 placing. §§46, 49 and 52 are carried by the 7.2 placing. §§54–55 (the problem of attestation) are carried by the Part 7 bridge before 7.4. §61 (the methodical step) is carried by the Part 8 bridge. §66 (the tasks of a repetition) and §67 are carried by the Part 9 bridge. §§75–76 (world-history, historiography) and §78 by the Part 9 placings.
- **Target.** 30 readings for a book of 83 sections: at the top of the range, because the book has two divisions of unequal method and an introduction that sets the programme.

## The argument in four sentences

*Sein und Zeit* asks for the meaning of being, and finds that the question cannot be asked without first making transparent the being that asks it, since that being, Dasein, is distinguished by understanding being at all. Its route is a regress of grounds: everydayness discloses being-in-the-world, whose unitary structure is care (Division One); care is shown to be whole and authentic only through being toward death and conscience, which an attestation in Dasein's own existence must supply, and its meaning is then found to be temporality (Division Two, chs. 1–3), which is confirmed by re-deriving everydayness, historicity and the ordinary concept of time from it (chs. 4–6). Its answer, as published, is that temporality is the meaning of the being of Dasein, and that the ecstases of temporality have horizons, whose unity makes world and the understanding of being possible. What it leaves open is the step its title names: whether time is the horizon of being as such, which the book defers to a Third Division it never published and leaves, in its last paragraph, as a question.
