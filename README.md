# Karandeep Cheema

**MRI pulse sequence development, image reconstruction and quantitative imaging**

I’m a research fellow in Medical Physics at Memorial Sloan Kettering Cancer Center. I earned my PhD in Bioengineering at UCLA in 2025.

I work on a question that connects MRI acquisition and reconstruction. When we collect fewer measurements, how much of the tissue signal can we recover? I design pulse sequences in MATLAB with Pulseq, test their timing in offline GE simulations, and build reconstruction models in PyTorch.

[Google Scholar](https://scholar.google.com/citations?user=4W1NKjgAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/karandeep-cheema/) · [ORCID](https://orcid.org/0009-0007-0035-1117) · [Conference presentations](conferences.md)

## Selected research

My current work focuses on chemical exchange saturation transfer MR fingerprinting (CEST-MRF). Each voxel has a signal pattern across a series of measurements. We use that pattern, or fingerprint, to estimate tissue properties.

| Project | Research question | Status |
| --- | --- | --- |
| [Pulseq and GE MRI](projects/pulseq-ge.md) | Can a radial sequence meet simulated gradient limits while preserving readout order? | Offline simulation |
| [MovieNET](projects/movienet.md) | How well can we recover images and voxel fingerprints from fewer radial spokes? | [Preprint](https://arxiv.org/abs/2610.23805) and ongoing revision |
| [AttentionNET](projects/attentionnet.md) | Does attention across space and time help preserve the signal changes used for tissue mapping? | Research in progress |
| [Regional brain atlas](projects/atlas.md) | How much do tissue measurements vary across brain regions and repeat scans? | Research in progress |
| [Accelerated brain CEST MRI](projects/accelerated-cest.md) | Which frequency offsets can we omit while retaining quantitative image detail? | [Peer-reviewed article](https://doi.org/10.1002/mrm.30269) |

## Technical background

- **MRI acquisition** — pulse sequence development in MATLAB and Pulseq, offline GE simulation, gradient timing and readout checks.
- **Reconstruction** — Python, PyTorch, TensorFlow, inverse problems, undersampled radial MRI and temporal deep learning.
- **Quantitative imaging** — signal processing, parameter estimation, image registration, regional analysis and scan–rescan repeatability.
- **Scientific computing** — NumPy, SciPy, pandas, Linux and GPU training and inference.

## Talks and conference abstracts

- **SCMR 2025 · Washington, DC · Oral presentation:** Free-breathing Ungated Cardiac Creatine Steady-State CEST Imaging at 3T. First author and presenter. [Conference abstract](https://doi.org/10.1016/j.jocmr.2024.101336)
- **SCMR–ISMRM Workshop 2023 · San Diego · Oral presentation:** Creatine assessment in acute myocardial infarction using CEST. First author and presenter. [Presentation record](https://escholarship.org/uc/item/93b6j7jz)
- **ISMRM 2022–2024:** Four digital posters on deep learning, quantitative CEST mapping, and spine imaging.
- **ISMRM 2027:** Four submitted abstracts on MovieNET, pathology augmentation, regional reference measurements, and implicit neural fitting. Decisions pending.

[Full conference record and abstract links](conferences.md)

## Selected publications and preprint

- Cheema K, Murray V, Otazo R, Cohen O. *Deep Learning Reconstruction for Accelerated Radial CEST MR Fingerprinting.* arXiv, 2026. **Preprint.** [Article](https://arxiv.org/abs/2610.23805)
- Cheema K, Han P, Lee HL, Xie Y, Christodoulou AG, Li D. *Accelerated CEST imaging through deep learning quantification from reduced frequency offsets.* Magnetic Resonance in Medicine. 2025;93(1):301–310. First published online in 2024. [Article](https://doi.org/10.1002/mrm.30269)
- Cheema K, et al. *Accelerated 3D qCEST of the Spine in a Porcine Model Using MR Multitasking at 3T.* NMR in Biomedicine. 2025;38(9):e70122. [Article](https://doi.org/10.1002/nbm.70122)

<details>
<summary>More publications, earlier versions and doctoral dissertation</summary>

- [A porcine model of intervertebral disc injury and discogenic pain](https://doi.org/10.1002/jsp2.70200) · *JOR Spine*, 2026 · [Earlier bioRxiv preprint](https://doi.org/10.1101/2025.11.24.690318)
- [What a pain in the back](https://doi.org/10.1038/s41413-025-00472-7) · *Bone Research*, 2025
- [Accelerating CEST MRI with deep learning-based frequency selection and parameter estimation](https://doi.org/10.1002/nbm.70068) · *NMR in Biomedicine*, 2025
- [Accelerated CEST MRI across the brain, spine, and heart](https://escholarship.org/uc/item/93b6j7jz) · UCLA doctoral dissertation, 2025
- [Free-breathing 3D CEST MRI of human liver at 3.0 T](https://doi.org/10.1002/mrm.29470) · *Magnetic Resonance in Medicine*, 2023
- [Whole-brain steady-state CEST at 3 T using MR Multitasking](https://doi.org/10.1002/mrm.29109) · *Magnetic Resonance in Medicine*, 2022
- [Myocardial blood flow quantification with robustness to noise and nonrigid motion](https://doi.org/10.1109/EMBC46164.2021.9629630) · IEEE EMBC, 2021

</details>

## Opportunities

I’m interested in research scientist and research engineer roles in medical imaging, computational imaging and machine learning. I’m a U.S. citizen and open to relocation within the United States.

This portfolio contains research summaries and publication links. The research code and data remain private.
