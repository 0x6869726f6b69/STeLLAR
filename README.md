# STeLLAR

[![Spectral QT on arXiv](https://img.shields.io/badge/Spectral%20QT-arXiv%3A2612.01758-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.01758)

## News

- **2026-12-03** — The STeLLAR paper was submitted to arXiv (submission ID `submit/8465016`).
  *STeLLAR: Learning a Circuit Eigenbasis from Matrix–Vector Products to Serve All Matrix Powers with One Compressed Log-Spectrum.*
  It builds on the Spectral QT paper below. The arXiv identifier and link will be added here after the paper is announced.
- **2026-12-01** — The Spectral QT paper was submitted to arXiv and is now available as [arXiv:2612.01758](https://arxiv.org/abs/2612.01758).
  *Spectral Quantized Tensorization: One Compressed Log-Spectrum for All Powers of Covariance and Precision Operators.*

## How the two papers relate

Both papers address one task. Signal-processing and scientific-computing pipelines often apply several powers $A^\beta$ of one operator $A$. Whitening applies $A^{-1/2}$, sampling applies $A^{1/2}$, and estimation applies $A^{-1}$. The two papers answer complementary questions about this task, and neither contains the other.

**Spectral QT** ([arXiv:2612.01758](https://arxiv.org/abs/2612.01758)) asks what to store once an eigenbasis $V$ of $A$ is available. It keeps $V$ as it is and compresses only the log-eigenvalues into one quantized tensor train (QTT). All real powers then share the same QTT ranks and one per-signal error bound. The paper also shows why compressing each power separately fails, certifies the construction of the QTT, and validates the representation on EEG and sea-surface-temperature data.

**STeLLAR** asks how to obtain such an eigenbasis when $A$ is available only through matrix–vector products. It learns the eigenbasis as a positive diagonal similarity, a fast transform selected from a dictionary and a shallow circuit of $4\times4$ orthogonal gates. It keeps the log-spectrum as one QTT, as in Spectral QT. An independent sketch certifies each construction, and the application of the representation is proved to be mixed forward–backward stable. In the experiments, STeLLAR detected the transform and the similarity of application operators from products alone, and its circuits were needed on planted circuit matrices.

STeLLAR therefore supplies, for operators that only products expose, the eigenbasis that Spectral QT takes as given. It cites the results of Spectral QT that it uses, such as the per-signal error bound and the rank theorem for circuit matrices, instead of restating them as new results.
