
============================================================
DATASET PRE-ANALYSIS (30669 CVEs)
============================================================

## Overall
Total CVEs: 30669
CVSS version: {'3.1': 27011, '3.0': 3658}
v3.1 proportion: 88.1%
CWE coverage: 21753/30669 (71%)
Unique CWEs: 571

## Per-Band Breakdown
Band        Count  Unique         Top1  Top1%  v3.1%  MeanLen
Low          4565      24          3.7    11%    88%     409
Medium      13359      30          5.4     4%    90%     368
High         9049      20          7.8     6%    87%     373
Critical     3696      10          9.6    14%    85%     356

## Boundary Density
  ±0.5 of 4.0:  3904 (12.7%)  below=1469 above=2435
  ±0.5 of 7.0:  5132 (16.7%)  below=2132 above=3000
  ±0.5 of 9.0:  3538 (11.5%)  below=1910 above=1628

## Description Length (chars)
  Min: 57  Mean: 374  Median: 297  Max: 3998
  Low       : mean=409  median=373
  Medium    : mean=368  median=290
  High      : mean=373  median=290
  Critical  : mean=356  median=270

## Top 5 CWEs per Band
  Low       : CWE-79(830), CWE-125(239), CWE-200(173), CWE-20(91), CWE-284(81)
  Medium    : CWE-79(1715), CWE-89(452), CWE-862(343), CWE-20(304), CWE-200(290)
  High      : CWE-89(832), CWE-79(738), CWE-22(282), CWE-20(278), CWE-78(225)
  Critical  : CWE-89(327), CWE-434(221), CWE-79(178), CWE-78(142), CWE-94(113)

## CVE Year Distribution
  1999-2003:      7
  2004-2008:     18
  2009-2013:     60
  2014-2018:    998
  2019-2023:  13678
  2024-2028:  15908

## Clustering Analysis
  Low       : 24 unique scores, evenness=0.87 (1.0=perfectly even)
  Medium    : 30 unique scores, evenness=0.99 (1.0=perfectly even)
  High      : 20 unique scores, evenness=0.98 (1.0=perfectly even)
  Critical  : 10 unique scores, evenness=0.92 (1.0=perfectly even)

## Quality Flags
  No quality warnings.