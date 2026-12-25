# Book template

A starting point for writing a sourced, non-fiction book with the help of AI, and for publishing it as PDF, EPUB and plain text.

It gives you:

- **A method.** Idea, plan, small investigations, tasks, done. [`AGENTS.md`](AGENTS.md) tells an AI agent how to work in it, and when to stop and ask.
- **Trust rules.** AI output is a lead, not a source. Every cited work has to be found, every quotation seen, and every claim gets a Note that says how far to trust it.
- **A lint for prose.** It checks your own word lists and limits, the Notes, the citations and the names. The rules are data, in [`rules.yaml`](editorial/rules.yaml).
- **A build.** Markdown in; a 6 × 9 inch print PDF with cover and endpapers, an EPUB with pop-up Notes, HTML and text out.
- **Releases with a sign-off.** GitHub publishes an edition only after you approve it, and only if it matches the proof you approved.

It came out of [*The Book of the Million*](https://github.com/Israel-Laguan/marco-polo-reimagined), a retelling of Marco Polo in three volumes. Look there to see it in use.

## Start a book

Choose **Use this template** on GitHub, then follow [`SETUP.md`](SETUP.md). It takes you from the new repository to the first page.

To try it first (Python 3.11 or later):

```sh
pip install pyyaml pillow pytest
make lint
make test
```

`tools/build/build.sh vol1` builds the PDF. It needs Pandoc and LaTeX: see the [build notes](tools/build/README.md).

## What is where

| Folder | What it holds |
|---|---|
| [`manuscript/`](manuscript/) | The book: chapters, `edition.json`, the bibliography, the images. It starts with two example files |
| [`editorial/`](editorial/) | The [voice guide](editorial/VOICE-GUIDE.md), the [lint rules](editorial/rules.yaml), the [planning board](editorial/plans/README.md), [publishing](editorial/PUBLISHING.md) |
| [`research/`](research/) | Source texts, checked facts and names, raw AI research and [its rules](research/investigations/README.md) |
| [`materials/`](materials/README.md) | What the maps, timelines, diagrams and illustrations are made from; notes on the cast and the story |
| [`tools/`](tools/) | The engine. Your own checks and scripts go in [`tools/local/`](tools/local/README.md) |
| [`tests/`](tests/) | Tests of the engine, on a tiny sample book |

## Limits

- The words "Chapter", "Notes" and "Volume" and the grammar report are British English. Another language means changing the build.
- Chapters are numbered by volume, in Roman numerals, even in a book of one volume.
- Updates to this template don't reach a book already made from it. Copy the engine over by hand: `tools/` except `tools/local/`, `tests/` except `tests/local/`, `scripts/`, `docker/` and `.github/`.

## Licence

The template is under the [Apache 2.0 licence](LICENSE). The text of your book is yours: choose its licence in [`edition.json`](manuscript/edition.json) and [`copyright.md`](manuscript/copyright.md).
