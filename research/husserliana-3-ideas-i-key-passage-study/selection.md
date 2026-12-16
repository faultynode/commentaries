# Selection: *Ideen I* (Hua III/1) key-passage study

The re-sort of the key-passage lists by argument, per `prompts/key-passage-study-prompt.md` step 1.

## Materials and scope

Hua III/1 has two commentaries and two key-passage lists in this repository, and neither reaches the first half of the book.

- **P** rows: `runs/husserliana-3-ideas-i-parts-3-4-commentary-key-passages.md` (32 rows, §§63–153), on `commentaries/husserl/husserliana-3-ideas-i-parts-3-4-commentary.md`; close readings in `outputs/husserliana-3-ideas-i-parts-3-4-commentary-close-readings.md`.
- **L** rows: `runs/husserliana-3-ideas-i-commentary-key-passages.md` (23 rows, §§111–153), on `commentaries/husserl/husserliana-3-ideas-i-commentary.md`; close readings in `outputs/husserliana-3-ideas-i-commentary-close-readings.md`. Where an L row and a P row nominate the same passage, the P row is the one counted and the L row is folded into it.
- **A** rows: passages added from the source. **No commentary, key-passage list or close reading covers Sections One and Two (§§1–62).** The book's argument cannot be followed without them (Part Three begins from their result, and §§76, 135, 142–144 refer back to §§31–55), so the study reads five passages from Sections One and Two directly from the source. Their bridges rest on the source alone; the Register says so.

Source: `husserl/husserl-hua-3-1-ideen-i-allgemeine-einfuhrung-in-die-reine-phanomenologie-recheck.md` (sources `3ddc9f7`). On the "Unsafe to quote" list (unreviewed conversion). Every quotation was re-located in the current file.

**Offset.** The run files' line pointers predate the sources TOC commit. In §§63–153 the current lines are the old ones **+281 to +283** (e.g. §65 passage old L2955 → L3236; §94 old L4298 → L4581; §98 old L4542 → L4825; §153 old L6926 → L7207). The offset grows by one or two lines across Part Three because the TOC inserted entries for promoted headings (§94's paragraph, §143's first sentence). All study and evidence pointers are current.

**Pages.** Hua III/1 pages come from the running-head comments (`<!-- 104 ALLGEMEINE EINFÜHRUNG … -->`). In the one-paragraph-per-line regime a head can fall a page late; where the run file or the 1913 index fixes the page more closely (§70 at Hua 148), that page is given and lies within the markers' range.

## The re-sort

