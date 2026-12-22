# Polish stories in the app: plan

How the Polish stories get into the Stories app on GitHub Pages. **Nothing here is built yet.** The writing guide is `Polish_Guide.md`.

## The short version

- Polish becomes its own world in the app, beside Legend Lane, with its own native Polish voice.
- The files live **in this repo**, in a new `polish/` folder.
- The `Stories` repo needs one small set of changes before the first story goes live.
- No new screens. Tapping a word for its meaning is left for later.

## What the boys will see

Suggested settings; all but the `polish` key can change later.

| Setting | Value |
|---|---|
| World name | Po polsku |
| Tagline | Historie po polsku |
| Internal key (permanent) | `polish` |
| Colour | `raspberry` (no world uses it yet) |
| Icon | `slavic` (the app already has it) |
| Series | Sobotnia szkoła |

Polish stories show up in the world switcher, Library, Continue and "Surprise me". When "Surprise me" is set to All worlds it can offer a Polish story; choosing a world avoids that.

## Where the files live

```
polish/
  stories/      the stories
  narration/
    narrator.json         voice, language, speed
    pronunciations.json   respellings, such as Willow
```

**Why not a new repo?** Every other world has its own, and that would work with less app code. But these stories share the cast and canon kept here (Zosia, Smok, the school), and a separate repo would mean two copies drifting apart. It would also need its own checks and rebuild token.

Story filenames must be different from every other story's in every world, use plain letters (`smok-i-woda.md`, no ł or ó), and never change once published.

## Changes in the Stories repo

I tried a made-up Polish story in a throwaway copy of the app. It was picked up from `polish/stories` as its own world, its page was built and the narrator's dry run worked. These are the gaps:

| # | Problem found | Change | Where | Needed for story one? |
|---|---|---|---|---|
| 1 | The world doesn't exist | Add an entry with `storiesPath: "polish/stories"` | `content-sources.json` | Yes |
| 2 | Chapter headings must start with "Part", so "Część pierwsza" chapters are dropped and the strict check fails | Accept "Część" too | `scripts/world-data.mjs` | Yes |
| 3 | The narrator reads voice settings from the top of the repo, so Polish would get Legend Lane's voice and respellings | Add an optional `narrationPath` for each world | `narrator/narrate.mjs` | Yes |
| 4 | No speed or language setting | Add optional `speed` and `languageCode` to `narrator.json`, and include both in the audio cache key, or a new speed would replay the old audio | `narrator/narrate.mjs` | Yes |
| 5 | Polish letters are lost in web addresses ("szkoła" becomes `szko-a`) | Turn ł into l, ó into o and so on | `scripts/slugify.mjs` | Yes, because addresses should not change later |
| 6 | Every page is marked as English, so a browser may offer to translate it and screen readers use the wrong voice | Mark Polish stories as Polish | story page template | Worth doing now |
| 7 | Searching "lodka" won't find "łódka" | Ignore accents in search | `site/assets/js/selectors.mjs` | No |

Every new setting is optional. With none set, the English worlds must send exactly the same request as today, so nothing already recorded changes. Each change gets a test. The two existing series names have no accents, so change 5 leaves their addresses alone.

## Changes in this repo

1. Add the `polish/` folder and its narration settings.
2. Add a check for `polish` beside the Legend Lane one in `.github/workflows/build.yml`.
3. Pushing to `main` already rebuilds the site, so there is nothing to add there.
4. After story one works, turn the guide's checking steps into a skill. Doing it sooner would lock in untested rules.

## Finding the voice

You need your ElevenLabs account for this; I can't listen to voices.

1. In the ElevenLabs Voice Library, filter by **Polish**, then look for narration or storytelling voices.
2. Shortlist three. Names to try first: **Lilly** (described as a warm storyteller for children), **Luiza** (described as a native Polish narrator) and **Weronika** (a storyteller). These descriptions come from a [third-party listing](https://json2video.com/ai-voices/elevenlabs/languages/polish/), so check that each is still there and really is native.
3. Have each one read the test below.
4. **Mum picks two** for natural Polish. **The boys choose** between them.
5. Send me the voice ID.

Test text:

> Była sobota rano. Aleks i Feliks weszli do szkoły. Cicho! Co to było?
>
> A PSIK!
>
> Pod stołem ktoś siedział. Był brązowy i zielony. Miał długi ogon i żółtą czapkę.
>
> — Dzień dobry — powiedział cicho.
>
> — Smok! — krzyknęła Zosia. — Co ty tu robisz?
>
> Kotka Łiloł spojrzała na niego. A potem ziewnęła.

Listen for: the boys' names sounding right, *Łiloł* sounding like Willow, a proper sneeze, a real difference between the whisper and the shout, and ą, ę, ś, ć, sz and cz all clear.

**Speed.** Start at about 0.9 of normal and adjust by ear. If slowing it sounds odd, choose a naturally slower voice and get the pace from short sentences. Before building change 4, confirm in ElevenLabs' own documentation that the narrator's current model (`eleven_v4`) accepts a speed and a Polish language code. I couldn't confirm either; if it doesn't, the Polish world can use a different model without affecting the others.

## Order of work

| Step | Who | What |
|---|---|---|
| 1 | You and Mum | Check the word bank; agree the Saturday setting and the names above |
| 2 | You, Mum, the boys | Choose the voice |
| 3 | Claude | App changes 1 to 6 in the Stories repo, except that the new world (change 1) waits for step 6 |
| 4 | Claude, then Mum | Outline, draft and check story one |
| 5 | You | Record Part One, try it on the boys, then record it all and upload (your computer, your ElevenLabs key) |
| 6 | Claude | Publish the story here **first**, then switch on the `polish` world in Stories |

Steps 1 to 4 can overlap. The order in step 6 matters: if the app looks for `polish/stories` before it exists, the build stops for every world.

## Left for later

- Tapping a Polish word to hear or see its meaning.
- A picture word list before a story.
- Menus and buttons in Polish.
