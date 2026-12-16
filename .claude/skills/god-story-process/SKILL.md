---
name: god-story-process
description: Use when asked to write, plan, outline, draft or continue a Staff Room Gods story (the twins Alex and Felix; a god or legend joining their school as new staff, or, in the creatures series, a mythical creature turning up at the school). Also use for "next story", "another one", or picking a god or creature. Orchestrates the whole pipeline from choosing the god or creature to filing the finished story, and calls story-consistency-check, listener-review and audio-narration-prep. Do not use for unrelated creative writing.
---

# Staff Room Gods: story writing process

You are writing the next story in a series of stories for Alex and Felix (twins, 5, Year 1). This skill sequences the work. The craft rules live in `docs/Story_Guide.md` and the family facts in `docs/Story_Bible.md`; do not restate them from memory.

**The current series, "The Staff Room Creatures", is about mythical creatures**, in the same school, with the staff gods as cameos. The steps below are the same; lines marked "Creature story" say what differs. The method is the Guide's "The creatures series". A god story is still fine if the user asks for one.

## 0. Read first, every time

1. `docs/Story_Bible.md`: cast, standing rules, staff roster, creature roster, running threads, "What is waiting next". It changes between sessions (cast changes especially), so read it fresh.
2. `docs/Story_Archive.md`: the "What to watch for" list at the top, and the last three entries (especially their hooks).
3. `docs/God_Tracker.md`: who is next, who has been covered (gods and creatures), and the "To decide" list for the creatures series.
4. `docs/Story_Guide.md`: the 17-part recipe, voice, affirmations, fairness, and "The creatures series".

If the user has just given a cast instruction ("take out the cousins", "bring back Maya"), that overrides the Bible. Say so, and update the Bible's cast section when the story is filed.

## 1. Choose the god or creature

- Default: the god or creature promised by the previous story's hook (see the last Archive entry and the tracker's "Next up"). Work out who the clue points to before naming them. The first creature story has no default: offer three from the tracker's candidates, not a Norse one (Mister Loki's sea serpent is kept for later).
- If the user names a god, creature or tradition, use that. If they say "surprise me", pick a tradition not yet covered, from the tracker's ideas list (gods) or candidates (creatures).
- Apply the three tests: memorable look, story with one clear heart, and a modern school job that gives the game away (write the badge: "Title, School Job").
- **Creature story:** the tests are a memorable look, a tale with a clear heart or a rule a child can say, and a place in the school that gives the game away. Decide how it arrives (new pupil, class pet, lodger, something in the pond, visitor at the gate); a badge only if it is funny. For a generic kind (a troll, a pixie), give this one a name, one want and one borrowed folk tale. Check the tracker's "Already used" list for near-repeats.
- Sensitivity check: no child sacrifice, torture or graphic death; gods from living religions are warm, wise and respected; no romance. If the myth has a dark part, choose a gentler episode or soften it. If the god cannot be made suitable, say so and offer alternatives (Moloch was declined this way).
- **Creature story:** soften or avoid death omens, drowners, stolen children and blood (the tracker's "Handle with care"); creatures from living traditions get the same care as gods. Use the original folklore only, never a modern book's, film's or show's version, and confirm the creature is folklore and not a living author's invention.
- Pick the feeling first: one affirmation or lesson not used in the last five stories (check the tracker's "Feeling" and "Main attribute" columns), ideally drawn from something the real twins have been through. Then pick one real myth or folk tale to be the engine.
- Pick the story shape: the 17-part recipe for about half the stories, otherwise a variant from the Guide's "Story shapes" (late reveal, one visual gag and one feeling, one twin's point of view, the listener knows more, a return story). Willow's third-person story is used up (story 39); do not repeat it.
- Research the real myth or folklore on the web before settling the engine. Report what is in the original tales, what suits five-year-olds, and what must be softened or dropped. Do not rely on the tracker's "from memory" notes.

### Planning-only sessions

If the user asks to plan or explore rather than write ("don't outline yet"), follow the Guide's "Planning a story with the family": two or three distinct concepts, each with persona notes and a cross-review, then a recommendation, then wait for a choice. Before settling any beat built on the real twins or the real Willow, ask the family what really happens (the Bible's Willow entry has her known habits). Say plainly if the user's starting idea would work better somewhere else.

## 2. Outline

Write the outline one line per part, using the recipe or the chosen variant from the Guide. Give parts headings that intrigue rather than label the beat. Include:
- The badge and the school job.
- The myth the explainer (Maya) tells, in two sentences.
- **Creature story,** in place of those two: how the creature arrives and where it lives at school; its rule, in words a child can say, and the part where a child says it; the old tale Maya tells, and the creature's own side if the tale ends badly for it; which one or two staff gods cameo; and why no god on the staff can fix the problem in one line (use the Bible's standing reason if one is recorded; the first creature story has to settle it).
- The school problem that echoes it, the escalating peril, and the Willow moment.
- The twin split: which big moments go to Alex, to Felix, and which they do together. Swap who leads from the last story.
- Where the affirmation lands, in the god's mouth, late (creature story: a staff god, the creature or a child).
- The hook: a strange sign of the next god or creature, unnamed, then "Monday". Write a fresh lead-in sentence to "Monday" (not "Alex and Felix looked at each other").
- A tension tag for every part (mystery, problem to solve, physical jeopardy, social and emotional), with no two the same back to back, the biggest beat near the climax, a quiet "catching your breath" beat after the scariest moment, and a quiet part before the hook.
- The plant list: every late fix, joke or twist with the part that seeds it and the part that pays it off (the school problem itself is planted by Part Three). Include the learning beat if the children do something new (fail, wobble, work).