| row | § and page | verdict | role | depends on | carried forward to |
|---|---|---|---|---|---|
| A1 | §24, Hua 51 (src L1623) | **add, keep** (2.1) | premise | §§19–23 | §§67, 136, 141, 145 |
| A2 | §§30–32, Hua 61–65 (src L1816, L1832, L1839, L1847, L1853) | **add, keep** (2.2) | definition | §§27–29 | §§76, 109–111, 135 |
| A3 | §§44, 46, Hua 92, 98 (src L2387, L2500) | **add, keep** (2.3) | premise | §§41–42 | §§49, 79, 138, 143, 150 |
| A4 | §49, Hua 104–106 (src L2636–L2654) | **add, keep** (2.4) | turn | A3 | §§55, 76, 81, 135, 142 |
| A5 | §55, Hua 120–121 (src L2951, L2955) | **add, keep** (2.5) | result / programme | A4 | §§86, 135, 142–153 |
| P1 | §65, Hua 138–139 | fold → Part 3 bridge | programme | §63 | §§66–79 |
| P2 | §67, Hua 141–142 | fold → Part 3 bridge and 3.1 | definition | A1 | §§68–70, 136 |
| P3 | §70, Hua 148 (src L3413–3418) | **keep** (3.1) | premise | P2, §4 | §§79, 149 |
| P4 | §72, Hua 152 (src L3487–3497) | fold → 3.2 | definition | — | §§73–75 |
| P5 | §§74–75, Hua 155–156 (src L3527, L3535) | **keep** (3.2), with P4 and §73 (src L3512) | turn | P4 | §§83, 143, 149 |
| P6 | §79, Hua 172–173 (src L3903) | fold → 4.1 | objection | §§77–78 | P7 |
| P7 | §79, Hua 176, note Hua 178 (src L3923, L3972) | **keep** (4.1) | reply | P6, A3 | §150 |
| P8 | §81, Hua 182 (src L4019) | **keep** (4.2) | turn | A4 | §§113, 118 |
| P9 | §83, Hua 186 (src L4065) | **keep** (4.3) | definition | P5 | §§143, 149 |
| P10 | §85, Hua 194 (src L4148–L4160) | **keep** (4.4) | definition | §§36, 41 | §§86, 88, 97 |
| P11 | §86, Hua 196–197 (src L4200, L4203) | **keep** (4.5) | programme | P10 | §§135, 149–153 |
| P12 | §88, Hua 203–205 (src L4306, L4338) | **keep** (5.1) | definition | P10, A2 | all of Parts 5–9 |
| P13 | §89, Hua 205 (src L4347) | **keep** (5.2) | result | P12 | §§98, 135 |
| P14 | §90, Hua 208 (src L4372) | **keep** (5.3) | objection / reply | P12 | §98 |
| P15 | §94, Hua 217–218 | fold → Part 6 bridge | turn | P12 | §§124, 133 |
| P16 | §98, Hua 230 (src L4825) | **keep** (6.1) | definition | P13, P14 | §§128–135 |
| P17 | §104, Hua 242 (src L4989) | **keep** (6.2) | definition | §103 | §§105, 113–117, 139 |
| P18 | §109, Hua 248 (src L5097, L5099) | **keep** (6.3) | definition | P17, A2 | §§110–117 |
| P19 | §110, note 110, Hua 250, 254 (src L5174) | fold → 6.3 | objection | P18 | — |
| P20 | §117, Hua 271–272 (src L5565–L5568) | **keep** (6.4), with L5 | result | P17, L4 | §§121, 124–127, 139, 147–148 |
| P21 | §124, Hua 285, 287 (src L5810–L5812, L5862–L5866) | **keep** (6.5), with L7, L8 | definition | P20 | §§126–133 |
| P22 | §129, Hua 297–298 (src L6014, L6022) | fold → 7.1 | turn / target | P12, P21 | §§130–131 |
| P23 | §131, Hua 302–303 (src L6185, L6220–L6230, L6244) | **keep** (7.1) | definition | P22 | §§132–135, 142–150 |
| P24 | §135, Hua 310, 313 (src L6357, L6413, L6415), with §76 (src L3598) | **keep** (7.2), with L12 | turn | A2, P13, P23 | §§136–145 |
| P25 | §136, Hua 316 (src L6478, L6482) | **keep** (8.1), with L13 | definition | A1, P24 | §§137–145 |
| P26 | §142, Hua 329 (src L6652), with §138 (src L6534) | **keep** (8.2), with L15 | result | P25, A3 | §§143–144 |
| P27 | §§143–144, Hua 331–332 (src L6718–L6740) | **keep** (8.3), with L16 | reply | P26, P5, P9 | §§149–150 |
| P28 | §145, Hua 334 (src L6756–L6759) | fold → 8.1 | objection / reply | P25, §21 | — |
| P29 | §148, Hua 343 | fold → Part 9 bridge | objection | P20 | — |
| P30 | §149, Hua 347–348 (src L7010, L7026, L7041, L7047) | **keep** (9.1), with L19 | result | P27, P5 | §§150–153 |
| P31 | §150, Hua 351 (src L7080) | fold → 9.1 | result | P7, A3 | — |
| P32 | §153, Hua 359 (src L7174, L7201–L7209) | **keep** (9.2), with L22, L23 | result / programme | P11, P30 | — |
| L1 | §111, Hua 250 | fold → 6.3 | definition | P18 | §112 |
| L2 | §112, Hua 252–253 | drop | — | — | — |
| L3 | §114, Hua 258–259 (src L5272) | fold → 6.3 | definition | P18 | L4 |
| L4 | §114, Hua 259–262 (src L5295) | fold → 6.3 | definition | L3 | P20, §§120, 140 |
| L5 | §117, Hua 272 | fold → 6.4 (= P20) | result | — | — |
| L6 | §119, Hua 276 | fold → Part 9 bridge | definition | §118 | §148 |
| L7 | §124, Hua 285 | fold → 6.5 (= P21) | — | — | — |
| L8 | §124, Hua 287 | fold → 6.5 | result | P21 | §§125–127 |
| L9 | §129, Hua 297–298 | fold → 7.1 (= P22) | — | — | — |
| L10 | §131, Hua 302–303 | fold → 7.1 (= P23) | — | — | — |
| L11 | §133, Hua 305 | fold → 7.1 | turn | P23 | §134 |
| L12 | §135, Hua 312–313 | fold → 7.2 (= P24) | turn | — | — |
| L13 | §136, Hua 316 | fold → 8.1 (= P25) | — | — | — |
| L14 | §137, Hua 317–318 | fold → 8.1 | definition | P25 | §§138–141 |
| L15 | §142, Hua 329 | fold → 8.2 (= P26) | — | — | — |
| L16 | §143, Hua 331 | fold → 8.3 (= P27) | — | — | — |
| L17 | §145, Hua 334 | fold → 8.1 (= P28) | — | — | — |
| L18 | §146, Hua 337 | fold → Part 9 bridge | programme | P11 | §§147–153 |
| L19 | §149, Hua 347 | fold → 9.1 (= P30) | — | — | — |
| L20 | §150, Hua 351 | fold → 9.1 (= P31) | — | — | — |
| L21 | §152, Hua 355 (src L7110) | fold → 9.2 | result | P30 | (*Ideas II*) |
| L22 | §153, Hua 358–359 (src L7174) | fold → 9.2 | reply | §153 parallel | — |
| L23 | §153, Hua 359 | fold → 9.2 (= P32) | — | — | — |

