# Lacan, Seminar II, on Freud

Skill: paragraph-by-paragraph-comparative-commentary

Commentary R (reading text): commentaries/lacan/lacan-seminar-2-the-ego-in-freuds-theory-and-in-the-technique-of-psychoanalysis-commentary.md
  Complete since 2026-11-29 (sessions I–XXIV; commit 5e0bcc8 on main). Units: its numbered sections per session, plus the
  unnumbered opening. From session VII on, each session gives its date and Points-edition page range (record it at the session's lead).
  Session VII was rewritten in that revision (Merleau-Ponty, entropy, Gribouille, Kierkegaard, circulating message). The earlier VII
  (fort-da, Lucretius as pedagogy, analyst's resistance) no longer exists, and the fort-da is not discussed anywhere in CR.
  Known garbles: "Eldorado" (V.3, an analyst's name); "der Kern unseres Wesen" (IV.1, SA reads *Wesens*);
  "nutritional hygiene" in Pontalis's report (II.2; no match in JLP).
  CR's own corrections (keep, attributed to CR): "Karlus Mayer" (VII.2), libido section dated 1915 (VIII.1), "von Frisch" for von Uexküll (VIII.1).
Commentary P (read text): none for the pivot text. Existing maps for auxiliary works:
  commentaries/freud/freud-das-unbewusste-commentary.md (GW X 264–303)
  commentaries/freud/freud-gw-13-massenpsychologie-und-ich-analyse-commentary.md (GW XIII; stops at ch. VI)
Source R: not in either repository. Lacan, *Le Séminaire II*, ed. Miller, Seuil 1978. Every report of Lacan's move rests on Commentary R;
  no Lacan French is quoted; cite "S2 IV.2", "S2 IV, opening".
Source P: not in the sources repo. Fetched 2026-11-29 from Projekt Gutenberg-DE (public domain), www.projekt-gutenberg.org/authors/sigmund-freud/books/…
  (append `/chapter/N?gl_reading_mode=1`; the site rate-limits, so retry with a pause):
  - sigmund-freud-jenseits-des-lustprinzips (chapters 1–7 = I–VII). Inline page numbers 217–272 appear to be SA III (not confirmed in print).
    A number before a word marks the start of that page. The online text omits Rückert's closing verse.
  - sigmund-freud-das-ich-und-das-es (chapter/2 = II … chapter/5 = V; SA III 283–330). Ch. III's opening note (296 n.) has no inline marker.
  - sigmund-freud-die-traumdeutung (chapter/7 = VII, SA II 488–588; chapter/2 = II, the Irma dream, SA II 100–141).
    Inline numbers in TD also include cited page numbers (e.g. Fechner "520 f." at TD 512): check the marker by context.
  Not available: Entwurf, Fliess letters, Psychopathologie des Alltagslebens, Die Verneinung, Totem und Tabu, Abriß,
  Das ökonomische Problem des Masochismus; Massenpsychologie VII–XII; Triebe und Triebschicksale; Zur Einführung des Narzißmus;
  Notiz über den Wunderblock; Das Motiv der Kästchenwahl; Vorlesungen; TD ch. VI (castle dream). Wikisource rate-limits;
  archive.org, gutenberg.org, zeno.org, textlog.de are blocked by the network policy.
  Consider adding these Freud texts to faultynode/sources (corpus map in the same commit); not done in this run.
R cites P in: German and the French *Essais de psychanalyse* (S2 II.2); Lacan's French not available, so no rendering is weighed
  except terms Commentary R records (*insistance*, *automatisme de répétition*).
Languages: R French; P German. Translations are working renderings; English first, German in parentheses only where wording carries the point.
Range of R: whole seminar, sessions I–XXIV.
Output: outputs/lacan-s2-on-freud-comparative-commentary.md

## Pair-specific notes

### Misreading guards

1. Symbolic/imaginary/real, *moi*/*je*, the Other are Lacan's. Freud has one word, *Ich*; nothing in Freud answers to *je*.
2. Freud's Ich in JLP is "das zusammenhängende Ich" (229): partly unconscious, holding motility (IE 294). Not a self-image.
3. JLP is not one position: ego vs sexual drives (ch. V) → life vs death drives (ch. VI); pleasure principle against repetition (ch. III) → serving the death drives (ch. VII, 271). Ask which dualism.
4. Freud's speculation is self-described as unbelieved (234, 267–268, 263 "mystisch"). Lacan's "concept"/"rationalism" re-weights it.
5. Chronology: IE 1923, Entwurf published 1950. Nirvana separated from the pleasure principle only after JLP (JLP 264 joins them).
6. Interlocutors are third voices: Pontalis's report (II.2); Hyppolite reads JLP through IE (fusion/defusion, IE 308).
7. Freud's "Bildersprache" (268) is Freud's claim, not yet the autonomy of the symbolic; Freud expects biology to call the figures in (268–269).
8. "Kernel": TD 573 (kernel of our being = unconscious wishes, genetic reason) / JLP 229 (kernel of the ego unconscious) / IE 296 n. (kernel of the ego = Pcpt-Cs). Do not treat as one doctrine.
9. "Inertia" in JLP (246) names the drive's conservatism, not the regulative principle (= Konstanzprinzip, 219).
10. Repetition in JLP is restoration of an earlier state (246, 266; TD 539). Lacan's reminiscence/repetition split (VII.4) divides one Freudian concept; do not read it back as Freud's.
11. The Entwurf is unavailable: test Lacan's Entwurf claims only where TD VII or JLP IV restate the apparatus (TD 512–518, 539, 547, 571; JLP 234–238).
12. Freud keeps the psychic locality "auf psychologischem Boden" (TD 512); his optical figure gives "ideelle Örtlichkeiten" (512–513). Lacan's "not psychic" (XI.3) contests this.
13. Freud's regression predates the 1900 schema (TD 518 n. Albertus Magnus; 521, the 1896 paranoia case).

### Glossary (fixed for this run)

- *Ich* "ego"; Lacan *moi* "ego" (kept as *moi* where set against *je*); *je* kept.
- *Trieb* "drive" (Lacan's "instinct" kept only in "death instinct" when reporting Lacan); *Todestrieb* "death drive".
- *Wiederholungszwang* "compulsion to repeat"; Lacan *insistance* "insistence" (marked as his rendering).
- *Lustprinzip* "pleasure principle"; *Realitätsprinzip* "reality principle"; *Konstanzprinzip* "constancy principle"; *Nirwanaprinzip* "Nirvana principle".
- *Bindung*/*binden* "binding"; *Besetzung* "cathexis"; *Reizschutz* "shield against stimuli"; *Bläschen* "vesicle"; *Rindenschicht* "cortical layer".
- *Bildersprache* "figurative language"; *Schicksalszwang* "fate compulsion"; *Triebverzicht* "renunciation of drive satisfaction"; *Bemächtigungstrieb* "drive to mastery"; *Entmischung* "defusion".
- System abbreviations: Bw = Cs., Vbw = Pcs., Ubw = Ucs., W-Bw = Pcpt-Cs.

### Key passages (numbered as in the output)

1. JLP 229: ego/repressed replaces Cs./Ucs.; "Kern des Ichs" unconscious; the repressed offers no resistance, strives to break through.
2. JLP 251–252: no drive to perfection; progress from the gap between satisfaction demanded and found; Eros as substitute.
3. JLP 228: history of technique (Deutungskunst → resistance → repeating instead of remembering).
4. JLP 268: Bildersprache; without the terms the processes would not be perceived; hope of physiological terms.
5. JLP 249 / 262: self-preservation drives as "Trabanten des Todes", then withdrawn.
6. JLP 261–263: libidinal monism threat; "von Anfang eine dualistische"; Jung monistic; "um jeden Preis" (263).
7. JLP 270–271: pleasure principle serves a function of return to rest; "im Dienste der Todestriebe".
8. TD 572–573: "Kern unseres Wesens", unconscious wishes, late arrival of secondary process, "einen Zwang".
9. IE 294: ego "Projektion einer Oberfläche"; rider with borrowed forces; motility.
10. JLP 235–238: consciousness in place of the memory trace; "verpufft"; boundary position; cf. TD 547 sense organ.
11. JLP 225 n.: the mirror footnote ("Bebi o–o–o–o", mirror image "fort").
12. JLP 220: reality principle as postponement of satisfaction.
13. JLP 219 / 246: Fechner's tendency to stability, Konstanzprinzip; "Äußerung der Trägheit im organischen Leben".
14. JLP 230: "Unlust für das eine System ... Befriedigung für das andere"; the new fact of repetition without possibility of pleasure.
15. JLP 264: Herabsetzung, Konstanterhaltung, Aufhebung = Nirwanaprinzip, expressed in the pleasure principle.
16. JLP 248: "Das Ziel alles Lebens ist der Tod".
17. JLP 234 / 267–268: speculation; "ich weiß nicht, wie weit ich an sie glaube"; advocatus diaboli.
18. JLP 246 / 266 / TD 539: repetition as restoration of an earlier state (against Lacan's reminiscence/repetition split, VII.4).
19. IE 301–303: superego double imperative ("So (wie der Vater) darfst du nicht sein ... manches bleibt ihm vorbehalten"); heir of the Oedipus complex; phylogenetic heritage.
20. JLP 224–227: fort-da (o–o–o–o read as "fort" by mother and observer; "Da"; Triebverzicht; mastery, revenge; "keine sichere Entscheidung"; play presupposes the pleasure principle). Not discussed in CR's Seminar II; used as a silence (VII).
21. TD 503 / 130: the navel ("netzartige Verstrickung unserer Gedankenwelt"; Irma note at the three women).
22. IE 303: "das höhere Wesen ... Ichideal oder Über-Ich"; the deepest becomes the highest (against S2 X.1).
23. TD 512–513: microscope/camera, "ideelle Örtlichkeiten"; "feste Reihenfolge ... zeitlichen Folge".
24. TD 493: "behandelt wie einen heiligen Text".
25. TD 495 n.: "nur ... eine technische Regel"; the father's death is not a resistance; resistance in the "Ausnützung".
26. TD 512: Fechner's other "Schauplatz"; "psychische Lokalität"; "auf psychologischem Boden".
27. TD 552: "wem?"; "Summation von zwei Personen"; the fairy tale of the couple's three wishes.
28. TD 518 n. / 521: regression in Albertus Magnus and in the 1896 paranoia case.
29. TD 120–121 / 127: "Auflösung und Lösung"; the "Lösung" in quotation marks.
30. IE 297: "der Charakter des Ichs ein Niederschlag der aufgegebenen Objektbesetzungen"; "Skala der Resistenzfähigkeit".
31. TD 135–136: trimethylamine leads to Fliess's sexual chemistry and to sexuality.
32. TD 550: unconscious processes "unzerstörbar"; "nichts vergangen oder vergessen".
33. JLP 229–230 against S2 XVII.1 / XVIII.2: resistance from the patient's ego, not from the analyst's force.
34. TD 543: "der Wunsch zu schlafen" of the dominant system.
35. IE 316: negative therapeutic reaction from a "moralischen" factor, a sense of guilt (against "life does not want to be healed", XVIII.3).
36. IE 322: "Die Psychoanalyse ist ein Werkzeug, welches dem Ich die fortschreitende Eroberung des Es ermöglichen soll" (against Lacan's reading of "Wo Es war", XIX.3; the 1933 maxim itself unavailable).
37. IE 322: the ego "als armes Ding, welches unter dreierlei Dienstbarkeiten steht" (Sosia, XXI.2).
38. IE 292: the egg schema; ego "aus dem W-System als Kern entwickelt ... wie die Keimscheibe dem Ei aufsitzt"; "fließt nach unten hin mit ihm zusammen".
IE 319–320 (verified): superego in melancholia "wie eine Reinkultur des Todestriebes" (XX.1).
39. TD 504: free association, "ganz ohne unser Dazutun", "zuversichtliche Erwartung" (XXIII.1).
40. IE 313 / 325: the death drives "im wesentlichen stumm", "der Lärm des Lebens meist vom Eros"; "stummen, aber mächtigen Todestriebe ... nach den Winken des Lustprinzips" (against XXIV.3's "mask of the symbolic order"). Also IE 316: the guilt feeling "für den Kranken stumm".

Also used: TD 125–139 (Irma text, Mathilde 131, shoulder 132, wish 137, kettle 138–139), 495 (doubt), 496 (Kanal), 513–518 (schema, Er-systems 515–516, Vbw 517), 542 and n. (Jackson; symptom); JLP 217–218, 219–220, 229–230 (Spiegelung; Sexualforschung), 245, 260–261, 270; IE 308 (musculature). JLP 230 n. (suggestion aids repetition), 232–233 (fate compulsion; rarely pure; "ursprünglicher, elementarer"), 241–242 (accident dreams, binding prior to the pleasure principle), 245–246 (pleasurable repetition vs transference; unbound traces), 259 (Schopenhauer), 264–266 (sexual drive, Aristophanes myth), 268–269 (biology); TD 539, 571 (perceptual/thought identity), 580, 587 (psychical reality); IE 296 n., 308; GW X 270 (via commentary).

## Progress
Last completed unit: S2 XXIV.3, with the closing paragraph of "Final" and the closing paragraph for the whole seminar. Range complete (sessions I–XXIV).
Open threads: the navel's two readings (IX.2, XV.1); texts not available (Entwurf, Wolf Man, Psychopathologie, Witz, Zur Einführung des Narzißmus,
Triebe und Triebschicksale, Neue Folge, Wunderblock, TD chs. III and VI); Lacan's French not checked anywhere; SA pagination not confirmed against print.
Revision 2026-11-29: S2 VII rewritten from CR's revised account; KP 18–20 renumbered (Kierkegaard 18, superego 19, fort-da 20).
