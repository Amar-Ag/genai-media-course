# Homework 1 — GPU Media Worker

Ten renders of one freight loading dock across ten hours of the day.
One fixed seed (20261207); time of day is the only prompt variable.

![contact sheet](assets/contact-sheet.png)

## Answers

| # | Question | Answer |
|---|---|---|
| 1 | Creative idea | The same freight dock as an isometric diorama from pre-dawn to foggy midnight. I work in freight brokerage and wanted a set that holds one location steady while only the light changes — a consistency problem, not ten unrelated images. |
| 2 | Model | Sana (Efficient-Large-Model/Sana_1600M_1024px_diffusers) |
| 3 | Modality | Image |
| 4 | How I ran it | Serverless Endpoint |
| 5 | GPU | L40S, preemptible |
| 6 | Median generation time | 2.415 s |
| 7 | Projected cost per asset at N=1000 | $0.000526 |

## Timings

From the endpoint logs:

| Phase | Duration |
|---|---|
| Container image download | ~50 s |
| Container start to app boot | ~7 s |
| Model load (fetch + weights) | 49.2 s |
| **Total cold start** | **~113 s** |

Generation, once warm: 6.31 s for the first asset (CUDA warm-up), then
2.27-2.46 s for the rest. Median 2.415 s, mean 2.783 s — the median is the
honest figure because the first call is a one-time cost.

## Cost

At $0.75/hour (preemptible L40S, eu-north1):

- Fixed cost per run: $0.0235
- Marginal cost per asset: $0.000503
- Cost per asset at N=1000: **$0.000526**

Startup is roughly 98% of the cost of a single asset and about 4% of the
cost at N=1000. That gap is the serving-versus-batch argument in one number.

## What I learned

The fixed seed held the tilt-shift style, the blue semi and the subject, and
the lighting tracked each time-of-day prompt accurately. The dock geometry
did not hold — bay layout and camera distance drift between frames. A fixed
seed buys reproducibility, not control: once the prompt text changes, the
denoising trajectory changes with it. Holding a subject across scenes needs
reference conditioning or fine-tuning, not prompting.
