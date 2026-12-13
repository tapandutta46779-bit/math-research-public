# Circulant weighing matrices: CW(155,100) and beyond

[Read the manuscript](support-reduction-hexagon-v1.pdf) · [Hexagon preprint 2612.01038v1](https://hexagonmath.org/2612.01038v1)

**Question.** Does there exist a 155-by-155 circulant matrix with entries in `{−1, 0, 1}` whose rows are pairwise orthogonal and each have 100 nonzero entries?

**History.** The case falls within the range of [Yoseph Strassler’s 1997 table](https://dmgordon.org/circulant-weighing-matrices/), which covered orders up to 200 and weights up to 100. The exact pair is explicitly marked open in [Ming Ming Tan’s updated table (2018)](https://arxiv.org/pdf/1610.01914#page=34) and in [Table 10 of Arasu, Gordon, and Zhang (2021)](https://www.riversideresearch.org/uploads/2021ArasuGordonZhang-Reprint-CWPaper.pdf#page=12). The [La Jolla repository](https://github.com/dmgordo/circulant-weighing-matrices) indexes this pair as `(155, 10)` because its second index is the square root of the weight.

**Result.** Under the hypotheses of Theorem 1, a circulant weighing matrix of order `pq` must have its first row supported on a coset of size `p`, reducing the existence question to order `p`. For `155 = 31 × 5`, Corollary 7 would force 100 nonzero entries into at most 31 positions. The manuscript also applies the reduction to other parameter pairs and to an infinite family.
