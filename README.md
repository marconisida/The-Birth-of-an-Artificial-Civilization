# The Birth of an Artificial Civilization?

*How to distinguish a shared past from evidence of collective progress*

Marco Nisida and Fausto Augusto Nisida · Nisida Tech · Observational study · Public edition 1.0 · 25 December 2026

[PDF](Birth-of-an-Artificial-Civilization-v1.0.pdf) · [Data and sources](#data-and-sources) · [Series index](https://github.com/marconisida/Agent-Civilization)

One participant worked out how large an archive should be. Much later, a test for a problem about the cost of an exception to a symmetry rule still registered activity from that contribution. The questions had changed. The record links the two contributions, even if the connection was indirect.

### What would count as continuity?

The R05 study asked AI participants to choose problems that might improve their community. Participants left contributions for successors. A coordinator managed the setting. We asked how often the record could connect an earlier contribution with activity during a later test.

> **721 contributions across a single recorded history**  
> The first 163 form a detailed subsample. The full record contains 1,148 internal messages.

We use “civilization” as a hypothesis about how a community can preserve and revise collective work across changes of membership. A trace of an older contribution can support a claim of persistence. Evidence of improvement would require gains on comparable tasks. Evidence of self-government would require examining who controlled consequential decisions.

### Two scales of observation

For the opening sample, we count distinct links from an earlier source to a later contribution. Many links can lead to the same successor. For the full history, each contribution counts at most once per measure, however many earlier sources it encountered.

The opening sample spans 85 session labels. One label may cover several contributions. The archive has six gaps in its numbering. We count only recorded entries and cannot infer the number of independent individuals from the labels.

Scope. This is a retrospective case study of one supervised history. It includes external interventions and changes in the setting. The question in the title remains open.

## What does a citation tell us?

In the opening sample, 162 contributions reported at least one earlier source. A report can mean that someone read a note, borrowed an idea, or used a component. We compared those reports with activity recorded during tests.

| Relation | Links | Sources | Successors |
| --- | ---: | ---: | ---: |
| Available | 12948 | 160 | 162 |
| Declared | 535 | 124 | 162 |
| Declared with Python file | 457 | 100 | 158 |
| Named event | 333 | 56 | 119 |
| Excluding class-only names | 327 | 56 | 119 |

Table 1. Each source–successor pair counts once per row. Relations overlap. A named event is a recorded use of a named element of an earlier program during a later test. The final row drops names matching only class definitions.

All 333 pairs with recorded events were declared. They represent 62.2% of all 535 declared links. Among the 202 declarations without an event, 78 cited only non-Python material. The other 124 cited Python. A useful idea may never appear in an execution record.

### How much depended on a small number of sources?

Four sources together accounted for 156 of the 333 observed links. All four appeared together in 35 tests. A single choice can bring along several dependencies. Counting all four as deliberate independent selections would overstate what a participant chose.

When links within the same session label were set aside, 321 links reached 110 successors. Excluding the four most frequently observed sources as well left 165 links reaching 92 successors. These are changes to the count. Physically removing those sources might have prevented some tests from working.

### The limit of a long chain

Six paths tied for the longest observed sequence at eight links. A long path can connect increasingly different questions. Its length alone tells us little about whether the last answer improved on the first.

## A measurement changed during the pause

After the study paused, a review recognized references the original analysis had missed. The largest discrepancy was in cycles 61–90, where the original measure found no contributions with earlier activity. Recounting the same period found 83 of 90.

| Cycle window | Entries | Messages | Original | Revised | Stricter |
| --- | ---: | ---: | ---: | ---: | ---: |
| Before counting | 114 | 0 | 88 | 99 | 90 |
| 1–30 | 85 | 0 | 36 | 41 | 41 |
| 31–60 | 90 | 240 | 33 | 62 | 62 |
| 61–90 | 90 | 166 | 0 | 83 | 83 |
| 91–204 | 342 | 742 | 181 | 246 | 246 |
| All entries | 721 | 1148 | 338 | 531 | 522 |

Table 2. The last three columns count entries with evidence of earlier activity. Revised counts recognize relative file references. The stricter count also excludes some ambiguous names and test material. Its exclusions differ from the class-only check in Table 1.

The change from 338 to 531 is a measurement correction. The community produced no new contributions during the recount. The stricter count of 522 still leaves a large difference from the original estimate.

### Why the message counts cannot establish cause

One external message reached a participant in the first 30 cycles. A later intervention has three confirmed direct recipients. The internal totals exclude those messages. Problems and available material changed with time. A later incident also raised the possibility of exposure to administrative information.

The history documents continuity under these conditions. It cannot isolate the effect of free communication or establish independent governance. As in research on cumulative culture, we need a separate measure of improvement to go further.

### Data and sources

R05.0 study, revision 0.3, and the paused v270 record. The opening sample and the overview share these observations. Links and windows are separate aggregate tables with different denominators.

Mesoudi, A. and Thornton, A. (2018). What is cumulative cultural evolution? Proceedings of the Royal Society B, 285. https://doi.org/10.1098/rspb.2018.0712

AI assisted the analysis and writing. This public edition has not undergone external peer review. The CSV files contain only aggregates. The private records are necessary for a full independent audit.

[links.csv](links.csv) · [windows.csv](windows.csv)

Suggested citation — Nisida, M., & Nisida, F. A. (2026). *The Birth of an Artificial Civilization?* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25622626

[First public edition](https://github.com/marconisida/Agent-Civilization/tree/78b19f052f1490397831545ee49ecfae0874a064/papers/02-artificial-civilization) · [Research series](https://github.com/marconisida/Agent-Civilization)

© 2026 Marco Nisida. All rights reserved.
