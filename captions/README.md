# Captions — scaffolding (structure + format, no caption content yet)

**Status:** Scaffolding only. No real caption file exists for any stream yet.
Test streams (Mux, Sintel, Tears of Steel) carry no caption tracks — that is
acceptable for testing only, and the player says so
("This stream doesn't include captions."). No real stream ships without
captions (CVAA); see the OTT compliance report
(`~/workspace/research_notes/ott-compliance-2026-12-06/report.md`, findings
O7 and §5 item 5).

## What lives here

| File | Purpose |
|---|---|
| `TEMPLATE.en.vtt` | The WebVTT format every caption file follows. Template cues only — replace all of them with the program's actual spoken lines. Never ship this file as-is for a real program. |
| `registry.json` | Maps a program title to its caption file. Empty today. Adding a caption file is a data change: drop the `.vtt` here, add one line to the registry, deploy. No code change. |
| `README.md` | This file. |

## Format rules (WebVTT)

- One file per program, per language. English first: `<slug>.en.vtt`.
- File starts with `WEBVTT` on its own line, then a blank line.
- Each cue: start and end timestamps (`MM:SS.mmm --> MM:SS.mmm`), then one
  or two lines of text, then a blank line. No cue longer than ~42 characters
  per line, no cue longer than ~7 seconds, no overlapping cues.
- Speaker changes get a new cue. Sound cues that matter to the story use
  brackets, e.g. `[door closes]` — sparingly, only when the sound carries
  meaning a viewer who cannot hear would otherwise miss.
- No invented dialogue. Every cue transcribes what is actually spoken (or
  the meaningful sound actually heard) in that program. If a program has no
  dialogue in a stretch, that stretch has no cue — do not fill silence.
- Filenames are slugs of the program title, lowercase, hyphens, no spaces:
  `the-long-signal.en.vtt`, `orbit-kitchen-cook-off.en.vtt`.

## How the player uses these files

`index.html` holds a `CAPTION_FILES` registry (same shape as
`registry.json`). When a viewer opens a program, the player checks the
registry: if a caption file is listed for that title, it attaches
`<track kind="captions" srclang="en" label="English" src="captions/...">`
to the video element and the CC button toggles it. If no file is listed,
no track is attached, the CC button reports "This stream doesn't include
captions.", and the status line never claims captions exist.

## Adding captions for a real program (checklist)

1. Transcribe the program's actual audio (human transcription; do not
   generate dialogue the program does not contain).
2. Write the `.vtt` following `TEMPLATE.en.vtt`, keeping cues in sync with
   the program's timeline.
3. Add the file here and one line to `registry.json` (and the matching line
   in the page's `CAPTION_FILES` — the two must agree).
4. Play the program with CC on and check: cues appear at the right times,
   no cue is cut off, no placeholder text remains.
5. Deploy. The program's detail popup and the accessibility section already
   state that videos carry captions where a caption file is available.

## Spanish captions

The 24/7 enhancement pass planned live translated captions (EN/ES) for the
merged app, host-typed only until a speech-to-text provider exists. The
same rule applies here: a `.es.vtt` file is a human translation of the
English cues, never machine output presented as verified. Naming:
`<slug>.es.vtt`, `srclang="es"`, `label="Español"`.
