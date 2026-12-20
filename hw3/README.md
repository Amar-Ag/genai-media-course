# Homework 3 — Factory Scale Challenge

200 illustrations on Spot H100s, one deliberate interruption, resumed without redrawing.

## Answers

| | |
|---|---|
| Elapsed | 27.8 min (first submit 02:04:31Z → resume finish 02:32:20Z) |
| Peak parallel Jobs | 2 |
| Cost | $1.57 ($1.553 GPU + $0.0127 judge) |
| Previously saved pictures redrawn | 0 |

## Run shape

200 orders split into four Jobs of 50. Fifty rather than a hundred because
`--inject-file` encrypts the work list and 100 rows (~65,300 bytes at ~653
bytes/row) exceeds the 65,536-byte limit. The practical batch size here is set
by the work-list transport, not by cost or quota.

Spot quota allowed two concurrent Jobs, so four Jobs ran as two waves.

## Interruption and resume

`hw-101-150b` was cancelled mid-draw. The cancel fired at 17 saved
illustrations; the worker reached k124 before stopping, so 24 of its 50 were
complete — cancellation is not instantaneous, and a real Spot reclamation
gives less warning than that.

174 records were complete run-wide at that point. All 174 were fingerprinted
by ETag into `before-resume.json`, the resume Job was given only the 26 missing
IDs (k125–k150), and all 174 fingerprints were identical afterwards.

Zero redrawn — but by construction, not by detection: the completed IDs were
filtered out before submission and the resume Job wrote to its own prefix. A
worker that detects finished output would be a different design, and would be
needed under `--restart-policy on-failure`.

Two earlier Jobs were cancelled with zero output because I was counting
`cards/` directories as progress. The worker creates all card folders during
the text step, before drawing, so the folder count hits 50 immediately.
Counting `illustration.png` files is the correct signal. Those two Jobs cost
about $0.35 and are included in the total.

## Minimum acceptance rate: 40%

Lesson 3.3 measured this exact pipeline at 48% accepted across three different
batch configurations — batching changed cost by 23x and left quality
untouched. Lesson 3.4 then demonstrated the failure mode of a floor set above
the real rate: 70% against a 60% checkpoint stopped the run with 20 of 25
orders never started.

40% sits below the measured rate with room for sampling noise, while still
catching a genuine collapse.

## The brief, and what it measures

I dropped "readable text or letters, signatures, logos" from the default
brief, keeping only "people or faces".

This model stamps a signature in the bottom-right corner of nearly every
image. Judged against the full default brief, 3.3 recorded 48% acceptance.
Judged against the same images with the signature clause removed, this run
recorded 70%.

Those 22 points were a watermark, not picture quality, and no amount of
regenerating removes it. A quality gate that spends a fifth of its rejections
on an artefact of the model is measuring the wrong thing.

## Judge cost

94,234 input and 10,943 output tokens to review all 200 — $0.0127, about 1%
of GPU spend. There is no economic case for sampling instead of reviewing
everything.
