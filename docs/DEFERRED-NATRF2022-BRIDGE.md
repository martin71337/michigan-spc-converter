# DEFERRED — the NAD 83(2011) ⇄ NATRF2022 transformation MUST BE COMPLETED IN A FUTURE BUILD

**Status: DEFERRED on 2026-08-29, by the owner's decision, on measured
evidence. This is unfinished, scheduled work — not abandoned scope.**
Authority: DESIGN.md **#62**; the measurements:
`review/nsrs-h3-recon/EXPERIMENT-FRAME-COMPOSITION.md` (as corrected),
`review/nsrs-h3-recon/ifdm/`, `review/nsrs-h1-anchors/P05-PROBE.md`.

> **UPDATE 2026-12-23: NGS has now published transformation grids, in beta.**
> The beta NCAT page, `https://beta.ngs.noaa.gov/NCAT/`, offers "Download
> Nadcon6 Grids" (`Nadcon6.zip`) under Downloads. Its listing includes grids
> from NAD 83(2011) epoch 2010.00 to NATRF2022 epoch 2020.00, for example
> `nad83_2011.natrf2022_2020.conus.lats.trn.20260731.le.b` (dated
> 2026-07-31). The monthly tripwire never looked there, so its December 1
> "quiet" was wrong on this point. The grids have not been tested against
> the frozen NCAT anchors, and whether to build on beta grids is the owner's
> decision, not yet made. Reasons 1 and 3 below are the record as measured in
> August, not the present state.

## What is deferred

Converting coordinates BETWEEN the two frames — NAD 83(2011) jobs onto
SPCS2022 zones and back, and NAD 83 ⇄ NATRF2022 geodetic. A cross-frame
selection refuses. (The refusal's wording, that NGS has not published the
transformation, dates from August; see the update above.)

## What is NOT deferred

Everything within each frame: the three SPCS 83 zones exactly as always,
the 19 SPCS2022 zones with NATRF2022 geodetic input/output (any-to-any
among the 2022 zones, verified against beta NCAT to print precision), and
every factor on every zone.

## Why — measured 2026-08-28/29

1. **NGS published no transformation parameters that we found** (superseded
   by the update above). NCAT's values are
   server-side (proven to the level of parsing the offline tool's compiled
   classes — the Helmert beans deserialize server data; no parameter
   resource ships; the offline readme says "This version does not support
   datum transformations"). The NATRF2022 page says a developer test
   dataset "will be released publically on GitHub after completing
   internal review" — future tense.
2. **The best public candidate set misses NCAT by more than the tier
   tolerates.** HTDP-derived Helmert values reproduce beta NCAT to 2–3 cm
   at 11 of 12 frozen Michigan anchors — and **17 cm at one** (43.8 N,
   −86.4 W), re-probed and reproduced digit-for-digit, so it is NCAT's
   real behaviour, explained by neither EPP2022 nor IFDM2022 (the
   IFDM-vs-EPP deviation there is exactly zero, measured against the
   captured grid).
3. **NCAT's own printed sigmas vary spatially** (0.000681″ to 0.001540″
   within 0.1°) — the signature of an unpublished grid component inside
   NCAT's path that no public document describes.
4. The program's standing rule (the plan's acceptance bar): a systematic
   residual means wrong parameters — stop. Shipping a boundary-moving
   transformation that disagrees with the national tool by up to 17 cm is
   exactly what MCX exists to refuse.

## What already exists, waiting

The frozen 12+3-point frame anchor lattice with reverse pairs; the p05
probe; the EPP2022 capture; the IFDM2022 grids (digest-pinned, harness
committed); TR NOS NGS 62 / TM 90 / TM 95 captured with the definitional
equations extracted verbatim; the composition experiment with candidate
rankings; and the H3/H4 design in `docs/PLAN-nsrs-modernization.md`
(helmert.py, the frames-transformation registry, the two-pivot
PointConversion) — all verified against the code at 0.6.4/H2.

## Checking whether NGS has published (by hand)

Nothing checks this automatically. The monthly tripwire that did was removed
on 2026-12-23 at the owner's instruction (DESIGN.md #75); he asks when he
wants to know. Its last run, 2026-12-01, reported nothing changed, but it did
not look at the beta NCAT downloads (the first row below). Whoever is
asked checks these, and "unchanged" means the answer shown, not a failed or
unreadable fetch:

| What | Where | Unchanged answer |
| --- | --- | --- |
| Frame grids, beta | `https://beta.ngs.noaa.gov/NCAT/`, Downloads, "Download Nadcon6 Grids" (`Nadcon6.zip`): list the `nad83_2011.natrf2022_2020.*` files | File dates of `20260731`; a later date means NGS reissued them |
| Height grids, beta | Same page, the "Vertcon4 grids" download ("needed for geopotential datum transformation") | Not yet known: seen on the page 2026-12-23, contents not examined |
| Frame grids, official | `https://geodesy.noaa.gov/NCAT/`, the same downloads | Offers Nadcon5 and Vertcon3 only (seen 2026-12-23); Nadcon6 appearing here is the official release |
| Frame bridge | `https://geodesy.noaa.gov/api/ncat/llh?lat=43.0&lon=-84.5&inDatum=NAD83(2011)&outDatum=NATRF2022` | `Invalid outputDatum` |
| NAPGD2022 heights | `https://geodesy.noaa.gov/api/ncat/llh?lat=43.0&lon=-84.5&inDatum=NAD83(2011)&outDatum=NAD83(2011)&orthoHt=200.0&inVertDatum=NAVD88&outVertDatum=NAPGD2022` | `Invalid output vertical Datum` |
| GEOID2022 service | `https://geodesy.noaa.gov/api/geoid/ght?lat=43.0&lon=-84.5&model=15` | `No suitable Geoid model found` |
| Developer test dataset | `https://api.github.com/orgs/noaa-ngs/repos?per_page=100` | 9 repositories |

HTDP has its own check, in `docs/REFREEZE-HTDP.md`. If any answer has
changed, re-run the capture harnesses below, then reopen per the conditions;
never act on the changed answer alone.

## Conditions to reopen — check these, in order

1. NGS publishes the transformation: the Nadcon6 grids (**in beta now**, see
   the update at the top; the owner decides whether beta is enough), the developer test dataset on
   github.com/noaa-ngs, or published parameter sets, or an NCAT REST API
   accepting NATRF2022 tokens (re-run the frozen probe matrix in
   review/nsrs-n0/capture_ncat_beta.py — those refusals are the signal).
2. Then: freeze new anchors, discriminate the composition against them
   (the experiment script is the template), and execute the plan's H3/H4
   packages as designed, under the standing gate discipline.

**Do not remove this file until that work ships.** Release notes in the
interim state that cross-datum conversion is not offered, and why.
