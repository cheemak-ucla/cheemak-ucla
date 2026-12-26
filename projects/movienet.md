# MovieNET for accelerated radial CEST MR fingerprinting

**[Public preprint, October 2026](https://arxiv.org/abs/2610.23805)** · Karandeep Cheema, Victor Murray, Ricardo Otazo and Ouri Cohen

I’m the first author of this study adapting MovieNET for radial CEST MR fingerprinting. The network combines information across receiver coils and measurements to reconstruct images from undersampled data. We compared the reconstructions with a locally low-rank GRASP reference.

## Results reported in the preprint

| Measure | Reported result |
| --- | --- |
| Evaluation | Ten healthy volunteers, with one volunteer held out per fold |
| Median image correlation | 0.965 |
| Normalized root mean square error | 7.5% |
| Whole-brain acquisition | 3 minutes |
| Network reconstruction | 1.7 seconds for a 30-slice series |

The reconstruction time covers the network step only. The study evaluated healthy volunteers and leaves performance in patients open.

## Revision in progress

I’m extending the evaluation from individual image frames to the full signal fingerprint at each voxel. I’m also checking which measurements contribute to coil compression and keeping repeat scans from each volunteer together in subject-level comparisons. These checks help determine whether the evaluation reflects the data available during an accelerated scan.

The figures above refer to the linked preprint. The follow-up work is ongoing.

[AttentionNET](attentionnet.md) · [Sequence development](pulseq-ge.md) · [Back to portfolio](../README.md)