Run `listener-review` on the outline (twin fairness, five-year-old, sensitivity) before drafting. If the user is away or has asked for a straight run, carry on and note any assumptions at the top of your reply.

## 3. Draft

- A creature story aims for about 45 minutes or more read aloud (about 7,500 words and up at the narrator's 160 to 170 words a minute). That is a floor, not a cap: a story takes the space it needs, so never cut a laugh, a payoff or a quiet moment to hit a number, in about 20 to 24 parts. (A god story: at least about 4,000 words, up to about 6,000, usually 16 to 18 parts.) Short parts, each with a `## Part N. Title` heading. Child "we" narrator, deadpan kid logic, a few "That's when" turns, short paragraphs, lots of dialogue, Year 2 to 3 vocabulary.
- Write in stages for a long story: outline, then sections, then one full read-through.
- Keep normal spelling in the text (Quetzalcoatl, Väinämöinen). Pronunciation fixes go in `narration/pronunciations.json`, not the story.
- No notes page, no questions for the children, no moral box. Nothing after "The End."

## 4. Check

1. Run `story-consistency-check` on the draft. Fix every real issue.
2. Run the review loop with `listener-review` (the user's standing workflow): persona review, read and assess, fix; persona review again on the revised text, read and assess, fix; then the adversarial pass, read and assess, fix. Re-read the whole story before each round, because fixes create new slips (story 39's Maya fix produced two "said Mrs Brigid" lines in a row). Cross-review the notes before editing; where two lenses flag the same passage, make one edit that serves both. Not everything flagged needs fixing, and a round that finds nothing real is a fine result: say so.
3. Count words against the target for the series (creature stories about 7,500 and up, with no cap; god stories 4,000 to 6,000) and work out the minutes at 160 to 170 words a minute. Count parts too (a guide, not a rule).
4. Read the Guide's 'Tension, stakes and peril', 'Plant and pay off' and 'Common problems to catch before filing' sections against the draft, one item at a time.

## 5. File it

1. Save to `stories/<kebab-title>.md` with this front matter (copy an existing story for the exact shape):
   ```yaml
   ---
   title: "..."
   description: "One sentence for the story card."
   series: "The Staff Room Gods"      # creature story: see below
   seriesOrder: <last in that series + 1>
   tags: ["mythology", "<tradition>", "<theme>"]
   gods: ["<God> (<Tradition>)"]
   lore: <god-slug>
   characters: ["Alex", "Felix", "Willow", "Maya", ...]
   icon: <tradition icon>
   publishDate: <today, YYYY-MM-DD>
   draft: false
   ---
   ```
   `icon` takes a tradition name (greek, norse, roman, andean ... the list is in `../Stories/scripts/icons.test.mjs`) or one of the original five (sun, boat, berry, shell, cloud) when the tradition has no icon yet (Irish had none at story 39, so it used `sun`).
   Add `lore/<god-slug>.md` too (copy `lore/janus.md` for the shape: title, tradition, summary, stories, link, and two short factual paragraphs).
   **Creature story:** the creature gets a `lore/<creature-slug>.md` in the same shape. It goes in `series: "The Staff Room Creatures"` with `seriesOrder` counted within that series (first story 1) and `creatures` in the tags. Never change `series` on an existing story. The app does not read `gods:`, so list the creature there (`"<Creature> (<Tradition>)"`) plus any cameo gods unless the user chooses otherwise.
2. Run `node ../Stories/scripts/validate-world-data.mjs --strict --world legend-lane` (needs the Stories repo checked out beside this one). Check the front matter by eye against a recent story too. If it fails, check whether the warnings mention the new story; at story 39 it failed on 37 older lore-link warnings unrelated to the new file (see the tracker's to-do list).
3. Append an entry to `docs/Story_Archive.md` (same shape as the others: file, god, badge, cast, length, summary, closing scene, hook) plus one honest line on what to watch for next time. Update the "What to watch for" list if a new pattern showed up.
4. Update `docs/God_Tracker.md`: add the god to the covered table, set "Next up" from the new hook, move any used idea out of "Ideas not yet used". A creature goes in the creatures table under "Next series", comes off the candidates list, and is added to "Already used".
5. Update `docs/Story_Bible.md`: add the staff roster row (or the creature roster row) and any new running threads or changed cast rules. Record anything the story settled from "What is waiting next" (the standing reason the gods can't fix it, why creatures turn up).
6. If the user wants audio, hand off to `audio-narration-prep`.

## 6. Reply

Give the user the story (in chat if they asked for that, otherwise say where the file is), then one or two lines: which god or creature, which hook comes next, and anything you softened or assumed. Do not recap the process.

## Anti-patterns

- Drafting before the outline has passed the twin-fairness check.
- Making one twin the hero and the other the helper for a whole story.
- Naming the next god or creature in the hook.
- Using a modern book's, film's or show's version of a creature instead of the folklore.
- A creature with a look but no tale and no rule.
- A cameo god fixing the creature's problem, or a crowd of gods when one or two would do.
- A speech that explains the moral for more than a few lines, or any questions to the reader.
- Reusing the same set-piece (a tower about to fall, a small child in peril, a staff meeting that goes wrong) when the last two stories used it.
- Adding Elfine and Marion without being asked.
- Putting the twins' parents in a story, even offstage.
- Inventing a real-life detail about the twins or Willow when you could ask.
