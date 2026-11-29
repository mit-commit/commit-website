# data/lineage/ — research-lineage maps

Read by the "Lineage" popup on COMMIT papers (`assets/js/lineage_panel.js`,
which draws the map with `assets/js/lineage_view.js`; publications and home pages).
Generated offline; nothing on the site writes these files.

| file | contents |
|---|---|
| `index.json` | the lines (slug, title, paper counts) and the method note |
| `<slug>.json` | one line: the pre-laid-out map (`svg`), every paper (`nodes`), and the links (`par`, `kid`) |
| `papers.json` | for each COMMIT root paper (`bibtexKey`): the papers that build on it directly and how many more build on those |

Node ids: `root:<bibtexKey>` for COMMIT papers, a Semantic Scholar paper id for
traced papers, `site:<hash>` for recorded citers Semantic Scholar could not identify
(the first 12 hex digits of the MD5 of the title reduced to lower-case letters and digits).

**Consistency with data/citations/.** Generation 1 is exactly the site's
citation classification: a paper is linked to a COMMIT paper if and only if the
Citations panel records it as *extends*, *uses-tool* or *adopts-idea*
(primary or secondary label). Later generations were traced through Semantic
Scholar and admitted only with a quoted sentence showing the dependence and that
it carries the line's idea; where such a paper also cites a COMMIT paper
directly, the site's classification decides. After a citation refresh, bring
generation 1 back in step with `curate/lineage/` in the pipeline repository
(mit-commit/nextgen): `step1_additions.py` lists the citing works newly labelled
as building on a line's COMMIT papers and `lineage_refresh.py` adds them to the
maps; papers already there keep their place within their lane, their link type
and their evidence. Run again afterwards, `step1_additions.py` is the check: it
must list nothing but the held-out records. `curate/lineage/run_update.sh` runs
the steps and the checks in order, among them `tests/lineage/lineage_test.py`,
which drives this popup in a browser and checks a hover and a click of every
paper of every map against these files and against the previous maps.
`index.json` records `citations_commit`, the site commit the maps are in step with.

Lines so far (17): Halide; PetaBricks and OpenTuner; superword-level parallelism (SLP); Raw; SUIF; DynamoRIO and Program Shepherding; Meta Optimization; StreamIt; TACO and Finch; DMTCP; bitwidth analysis; GraphIt; Kendo and Aikido; ClearView; Tiramisu; distributed-memory compilation; programmable microfluidics (kept separate from all other lines). COMMIT papers that appear inside a map are drawn in the COMMIT lane. Each COMMIT paper gets one Lineage link, to its home line. Generated 2026-10-12.

Generation 1 updated 2026-11-27 after the citation refresh (`generation1` in each
file): 242 papers added across 14 lines, 36 existing papers linked to a further
COMMIT paper, 16 links between COMMIT papers, and 4 papers of a later generation
moved to generation 1 because the site now labels them as building on a COMMIT
paper directly. The papers added then have not been traced, so nothing is
recorded as building on them yet; generations 2 and later are as traced on
2026-10-12. Four records labelled as building on Halide are held out of the map
because they are not papers (three proceedings volumes and a repository landing
page). The DMTCP map's time axis was extended to 2026.

Updated 2026-11-28. Added: 8 papers in the StreamIt and Raw lines and 5 further
links for papers already there (citing works of six COMMIT papers that the
November refresh had classified but not yet published). Corrected
(`curate/lineage/fix_maps.py`; every change is listed in the pipeline's
`map-fixes.json` for that run): 63 entries that duplicated another entry for
the same paper were merged (61 in PetaBricks and OpenTuner, where the first maps
held 60 papers twice, one each in TACO/Finch and DMTCP); one entry was dropped
with its citation record (an unnamed repository copy of a paper the DynamoRIO
map already holds); three titles were corrected (repository cover-page text, and
two entries titled "Untitled"); one broken character in an evidence quote was
repaired. No paper was moved. The four records held out on 2026-11-27 are no
longer in the citation data, so nothing is held out now.

Updated 2026-11-29. Added: 8 entries in five lines (PetaBricks and OpenTuner 1,
Raw 1, SUIF 1, DynamoRIO 4, StreamIt 1; one paper is in both the Raw and the
StreamIt map) and one link between two COMMIT papers in DynamoRIO. These citing
works were already in the citation lists; they were judged, or judged again,
from their full text on 2026-11-29 and are now labelled as building on a COMMIT
paper. One entry was dropped from the SUIF map with its citation record: a
second copy of a Stanford dissertation the map already holds, listed under its
cover-page text. No paper was moved.

Updated a second time on 2026-11-29. Added: 4 entries (Halide 2, Raw 1, StreamIt
1), 4 further links for papers already in the Raw and StreamIt maps, and one
link between two COMMIT papers in StreamIt. They are citing works of Halide
PLDI 2013, Raw MICRO 2002 and StreamIt CC 2002 that were listed without a label
and are now labelled, from their full text, as building on the paper. No paper
was moved.
