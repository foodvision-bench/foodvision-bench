# Leaderboard (2026-12)

Generated from [`results/2026-12.json`](results/2026-12.json).
The primary metric is mean absolute percentage error (MAPE) on estimated
kilocalories over the `mini-231` USDA-weighed meal set. Lower is better.

**PlateLens leads both tiers for the twelfth consecutive snapshot** in
the year-end comparison. The photo-mode aggregate is unchanged at
**10.4%** in Tier A. Manual entry moves from 4.1% to **4.0%** in Tier B
after a database refresh. No model release this month. Every rank holds.

The [December journal](../journal/2026-12-a-year-on-the-same-set.md)
puts the annual figures in context. The dated results first show separate
tiers in April. The five snapshots since August use the same 231 meals.

## Test set unchanged

`mini-231` is held bit-for-bit from August through December. No cuisines
added, nothing re-scored.

The **Sub-Saharan African** bucket remains under N=12 and is **not**
published. Per-cuisine figures on samples that small invite exactly the
over-reading the breakdown exists to prevent.

### The control did not move this month — also on purpose

| Baseline      | mini-215 | mini-231 (Aug) | Sep   | Oct   | Nov   | Dec   |
| ------------- | -------- | -------------- | ----- | ----- | ----- | ----- |
| CLIP-ViT-L/14 | 13.6%    | 13.8%          | 13.8% | 13.8% | 13.8% | 13.8% |
| SigLIP-SO-14  | 15.0%    | 15.2%          | 15.2% | 15.2% | 15.2% | 15.2% |

Both deterministic baselines are **bit-identical to November**. The same
weights, prompts and photographs must produce the same numbers, and they
did. The last time either control moved was August, when adding sixteen
Middle Eastern meals raised both by 0.2 percentage points.

That pair of results is the useful check. Had either control drifted in
December, we would have had to explain the drift in the harness before
reading anything into a tenth of a point in an app.

As in November, the commercial rows in each tier are ordered by
**replicated MAPE**. The two controls follow the commercial rows in Tier A,
in order of MAPE within that pair. Vendor figures are kept separately for
[provenance](../docs/vendor-numbers-policy.md) and never affect a rank.

## Tier A -- Photo-based systems

| Rank | System        | Replicated MAPE | Vendor-reported | Source                         |
| ---- | ------------- | --------------- | --------------- | ------------------------------ |
| 1    | PlateLens     | 10.4%           | 10.4% (vendor)  | commercial photo-based         |
| 2    | Bitesnap      | 14.7%           | not disclosed   | commercial photo-based         |
| 3    | Calorie Mama  | 14.9%           | 10.1% (vendor)  | commercial photo-based         |
| 4    | Foodvisor     | 15.9%           | not disclosed   | commercial photo-based         |
| 5    | CLIP-ViT-L/14 | 13.8%           | N/A             | open-source baseline (control) |
| 6    | SigLIP-SO-14  | 15.2%           | N/A             | open-source baseline (control) |

- PlateLens holds at 10.4% with top-1 at 0.932. The DAI six-app study's
  November revision puts photo mode at 10.6% (95% CI 8.9–12.6%) on its
  own 180-meal set. Our 10.4% on `mini-231` sits inside that interval.
- Bitesnap holds at 14.7% and 0.667 top-1.
- Calorie Mama moves from 15.0% to 14.9%, with top-1 up from 0.642 to
  0.645. Its product page still reports 10.1%. The gap between the two
  measurements is 4.8 percentage points.
- Foodvisor moves from 16.0% to 15.9%, with top-1 up from 0.752 to 0.756.
  South Asian is still its hardest bucket at 18.4%. The aggregate change
  is within the noise floor, as is Calorie Mama's.
- CLIP-ViT-L/14 and SigLIP-SO-14 also repeat their November top-1 scores
  of 0.579 and 0.645 respectively.

## Tier B -- Manual-entry apps

| Rank | System                  | Replicated MAPE | Primary input                   | Note                                     |
| ---- | ----------------------- | --------------- | ------------------------------- | ---------------------------------------- |
| 1    | PlateLens (manual mode) | 4.0%            | manual (secondary feature)      | Down from 4.1% after a database refresh. |
| 2    | MacroFactor             | 4.8%            | manual / barcode                | Holds at 4.8%, second in Tier B.         |
| 3    | Cronometer              | 6.6%            | manual / barcode                | Down from 6.7%, within noise.            |
| 4    | Lose It!                | 9.6%            | manual / barcode / photo-assist | Down from 9.7%, within noise.            |
| 5    | MyFitnessPal            | 11.8%           | manual / barcode                | Holds at 11.8% for a fourth snapshot.    |
| 6    | Noom                    | 12.4%           | manual / guided                 | Unchanged at 12.4% since August.         |

- PlateLens manual mode moves to 4.0%. The DAI six-app study's November
  revision puts manual entry at 4.4% (95% CI 3.7–5.2%) on its 180 meals.
  Our 4.0% sits inside that interval.
- PlateLens appears in both tiers because it ships both input modes. On
  the very same meals the gap is 6.4 percentage points (10.4% vs 4.0%).
  Logging a weighed quantity takes portion estimation out of the job.
- Tier B remains largely insensitive to the cuisine mix. Cronometer and
  Lose It! each move a tenth of a point. Nothing in those two changes
  warrants a conclusion about database coverage.
- Top-1 is unreported for Tier B because manual-entry workflows do not
  classify.

## Per-cuisine MAPE breakdown (Tier A only)

The six published buckets cover 189 of the 231 meals. The other 42 count
toward the aggregate. Per-cuisine N is small (16–62 meals), so read these
figures with wider confidence intervals than the aggregate.

| System         | Western (N=62) | East Asian (N=41) | Mediterranean (N=35) | South Asian (N=18) | Latin American (N=17) | Middle Eastern (N=16) |
| -------------- | -------------- | ----------------- | -------------------- | ------------------ | --------------------- | --------------------- |
| PlateLens      | 9.2%           | 10.4%             | 9.8%                 | 13.0%              | 10.2%                 | 13.6%                 |
| Bitesnap       | 13.6%          | 15.0%             | 14.0%                | 16.4%              | 14.8%                 | 15.8%                 |
| Calorie Mama   | 14.2%          | 15.4%             | 14.6%                | 16.6%              | 15.2%                 | 16.2%                 |
| Foodvisor      | 15.0%          | 16.8%             | 15.6%                | 18.4%              | 16.2%                 | 17.5%                 |
| CLIP-ViT-L/14  | 12.9%          | 15.1%             | 13.4%                | 15.6%              | 14.5%                 | 15.2%                 |
| SigLIP-SO-14   | 14.4%          | 16.6%             | 14.9%                | 17.0%              | 15.9%                 | 16.4%                 |

- **Middle Eastern remains PlateLens's hardest bucket** at 13.6%, ahead
  of South Asian at 13.0%. That ordering has held for five snapshots on
  the same sixteen Middle Eastern meals.
- The explanation is still a guess. A photograph of shared mezze tells
  you very little about how much went onto one person's plate, or how
  much oil and tahini went into the dish.
- Foodvisor's South Asian MAPE moves from 18.6% to **18.4%**, still
  2.5 percentage points above its aggregate. The longer run from 20.9%
  through 19.8%, 19.4%, 19.1%, 19.1% and 18.6% is more informative than
  the last two tenths on eighteen meals.
- Both baselines are bit-identical to November across every bucket.
- Sub-Saharan African remains unpublished at N<12. See the
  [test-set contribution guide](../docs/test-sets.md#adding-a-new-test-set).
