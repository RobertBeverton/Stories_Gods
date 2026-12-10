# Finale merge plan: stories 40 to 47 become one story in eight chapters

**Status: proposal, nothing changed yet.** Written after the user asked for one big story in 7 to 8 longer chapters, longer sentences, and harder words explained in the story. Reviews in `docs/reviews/` are the evidence base; part numbers below are the current ones, written [CH.PART].

## 1. What the app and narrator already do (checked in ../Stories)

- **One file works.** `narrator/narrate.mjs` splits a story into chunks of up to 9,000 characters and chains them with ElevenLabs `previous_request_ids`, so a long story is stitched for us. Level-2 headings (`## Chapter ...`) become the `parts` list (title and start time), which the app shows as chapter navigation.
- **Costs of one file:** about 41,000 words is roughly 4 hours of audio in one mp3 (large for offline save on a phone). The chunk cache key includes the previous chunk's request id, so a fix to early text re-generates everything after it. Edit all the text first, narrate once.
- **A chapter a day needs no extra files.** The family plays chapter N from the chapters list on day N (Monday is chapter 1, and so on); the app resumes where the audio stopped. Separate files would only be needed if the app itself had to hide later chapters until their day, which it cannot do inside one file (`publishDate` belongs to the whole story). (Correction: my first reply wrongly said eight files were needed.)
- **Measured pace: about 153 words a minute** (four narrated stories: 4,385 words = 28.1 min; 5,877 = 38.5; 5,724 = 37.8; 6,006 = 38.8). So the current finale chapters (3,923 to 4,851 words) are about 26 to 32 minutes each, not 20. "Normal 25 to 30 minutes" is about 3,800 to 4,600 words; the older long stories are 37 to 39 minutes.
- **Deleting the eight old files** is allowed (user, this session; CLAUDE.md's rule is overridden for this merge only). Nothing is deleted until the merged story passes every check. Then: remove the files, point `lore/*.md` story links at the new slug (validator is strict about dangling lore links), and update the Archive, Tracker and Bible.

## 2. Chapter map: one chapter per current story, boundaries moved to cliffhangers

The eight stories already fall in the right order and each already ends on a turn, so I propose 1 to 1, not a re-cut. The "Monday" hooks and "The End." come out of chapters 1 to 7; the last chapter keeps the ending story 47 has now (locking up and goodnight, per the ground-truth table); I have not re-read it to check whether it carries a Monday line, so that stays to confirm.

| Ch | From | Ends on (cliffhanger, not a hook) | Words now | Target |
|---|---|---|---|---|
| 1 | 40 Moon on the Roof | puddle shows Hel's back turned, the pup ready to creep [40.16] | 4,141 | 5,000 |
| 2 | 41 Mister Wolf | ribbon dropped, hall door opens [41.13] | 4,067 | 5,200 |
| 3 | 42 Hill of Strangers | "At last." at Hel's door [42.14] | 3,960 | 5,300 |
| 4 | 43 Quiet House | silver line at the door, Willow sits in front [43.11] | 3,923 | 5,200 |
| 5 | 44 Ribbon and the Wolf | Maya's note, Hel's P.S. [44.14] | 4,142 | 5,300 |
| 6 | 45 Hel Goes to School | "YES. THE MOON SAYS YES." on the hill [45.13] | 4,198 | 5,300 |
| 7 | 46 Same Game Again | the Record read out [46.17] | 4,851 | 5,300 |
| 8 | 47 Last Day of Term | goodnight, term over [47.14] | 4,753 | 5,300 |

Total is 34,035 words now (an earlier draft of this file said 36,000; that was a miscount). The "Target" column above is a placeholder: the real target depends on the minutes per chapter the user wants (about 4,300 words = 28 min, 5,300 = 35 min, 5,800 = 38 min). Each chapter also loses its "Last time..." recap (roughly 100 to 250 words each).

**Why 8 and not 7 chapters:** the clean cliffhangers fall at the existing story ends (cumulative 4,141 / 8,208 / 12,168 / 16,091 / 20,233 / 24,431 / 29,282 / 34,035). Seven chapters would need either one chapter of about 8,000 words (over the 6,000 cap) or cuts through the middle of a story at weaker moments (the strongest mid-story ones are the swap at 41.8 and the empty chair at 42.4). Eight chapters means chapter 7 is Sunday and chapter 8 is the second Monday.

**Decided with the user:** 8 chapters, chapter 8 is the second Monday; 35 to 40 minutes per chapter as a guideline, not a rule (about 5,300 to 6,100 words, so the "Target" column is now about 5,500 each, about 44,000 in all). The chapter-per-day idea was only an illustration: the family may play three chapters in one day, one the next, then two. So each chapter must stand on its own at a cold start (a gap of days) and still not feel repetitive when played straight after the one before. Rule: no "Last time..." recap line; instead the opening scene re-establishes where we are, what the problem is and who is where in one or two natural sentences of story, which reads as scene-setting to someone who has just heard the previous chapter. Drafts live in `docs/drafts/` (not `stories/`) until the whole story passes every check.

## 3. Where the extra words go (all from gaps the reviews found, not new plot)

- **Ch 1 to 2:** more of the school staff reacting before the swap, so the first two chapters are not only the twins and the class. Willow in the playground with more room.
- **Ch 3:** the gods' side is where the world is strangest; space for the twins to be small in a hall of giants and for Frigg and Bragi to be people, not roles.
- **Ch 4 to 5:** the thinnest chapters. Hel's house gets quieter, longer scenes; the Thing and the Ladle get more of the gods' argument, so Alex and Felix's questions land harder.
- **Ch 6:** the unshown Thursday (Willow crossing at night) and the school's staff working on the problem.
- **Ch 7 to 8:** small. Show Willow's crossing home [46.14], and a little more of the party.
- No new characters or canon. Elfine and Marion stay as the single cameo in ch 8.

## 4. "What does that mean?" device and misunderstanding gags

**Rules (revised after the user's note: the boys know a lot of words, and the story must not keep making fun of them):**
- Harder words are mostly explained in the flow: by the situation, by an adult, or because someone else (Kenji, Ollie, Dot, a god) asks "what does that mean?". The twins are as often the ones explaining.
- A twin misunderstanding is a mishearing or a wrong guess from context, never "he doesn't know the word". It happens once, at most twice, in the whole story, so it is not a running gag. One twin may be right while the other is wrong.
- The gag is only about a word, never the swap rules (R1 to R13 in `arc-ground-truth.md` stay exact).
- The right meaning is said once, plainly, and the funny problem is small and fixed in the same scene.
- Keep long sentences (the user wants the voice model to show off); the words are the stretch, the story stays Year 2 to 3.

**Candidates for the one or two real misunderstandings (pick at most two):**

| Where | Word | Mishearing or context slip | Funny problem (sketch) |
|---|---|---|---|
| ch 5 [44.7] | oath | Felix half-hears "oat" because Ganglöt's porridge was last chapter | he tells Fenris that Tyr "promised him porridge", and Alex, who knew, has to untangle it |
| ch 7 [46.16] | keeper | one twin takes "keeper" as goalkeeper from context (Tyr: "I'll keep this end") | stands in goal until the other says the door means a different kind of keeping |
| ch 1 [40.8] | sealed Record | Dot, not a twin, takes "sealed" as the animal | cut if the oath one is kept; avoids a second twin gag |

Other new words (ancient, treaty, willing, and so on) are explained in the flow with no joke. These are sketches for approval, not drafted text.

## 5. Process once the map is approved

1. Build one manuscript with eight `## Chapter N. Title` headings and the existing part texts kept as scenes (parts become scene breaks, so `parts` lists chapters only). One file: `stories/<new-slug>.md`; the old eight stay until the end.
2. Per chapter: strip recap and Monday ending; add the cliffhanger; expand to target with the scenes above; lengthen sentences; add the vocabulary beats.
3. Re-run the mechanical scripts, then consistency (the Phase 3 method), then listener-review, then two cold-agent passes on the merged text. Re-key every evidence quote to chapter and scene.
4. Update Archive, Tracker, Bible (one entry for 40 to 47), lore links, then delete the old eight, then validate: `node ../Stories/scripts/validate-world-data.mjs --strict --world legend-lane`.
5. Narrate (dry run first) only after all text edits are done.
