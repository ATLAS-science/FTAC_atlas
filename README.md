# FTAC Authors Atlas

**Open the atlas: https://atlas-science.github.io/FTAC_atlas/**

A map of the people of **FTAC, the Workshop on FPGA Technologies for Adaptive Computing**: a workshop on FPGAs: chips whose circuit can be changed after they are made, so that one chip can become a special computer for each task.

- Every circle is a person who wrote a paper or gave a talk at FTAC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's FTAC papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

FTAC has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). The second workshop met in 2024 with ICS in Kyoto. Where and when the first one met is not known yet.

| Host | Conference | Years |
|---|---|---|
| ICS | ACM International Conference on Supercomputing | 2024 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the FTAC galaxy
lies partly inside the galaxy of ICS, as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from the programme of the workshop. Its proceedings were given only to the participants.
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the first workshop.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