**Counts.** Kept passages: 27 (22 from the lists, 5 added). P rows: 22 keep, 10 fold. L rows: 0 keep, 22 fold (15 of them duplicates of P rows), 1 drop. A rows: 5 add.

### Folds, drops and adds, one line each

- P1 §65: self-application of method is a requirement the book states once; it governs how Parts 3–4 are to be read and goes into the Part 3 bridge.
- P2 §67: clarity = givenness is the premise §70 uses; stated in the Part 3 bridge and in 3.1.
- P4 §72: the definite manifold is introduced only to be denied of consciousness; read inside 3.2 with §§73–75.
- P6 §79 (Watt restated): the objection half of the excursus; read as the first move of 4.1.
- P15 §94: the noema of judgment and the correction of LU V §21; the step that extends the noema to the logical sphere goes into the Part 6 bridge.
- P19 §110 and note 110: assuming is a positing, Meinong named; read inside 6.3 as the boundary of neutralization.
- P22 §129: "content" relocated to the noema; the turn that opens 7.1.
- P28 §145: the feeling theory of evidence refused; an application of §136, read at the end of 8.1.
- P29 §148: Kant's "analytic" and the formal analogue of the will; Part 9 bridge, on the formal ontologies and axiology.
- P31 §150: orientation "even for God"; read inside 9.1 with §149, closing the God limit-concept begun at §44 and §79.
- L1, L3, L4: phantasy vs neutrality, "shadow" acts, positional/neutral defined by potentiality; all three are steps of the neutrality doctrine read in 6.3.
- L2 §112 drop: the row's interest is the target's vocabulary (*Sächelchen*) and an unnamed reifying psychology; the iterability law it states is not used later in the argument.
- L6 §119: nominalization; the hinge of formal logic and formal ontology, stated in the Part 9 bridge where §148 uses it.
- L8 §124: expression "not productive"; the second half of 6.5.
- L11 §133: the noematic proposition and the LU self-correction; noted in 7.1.
- L14 §137: the terminological fixing of *Evidenz* and *Einsicht*; noted in 8.1.
- L18 §146: intentionality as the problem-title of all phenomenology; Part 9 bridge.
- L21 §152: founded realities irreducible to sums; read in 9.2 as the hinge to *Ideas II*.
- L22 §153.8: ontologies as guiding threads, not grounds; read in 9.2.
- A1–A5: Sections One and Two, uncovered by any layer of the pipeline (see Materials). A1 the principle of all principles; A2 the general thesis and the epoché; A3 the inadequacy of thing-givenness and the contingency of the world-thesis; A4 the world-annihilation and absolute consciousness; A5 all reality as unity of sense, "no subjective idealism".

### Places where the argument turns and no row stands

Walked per chapter. §§1–62: no rows at all (A1–A5 supply them). §76: the "change of sign" is the hinge from Part Two to Part Three and has no row of its own; it is quoted in the Part 4 bridge and carried by 7.2, which grounds it. §§87, 97: chapter transitions carried by bridges. §113 (actual and potential positings): carried by 6.3 through L4. §§118–123 (syntheses, syntactic forms): carried by the Part 6 bridge as the extension of the doxic doctrine to articulated acts. §§125–127 (clarification in the logical sphere; whether the medium of expression is doxic): carried by 6.5's test. §§130, 132 (the full noema, the core in its fullness): carried by 7.1. §§138–141 (adequate and inadequate evidence, confirmation): §138 is quoted in 8.2; §§139–141 go into the bridge of Part 8. §§146–148: Part 9 bridge. §151 (the layers of thing-constitution): bridge to 9.2.

## The work's argument

*Ideen I* asks how a science of pure consciousness is possible that could ground all knowledge, given that every science we have rests on the general thesis of the natural attitude. Its route is a reduction that suspends that thesis without denying it, a demonstration that consciousness so reduced is a self-contained region of "absolute" being on which the world depends as on its field of sense-giving, and then a description of that region in its most general structures: reflection, hyle and noesis, noesis and noema, the doxic modalities and their neutralization, the layer of expression. Its answer is that the world bracketed returns as noema, every object "represented" by the senses in which it is meant, so that the question of reality becomes the question of reason: an object truly is if and only if the Idea of a consciousness that would give it adequately is guaranteed, and for things that Idea is the Idea in the Kantian sense of an endless, rule-governed system of appearances. What it leaves open is whether the "absolute" it starts from is the last ground (§81 says it is not), whether the transcendental constitution it projects can be carried out for every region (§§149–153 give only its programme), and whether being defined through an Idea of possible consciousness has escaped the idealism §55 disclaims.
