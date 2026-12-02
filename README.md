# STeLLAR

[![Spectral QT on arXiv](https://img.shields.io/badge/Spectral%20QT-arXiv%3A2612.01758-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.01758)

## お知らせ / News

- **2026-12-03** — *STeLLAR: Learning a Circuit Eigenbasis from Matrix–Vector Products to Serve All Matrix Powers with One Compressed Log-Spectrum.*
  - STeLLAR の論文を arXiv に投稿した（投稿 ID `submit/8465016`）。下の Spectral QT の論文を土台にした論文である。arXiv の番号とリンクは、公開後にここに加える。
  - The STeLLAR paper was submitted to arXiv (submission ID `submit/8465016`). It builds on the Spectral QT paper below. The arXiv identifier and link will be added here after the paper is announced.
- **2026-12-01** — *Spectral Quantized Tensorization: One Compressed Log-Spectrum for All Powers of Covariance and Precision Operators.*
  - Spectral QT の論文を arXiv に投稿し、[arXiv:2612.01758](https://arxiv.org/abs/2612.01758) として公開された。
  - The Spectral QT paper was submitted to arXiv and is now available as [arXiv:2612.01758](https://arxiv.org/abs/2612.01758).

## 2 本の論文の関係 / How the two papers relate

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/relationship_dark.svg">
  <img alt="Spectral QT と STeLLAR の関係を表す図 / Diagram of how Spectral QT and STeLLAR relate" src="docs/relationship_light.svg" width="100%">
</picture>

### 日本語

2 本の論文は、同じ課題を扱う。信号処理や科学計算の処理では、1 つの作用素 $`A`$ の複数の冪 $`A^\beta`$ を使うことが多い。白色化には $`A^{-1/2}`$、標本生成には $`A^{1/2}`$、推定には $`A^{-1}`$ を使う。2 本の論文は、この課題について互いに補い合う問いに答えており、どちらももう一方を含まない。

**Spectral QT**（[arXiv:2612.01758](https://arxiv.org/abs/2612.01758)）は、$`A`$ の固有基底 $`V`$ が得られたときに何を保存すべきかを問う。$`V`$ はそのまま残し、対数固有値だけを 1 つの量子化テンソルトレイン（QTT）に圧縮する。その結果、すべての実数冪が同じ QTT ランクと 1 つの信号ごとの誤差上界を共有する。この論文はさらに、冪を 1 つずつ圧縮する方法がうまくいかない理由を示し、QTT の構築を証明書で保証し、脳波（EEG）と海面水温のデータでこの表現を検証している。

**STeLLAR** は、$`A`$ が行列ベクトル積でしか与えられないときに、そのような固有基底をどう得るかを問う。固有基底を、正値対角相似変換、辞書から選んだ高速変換、$`4\times4`$ の直交ゲートからなる浅い回路の積として学習する。対数スペクトルは、Spectral QT と同じく 1 つの QTT として保持する。独立なスケッチが各構築を証明書で保証し、表現の適用が混合前進後退安定であることを証明している。実験では、STeLLAR は応用の作用素の変換と相似変換を積だけから検出した。回路が必要になったのは、植え込んだ回路行列の場合であった。

したがって STeLLAR は、Spectral QT が前提とする固有基底を、積でしか与えられない作用素について供給する。STeLLAR は、Spectral QT の結果（信号ごとの誤差上界や回路行列のランクの定理など）を新しい結果として述べ直すのではなく、引用して用いる。

### English

Both papers address one task. Signal-processing and scientific-computing pipelines often apply several powers $A^\beta$ of one operator $A$. Whitening applies $A^{-1/2}$, sampling applies $A^{1/2}$, and estimation applies $A^{-1}$. The two papers answer complementary questions about this task, and neither contains the other.

**Spectral QT** ([arXiv:2612.01758](https://arxiv.org/abs/2612.01758)) asks what to store once an eigenbasis $V$ of $A$ is available. It keeps $V$ as it is and compresses only the log-eigenvalues into one quantized tensor train (QTT). All real powers then share the same QTT ranks and one per-signal error bound. The paper also shows why compressing each power separately fails, certifies the construction of the QTT, and validates the representation on EEG and sea-surface-temperature data.

**STeLLAR** asks how to obtain such an eigenbasis when $A$ is available only through matrix–vector products. It learns the eigenbasis as a positive diagonal similarity, a fast transform selected from a dictionary and a shallow circuit of $4\times4$ orthogonal gates. It keeps the log-spectrum as one QTT, as in Spectral QT. An independent sketch certifies each construction, and the application of the representation is proved to be mixed forward–backward stable. In the experiments, STeLLAR detected the transform and the similarity of application operators from products alone, and its circuits were needed on planted circuit matrices.

STeLLAR therefore supplies, for operators that only products expose, the eigenbasis that Spectral QT takes as given. It cites the results of Spectral QT that it uses, such as the per-signal error bound and the rank theorem for circuit matrices, instead of restating them as new results.
