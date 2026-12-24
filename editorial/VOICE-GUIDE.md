# Voice guide

How this book sounds, and how it shows its evidence. Parts in _italics_ are for you to fill in. Write one model chapter first, then describe what works in it.

**Model chapter:** _none yet_

## Core voice

_Who is speaking, and to whom? Two or three sentences. Then name what this narrator notices that another would miss._

Tell the book in two layers. The narrative carries the story and what a listener needs. The Notes hold the evidence and the arguments, for a reader who stops to look closer.

Read the source, then write the scene in your own sentences. Turn lists into actions with a few memorable objects. Attribute a figure when its scale is doubtful. Invent no speech, events or private thoughts.

## Rules the lint checks

The word lists and limits are in [`rules.yaml`](rules.yaml). Say here why each one exists, so that nobody has to guess later.

| Rule | Why |
|---|---|
| _filler phrases: none_ | _they announce the text instead of being it_ |
| _asides: 80 words, 4 per chapter_ | _a longer one belongs in a Note_ |

## Openers and transitions

- Open on a person, a thing, a place or an action, not on a summary of the last chapter.
- Two paragraphs in a row don't open the same way.
- Read the next chapter's opening before you write an ending. End where the reader has a reason to turn the page.

## Names

One form for each person and place, used throughout. If readers know another form, give it once in brackets at the first mention in a chapter. Places are in [`gazetteer.csv`](../research/gazetteer.csv), people in [`characters.yaml`](../research/registry/characters.yaml).

## Notes

Put `[n]` right after the name, figure or claim it covers. Number the anchors in reading order; each has one Note under `## Notes`. A paragraph that makes several claims has several anchors.

Each Note opens with one verdict and says in two or three sentences what the evidence is.

| Mark | Meaning |
|---|---|
| ✓ | corroborated by an independent source |
| ~ | plausible, but a detail, date or name is uncertain |
| ✗ | probably wrong or exaggerated |
| ◇ | legend or hearsay, kept as the source tells it |
| ? | contested among scholars |

Type the plain characters, not emoji. Write approximations as "about", never `~60`.

## Citations

*Chicago Manual of Style*, 18th edition, author and date, inside the Notes only.

| What | Write | Prints as |
|---|---|---|
| A work | `[@smith2010harbour]` | (Smith 2010) |
| A work named in the sentence | `Smith [-@smith2010harbour] argues…` | Smith (2010) argues… |
| A place in a work | `[@smith2010harbour, ch. 3]` | (Smith 2010, chap. 3) |

Keys are `authorYEARword` and live in [`bibliography.bib`](../manuscript/bibliography.bib). Give no page number that you haven't seen. A work cited on almost every page can have a short form: add `shorthand = {XX}` to its entry and explain it in `manuscript/abbreviations.md`.

## What to avoid

- The source's sentences with modern spelling: that is copying, however lightly edited.
- Long arguments in the middle of a scene.
- Phrases that talk about the text ("In this chapter we will explore…").
- _Your own list grows here._

## Checklist for a chapter

1. Read the chapter's task file and the sources it names.
2. Write scene by scene. Anchor each claim.
3. Write the Notes from sources you have opened.
4. Read it aloud. Read its ending against the next opening.
5. Run the lint, look at every warning, then give it to a person to read.
