# P1 with Matt & Tommy — 2026 Driver Ratings

Per-race driver ratings from the [P1 with Matt & Tommy](https://www.youtube.com/@mattp1tommy) podcast's weekly ratings episodes: Matt's rating, Tommy's rating, and the fan-vote average, for every 2026 round that has had a ratings episode.

**The episodes are ground truth.** Every value in these CSVs is a number spoken on the ratings episode. The fan rating is the number read out on air — it is never re-derived from the source polls.

## Dataset shape

- One CSV per raced round: `NN-<race-slug>.csv`, where `NN` is the revised official round number zero-padded and the slug is the kebab-cased official race name with "grand-prix" shortened to "gp" — `01-australian-gp.csv`, `07-barcelona-catalunya-gp.csv`, `11-hungarian-gp.csv`. Slugs are venue-immune: a race keeps its official name's slug even if relocated (a future `16-bahrain-gp.csv` stays "bahrain" despite running at Sepang).
- Schema: `driver,team,matt_rating,tommy_rating,fan_rating`
- Nominal scale 0–10, decimals allowed. The hosts joke that their floor is 1 ("it's called F1 to 10"), but 0 is a legitimate value — fan averages have hit exactly 0.
- Fixed 22-row roster: every file lists all 22 full-time drivers, one row each, even when a driver wasn't rated. A mid-season stand-in adds a row for that round only.
- Rows are ordered alphabetically by driver surname.
- A blank cell means *that voice committed no rating for that driver*. Blank is never 0 and 0 is never blank.
- `team` is affiliation only. Episodes rate drivers, not teams — any team-level number you see elsewhere is someone's derived average, not episode data.

## Conventions

1. **Fixed 22-row roster.** All 22 full-time drivers appear in every round's file; not-rated drivers keep their row with blank rating cells. Stand-ins add a row for their round only.
2. **Naming canon.** `driver` is the full name as written in Wikipedia's 2026 season results tables, UTF-8 diacritics kept (e.g. "Nico Hülkenberg"). `team` is the short constructor common name from the same tables (e.g. "Red Bull", "Audi", "Cadillac"), never sponsor-laden entrant names. Transcript manglings are normalised to this canon via the [alias catalogue](#alias-catalogue).
3. **Row order.** Alphabetical by driver surname.
4. **Out-of-range / joke commitments** (e.g. a genuine "an 11"): the cell stays blank until the value is verified against episode audio by a human; confirmed out-of-range values are recorded in [Confirmed out-of-range values](#confirmed-out-of-range-values) and stored as dictated case by case — there is no fixed verbatim-vs-clamp rule.
5. **Novelty ratings** (stewards, safety car, the track, …) are dropped entirely — they appear nowhere in this dataset.
6. **Partial / caveated marks: per-cell independence.** A committed number is recorded regardless of caveats attached ("a 5 for the two laps he did" → 5); the caveats themselves are not captured. A voice that never commits leaves only its own cell blank; the other cells stand.
7. **File slugs** as described under [Dataset shape](#dataset-shape).

Sprint weekends fold into the round's single rating set — the show publishes one weekend-inclusive ratings episode per round, sprint included, so there is one rating per driver per round.

**Show-side "NA" policy** (announced on air in the R1 Australia episode): a driver who does not start through no fault of their own gets "NA" — no rating from either host, explicitly "to not skew the averages across the whole season" — and no fan value is read for them. An own-fault DNS still gets rated (Piastri received 1/1/0 in R1). NA rows appear here as blank cells per convention 1; expect the show's mid-season averages to skip NA rounds. **Sprint-weekend refinement** (R2 China, on air): a no-fault DNS who ran the sprint sessions still gets graded on that running — "we've seen some competitive action" — with a stated cap that a non-starter can't score a 10 — a cap the hosts themselves override: in R5 Canada, Matt gave Lindblad (no-fault main-race DNS after a full sprint weekend) a 10 on air, acknowledging the objection ("you can't give him a 10 if you didn't start the race … I don't care"), confirmed by rating card and closing board; commitments are ground truth, the cap is show rhetoric, not a data rule. All four R2 main-race DNS drivers (Bortoleto, Albon, Piastri, Norris) received full grades. NA is for a weekend with no meaningful competitive running, not for any no-fault DNS. **Qualifying-merit refinement** (R6 Monaco, on air, Verstappen block): the NA call is case-by-case — a no-fault race non-participation still gets graded when qualifying provided meaningful competitive running: Verstappen qualified P2, took no meaningful part in the race through no fault of his own, and was graded on his qualifying by both hosts and the fans (8/9/8), explicitly instead of NA ("We are grading him for his qualifying... Monaco clearly is a special case... it is a case-by-case basis"). NA remains reserved for a weekend with no meaningful competitive running anywhere.

## Confirmed out-of-range values

None yet. When an out-of-range commitment is confirmed against audio, it gets a line here: round, driver, cell, what was said, what was stored, and why.

## Verified escalations

Escalated cells whose final state a human confirmed against the episode (audio or the on-screen rating cards):

- **R1 Australia — Ocon, `tommy_rating` = 6.** Captions rendered "a 6.5 10"; audio and the on-screen rating card confirm 6 (verified 2026-08-05). Hosts don't give half marks — see extraction rule 8.
- **R1 Australia — Sainz, `fan_rating` stays blank permanently.** No fan value was read out on air for Sainz (verified 2026-08-05). The episode is ground truth, so the cell records the absence.

## Rounds & episodes

The 2026 season runs a revised 23-round calendar: the Saudi Arabian GP was cancelled and the Bahrain GP moved to Round 16 (4 Oct, held at Sepang). Round numbers below are the revised official numbering. Sprint weekends among raced rounds: R2, R4, R5, R9.

| Rd | Race | Race date | Ratings episode | Audio feed |
|----|------|-----------|-----------------|------------|
| 1 | Australian Grand Prix | 2026-03-08 | [Our F1 Driver Ratings for the 2026 Australian Grand Prix](https://www.youtube.com/watch?v=9CPyquzNASs) | Mon 09 Mar 2026 |
| 2 | Chinese Grand Prix (sprint) | 2026-03-15 | [Our F1 Driver Ratings for the 2026 Chinese Grand Prix](https://www.youtube.com/watch?v=K3LUKArdkKM) | Tue 17 Mar 2026 |
| 3 | Japanese Grand Prix | 2026-03-29 | [Our F1 Driver Ratings for the 2026 Japanese Grand Prix](https://www.youtube.com/watch?v=yQ-wLsXi5cs) | Tue 31 Mar 2026 |
| 4 | Miami Grand Prix (sprint) | 2026-05-03 | [Our F1 Driver Ratings for the 2026 Miami Grand Prix](https://www.youtube.com/watch?v=RBHe5jXi8gU) | Tue 05 May 2026 |
| 5 | Canadian Grand Prix (sprint) | 2026-05-24 | [Our F1 Driver Ratings for the 2026 Canadian Grand Prix](https://www.youtube.com/watch?v=2ZeRBfZ07SM) | Tue 26 May 2026 |
| 6 | Monaco Grand Prix | 2026-06-07 | [Our F1 Driver Ratings for the 2026 Monaco Grand Prix](https://www.youtube.com/watch?v=G1L_T7TjWnk) | Tue 09 Jun 2026 |
| 7 | Barcelona-Catalunya Grand Prix | 2026-06-14 | [Our F1 Driver Ratings for the 2026 Barcelona-Catalunya Grand Prix](https://www.youtube.com/watch?v=eN9D-wdcLUI) | Tue 16 Jun 2026 |
| 8 | Austrian Grand Prix | 2026-06-28 | [Our F1 Driver Ratings for the 2026 Austrian Grand Prix](https://www.youtube.com/watch?v=k3EI2Wno7wQ) | Tue 30 Jun 2026 |
| 9 | British Grand Prix (sprint) | 2026-07-05 | [Our F1 Driver Ratings for the 2026 British Grand Prix](https://www.youtube.com/watch?v=JD0qToZ5E38) | Tue 07 Jul 2026 |
| 10 | Belgian Grand Prix | 2026-07-19 | [Our F1 Driver Ratings for the 2026 Belgian Grand Prix](https://www.youtube.com/watch?v=VbUctf3mvQs) | Mon 20 Jul 2026 |
| 11 | Hungarian Grand Prix | 2026-07-26 | [Our F1 Driver Ratings for the 2026 Hungarian Grand Prix](https://www.youtube.com/watch?v=ENA8tI4u7DY) | Tue 28 Jul 2026 |

Audio feed: [acast RSS](https://feeds.acast.com/public/shows/63e24225436c36001119fc66) (also backs Apple Podcasts id 1670705840 and Spotify). The audio episode sometimes lands ~half a day before the YouTube upload.

## Provenance & verification

- **Per rating:** the primary source is the episode's machine transcript on [podscripts.co](https://podscripts.co) (locate by episode title), read with the extraction rules below. Garbled, absurd, or missing values escalate up the chain: YouTube captions first, then a paired check of the video's on-screen rating card (frame grab) **and** the episode audio together — both must agree (see extraction rule 8). **On any conflict, audio always wins.**
- **Dataset-wide:** per-driver season averages computed from these CSVs are reconciled against the show's two mid-season averages specials ("Our 2026 mid-season F1 Driver Ratings: P22 to P11" and "P10 to P1", 3–4 Aug 2026, covering exactly R1–R11). Any driver whose average doesn't reconcile gets their rounds re-checked against audio.

## Extraction rules

Calibrated against the 2024 Chinese GP episode: hand-extraction with these rules matched a contemporaneous fan-maintained sheet on all 60 values.

1. **Bind numbers only from commitment phrases** — "I've gone for X (out of ten) for <driver>", "locking in X", "X from me", or the second host's agreement ("I've also gone for X", "me too", or a bare "deserves an eight" when it's the second host's only number). Everything else in a driver block is a distractor: segment ratings ("a five *for the race*" inside a 7 overall), counterfactuals ("it's an easy 10 out of 10" while committing a 9), and scale banter. A host may also waver — or even state a full commitment and then revise it live ("10 out of 10 for Antonelli … So, nine out of 10" in R2) — the **final locked value in the block wins**.
2. **Reject out-of-range numbers, then re-parse as garbled speech.** Valid range is 0–10 with decimals. A value > 10 is ASR damage ("an 8, too" can render as "82 out of 10"); the "NN → N.N" repair is one candidate, not the default. Garbles with two in-range readings escalate to audio.
3. **Fan value:** expect "The fans gave <driver> a Y" after both hosts, but catch variants ("a six from the fans as well", "they've also gone for a six", "The fans aren't, though. They've gone for a seven"). Exactly one fan value per driver block; none found → escalate.
4. **Speaker attribution is the silent killer.** Transcripts have no speaker labels. When the hosts' ratings differ, attribute only from in-block cues (names in banter, hand-offs); with no cue, escalate to audio. When they agree, attribution is moot. **Never assume Matt rates first**: he led every block in R1, but in R2 the hosts alternated first-rater strictly, block by block — and R3 alternated strictly again while starting with Tommy. Matt is reliably the MC — he reads the block intros and the fan values, and that thread runs continuously (fan reveal → next intro → grade inside single utterances). A dropped caption speaker-marker can splice the second rater's speech into Matt's fan-reveal/next-intro run, making the MC-thread continuity cue point the wrong way (R9 Hadjar: captions read as if the 6-giver rolled into "the fans gave Hajar a seven"; the cards showed the 6 was Tommy's and the 7 Matt's) — on any host-split block, MC-thread continuity is corroboration only; the on-screen cards decide. YouTube caption `>>` speaker-change markers help but can drop changes; corroborate with name cues. Host fandom self-IDs ("as a Charles Leclerc fan") are **not** reliable identity cues — both hosts profess Leclerc sympathies across R1–R2. R5 additions: alternation has held strictly R2–R5 with starters Matt, Tommy, Matt, Matt — the starter varies, re-anchor every episode; the closing P1-pick segment can carry decisive attribution evidence (R5: "Tommy's not given a 10 … Mine is Limblad" pinned the episode's only 10 to Matt); Matt has addressed Tommy as "Tom Bellingham" — treat that surname as a Tommy cue; caption `>>` speaker markers dropped many changes in R5 (merging fan-reveal→intro→grade runs across speakers) — never attribute from utterance continuity alone.
5. **Anchor each driver block on its intro sentence** — "<Driver>, qualified Xth, finished Yth" is read from notes, far less garbled than banter, and the positions cross-check driver identity. **Don't rely on block order**: episodes have run lowest-rated to P1 (2024 calibration, R1–R2) but also team-by-team in reverse constructor order (R3); the intro anchors are what identify blocks. An episode may end with a non-rating segment (R3: each host names their P1 pick) — nothing to extract there.
6. **Match drivers by alias, never exact name** — see the alias catalogue below.
7. **Expect mid-number punctuation and line-break damage** ("I have gone for A. Four out of ten"; a number split across an ad-read boundary). Normalise whitespace and punctuation before matching commitment phrases.
8. **Hosts commit whole numbers — and the video edit has rating cards.** The hosts don't give half marks (stated on air in R1 2026 and human-verified: a captioned "6.5" resolved to 6), so a fractional host grade in a transcript is ASR damage until proven otherwise. The YouTube edit also shows an on-screen card per rating — driver name, the number, and whose rating it is. **Escalations are resolved against both sources together**: grab the card frame around the disputed moment *and* check the audio; they must agree on driver, number, and whose rating. If they disagree, audio wins — log the conflict here. (One R1 frame showed "Oliver Bearman" at Tommy's Ocon 6; unconfirmed whether that was a card error or a screenshot mix-up — the both-sources rule exists precisely to catch this. R3's cards misspelled a name — "NICO HULKENGERG" — so treat the card's number and owner as the payload and confirm driver identity from the block's intro anchor.) Cards are also a cheap corroboration short of full escalation: in R3 all five host-split blocks were checked against card frames, which confirmed the transcript attribution in every case. The edit additionally runs three sidebar tallies (MATT / FAN / TOMMY) that accumulate every grade on screen between blocks, and the closing P1-pick segment shows each host's complete sorted board — a single frame grab corroborates a whole column at once (used in R4 to confirm all 66 values; R4's Hülkenberg card repeats R3's "HULKENGERG" misspelling — a recurring template typo, though not universal: R9's closing boards and sidebar spell HULKENBERG correctly). Spoken names can mislabel too: R8's Hadjar block was introduced under a joke name ("Ayumu Iwasa") and its fan reveal named a different driver entirely ("Alex Albon") — the block anchor's grid/finish positions, the in-block content, and the edit's title card + rating cards + fan badge identify the real driver. A mismatched name inside an otherwise-anchored block does not re-bind the value to another driver: each driver gets exactly one fan value per episode, and a driver whose own block already committed one cannot receive a second.

## Alias catalogue

ASR manglings observed in transcripts, mapped to canon. Grows every round — when a round's extraction hits a new mangling, append it here.

Seed examples from the 2024 calibration episode (patterns to expect, not an exhaustive 2026 list): Hulkemberg/Holkenberg/Holcombberg → Nico Hülkenberg; Sonoda/Sanoda/Sunoda → Yuki Tsunoda; Alburn/Albin → Alexander Albon; Carlos Sines/"car loss science" → Carlos Sainz; Charlotte Claire/Charlercler/Shal → Charles Leclerc; Lance Roll/Strull → Lance Stroll; Gazley/Gassley → Pierre Gasly; "Max for Stappen"/Maxa Stappen → Max Verstappen. Teams: kick Salba/Saba → Kick Sauber; Willow → Williams; Al Pina → Alpine; Hasse → Haas.

### 2026 aliases

Drivers: Gabriele Bortoleto/Bortoletto/Gabriel Bortoletto/Bortolotti/"Gabby" (host nickname) → Gabriel Bortoleto; Alfred Lindblad/"Limb Blad" → Arvid Lindblad; Isaac Hadjar/Haja → Isack Hadjar; "Anthony" (in "Anthony looked really good") → Kimi Antonelli; "the knock-on"/Knockon (in "stop later than the knock-on", "battles with Verstappen and Knockon") → Esteban Ocon; "Estie Bestie"/"SD Bestie" (host nickname + its ASR mangle) → Esteban Ocon; Hulkenberg → Nico Hülkenberg; "signs" (in "chasing down signs at the end for ninth") → Carlos Sainz Jr. Teams: "V car"/"V Carb" → Racing Bulls.

R5 additions — Drivers: Colinto → Franco Colapinto; Bhortletto/Bortalto/Bortal → Gabriel Bortoleto; Estabbanon/"Esther Banokon"/AON → Esteban Ocon; "Valtry Botas"/"Vtery Botas" → Valtteri Bottas; Lstrol → Lance Stroll; Lindlad/Limblad/"Avid Limblad"/"Arvin Limblad" → Arvid Lindblad; "Carlos sign"/"Carlos Science" → Carlos Sainz Jr.; "album" (in "a six-foot album" = "a six for Albon") → Alexander Albon; "Charlotte Clair"/Shaol/LLair → Charles Leclerc; "Kimmy Anteneelli"/Antelli → Kimi Antonelli; Vstappen/"the stappen" → Max Verstappen; Hulenberg/"Nikico Hulenberg" → Nico Hülkenberg; Pastri/Pestri → Oscar Piastri; Gazzley → Pierre Gasly. Teams: "H"/"House" → Haas; "racing balls" → Racing Bulls.

R6 additions — Drivers: Vantori Bottas/Vautary/Voucherrity/Valtry/Valtrey → Valtteri Bottas; Colopinto/Colipinto/Colopinta → Franco Colapinto; "Checo" (nickname) → Sergio Pérez; Gassi/Gazzi → Pierre Gasly; Holcomberg/Holgerbeg → Nico Hülkenberg; Estabana O'Con/Estan/Ockon/O'Con → Esteban Ocon; Olly Behrman/"Olly Bman" → Oliver Bearman; Charlechler/LeCleur/Shell (in "I thought that Shell would be all over the back of Hamilton") → Charles Leclerc; Hajjar/Hajar/Hagell/Hile → Isack Hadjar; Maxa Stauffin/"the Stappen's" (in "not on the Stappen's level") → Max Verstappen; Kimmy Antonelli → Kimi Antonelli; Avid Limblad/Avid Lindlad/Arvid Limblet/Limblood → Arvid Lindblad; Alex Alborne → Alexander Albon; Fernando Alonzo/Alonza → Fernando Alonso; Oscar Pastri → Oscar Piastri. Teams: Aster Martin/Astin Martin/Assamarton/"Asta Marton"/"Aster mine" → Aston Martin; Hassey → Haas; V-carve/"VC carb" → Racing Bulls; CAD (in "CAD like an Aster mine") → Cadillac.

R8 additions — Drivers: "Ollie" → Oliver Bearman; "Ayumu Iwasa" (spoken wrong-name gag in the R8 Hadjar block — intro and second host's commitment both used it; the block's title card and both rating cards say Isack Hadjar) → Isack Hadjar.

R9 additions — Drivers: Antonyelli/"Kimmy" → Kimi Antonelli; Espanokon → Esteban Ocon; Bman/Bayman/Bareman → Oliver Bearman; "lunch stroll"/Lancer → Lance Stroll; "hedgehog" (in "worse than hedgehog crazy")/Hajel → Isack Hadjar; Carlos SCS → Carlos Sainz Jr.; Vtory Botas → Valtteri Bottas; Charlotte Cla/Shaollair/Charlair/whilelair/Sha/Shaw → Charles Leclerc; Max Sappin/Maxappen/Max Stapen/"Max for Stephen" → Max Verstappen; Bortletto/Borletto/"Boss letter" → Gabriel Bortoleto; "Alvar Limblad"/Avid → Arvid Lindblad; Scazzy/Gazian → Pierre Gasly; "Fernando Lonto" → Fernando Alonso; Pastry/Pastries → Oscar Piastri. Teams: Vcarb/Vcarbs → Racing Bulls.

## Process note: adding a future round

The mechanical recipe once a new round has raced:

1. **Find the ratings episode.** One per round, weekend-inclusive (sprints fold in), on the YouTube channel and the acast feed within ~2–3 days of the race. Add its row to the [Rounds & episodes](#rounds--episodes) table.
2. **Pull the transcript** from podscripts.co by episode title. Missing or unusable → YouTube captions → episode audio. Two podscripts cautions (observed Aug 2026): the site has a transcription gap for this show — no 2026 ratings episodes before R6 Monaco (mid-June 2026), and the gap is per-episode, not just pre-R6: the R8 Austria (30 Jun) and R9 Britain (7 Jul) 2026 episodes are absent outright even though R6 Monaco and R7 Barcelona-Catalunya are present — and episode titles recur across seasons, so a plain slug like `australian-gp-driver-ratings` may resolve to an earlier season's episode (2025 holds that one, and the plain `austrian-gp-driver-ratings` and `british-gp-driver-ratings` slugs hold the 2025 episodes; 2024 episodes carry a `-f1-to-10` suffix). Always check the episode list's date column / on-page season before trusting any slug.
3. **Extract** by anchoring each driver block on its intro sentence and applying extraction rules 1–7. Track exactly three values per driver: Matt, Tommy, fan.
4. **Normalise names** to the Wikipedia canon via the alias catalogue; append any new manglings to [2026 aliases](#2026-aliases).
5. **Populate the fixed 22-row roster** (Wikipedia's season results tables define it), alphabetical by surname, blanks per the conventions. Drop novelty ratings.
6. **Log outliers.** Out-of-range or unresolvably garbled values: analyse around the timestamp, leave the cell blank, and hand to a human for audio verification (timestamp, transcript excerpt, analysis). Store the confirmed value as dictated; note it under [Confirmed out-of-range values](#confirmed-out-of-range-values) if genuinely out of range.
7. **Verify:** every non-blank value traces to a commitment phrase; exactly one fan value per rated driver; roster complete.
8. **Commit** the CSV named per the file-slug convention.
