---
title: "The Exact Approximation Ratio of k-means++"
authors:
  - admin
date: 2026-11-09T00:00:00.000Z
publication_types:
  - "3"
publication: arXiv preprint arXiv:2611.14573
publication_short: arXiv preprint
url_pdf: https://arxiv.org/pdf/2611.14573
links:
  - name: arXiv
    url: https://arxiv.org/abs/2611.14573
---

k-means++ is the standard way to start k-means clustering. Its worst-case approximation ratio was known to be at least 2 ln k and at most 8(ln k + 2), and our [NeurIPS 2020 paper](/publication/kmeans-plus-plus/) lowered the upper bound to 5(ln k + 2). We determine the ratio exactly for every k, and find a phase transition. For k ≥ 19 it equals 2H<sub>k−1</sub> + 2, where H<sub>j</sub> is the j-th harmonic number. For 2 ≤ k ≤ 18 it is the maximum of an explicit rational function of one variable and is strictly larger, with exact values 5 for two clusters and 185/32 for three. In particular, the ratio lies between 2 ln k + 2 and 2 ln k + 4 for every k.

Our key idea is to follow what happens to a cluster after it is first sampled. At each later draw, the chance of sampling the cluster again equals its share of the total cost, so a poor first choice makes a second hit more likely, and that hit can bring the cluster's cost back down. The full result is formally verified in Lean 4.
