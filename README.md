# SpeakTest

A one-hour English test you can take on a phone. It records the spoken parts, scores the objective parts by itself, and exports everything in one file for marking.

Plain HTML, CSS and JavaScript. No build step, no server, no accounts.

## Take the test

Open the page, allow the microphone, and work through the sections in order. One re-record is allowed per spoken prompt. Progress saves after every item, so the page can be closed and reopened.

- **Baseline test**: take it first. It sets the starting score.
- **Final test**: same shape and the same rubric, different prompts, so the two can be compared.

## Sections

Spoken: warm-up, read aloud, picture description, listen-and-retell, two 60-second answers with no preparation, two monologues, interview round, presentation round, grammar quick-fire, free talk.

Written and objective: grammar and usage, vocabulary (word choice and workplace phrases), a reading passage with questions, error spotting, two short written answers, a two-line workplace reply.

## Where the data lives

Recordings and typed answers go into this browser's IndexedDB. Nothing is uploaded anywhere. Deleting site data deletes the recordings, so export when a test is finished.

The optional live transcript is off by default. When it is on, the browser's own speech service transcribes while you speak, which sends that audio to the browser maker. Leave it off to keep everything on the device.

## Export

The export button on the last screen builds a single `.zip`:

```
manifest.json        every item, its measure tags, durations, pauses, answers, objective score
scores.md            a printable scoring sheet with a blank 1-5 rubric and a baseline/final comparison table
audio/<section>/     one file per take, named <item>-take1.webm
```

## Measure tags

Each item is tagged with the dimensions it feeds: `grammar_accuracy`, `fluency_pace`, `vocabulary_range`, `pronunciation_clarity`, `confidence_hesitation`, `structure_organisation`, `written_accuracy`, `comprehension`. Every dimension is carried by more than one item, so a single answer cannot decide a score.

## Files

- `index.html` - the whole app: markup, styles and scripts inlined, so it runs from a single file with no build step
- `README.md` - this file

Open `index.html` directly, or use the GitHub Pages link.
