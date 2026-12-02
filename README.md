# STeLLAR

[![Spectral QT on arXiv](https://img.shields.io/badge/Spectral%20QT-arXiv%3A2612.01758-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.01758)

## お知らせ / News

- **2026-12-03** — *STeLLAR: Learning a Circuit Eigenbasis from Matrix–Vector Products to Serve All Matrix Powers with One Compressed Log-Spectrum.*
  - STeLLAR の論文を arXiv に投稿しました（投稿 ID `submit/8465016`）。下の Spectral QT の論文を土台にした続編です。公開されたら、arXiv の番号とリンクをここに載せます。
  - The STeLLAR paper was submitted to arXiv (submission ID `submit/8465016`). It builds on the Spectral QT paper below. The arXiv identifier and link will be added here after the paper is announced.
- **2026-12-01** — *Spectral Quantized Tensorization: One Compressed Log-Spectrum for All Powers of Covariance and Precision Operators.*
  - Spectral QT の論文を arXiv に投稿し、[arXiv:2612.01758](https://arxiv.org/abs/2612.01758) として公開されました。
  - The Spectral QT paper was submitted to arXiv and is now available as [arXiv:2612.01758](https://arxiv.org/abs/2612.01758).

## 2 本の論文の関係 / How the two papers relate

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/relationship_v2_dark.svg">
  <img alt="Spectral QT と STeLLAR の関係を表す図 / Diagram of how Spectral QT and STeLLAR relate" src="docs/relationship_v2_light.svg" width="100%">
</picture>

### 日本語

**2 本の論文が扱う問題**

信号処理や科学計算では、1 つの行列（作用素）$`A`$ について、そのいくつもの冪 $`A^\beta`$ をたくさんの信号に掛けることがよくあります。たとえば、白色化には $`A^{-1/2}`$、ガウス過程の標本生成には $`A^{1/2}`$、推定には $`A^{-1}`$ を使います。2 本の論文は、この同じ問題を別々の側面から扱っています。

**Spectral QT（[arXiv:2612.01758](https://arxiv.org/abs/2612.01758)）**

$`A`$ の固有ベクトル（固有基底 $`V`$）が分かっているときに、何をどう保存すればよいかを扱います。$`V`$ には手を加えず、固有値の対数 $`\log\lambda`$ だけを、量子化テンソルトレイン（QTT）という形式で 1 つに圧縮します。こうすると、どの冪 $`A^\beta`$ も同じ圧縮データから計算でき、1 つの誤差の上限がすべての冪に当てはまります。論文では、冪を 1 つずつ圧縮する従来のやり方がうまくいかない理由も示し、脳波（EEG）と海面水温のデータで有効性を確かめています。

**STeLLAR**

$`A`$ が行列そのものではなく、「ベクトル $`x`$ を入れると $`Ax`$ を返す計算」としてしか与えられないときに、固有基底 $`V`$ をどう求めるかを扱います。STeLLAR は $`V`$ を 3 つの部品の積として学習します。1 つ目は正の対角行列による相似変換、2 つ目は候補の中から選ぶ高速変換（離散サイン変換など）、3 つ目は 4×4 の直交行列を数層だけ並べた浅い回路です。固有値の対数は、Spectral QT と同じく 1 つの QTT で保存します。学習に使ったものとは別のランダムなベクトルで誤差を見積もって精度を保証し、計算が丸め誤差に対して安定であることも証明しています。実験では、応用で現れる作用素について、必要な変換と相似変換を $`Ax`$ の計算だけから見つけ出しました。回路が必要になったのは、答えとなる回路をあらかじめ埋め込んだテスト用の行列の場合でした。

**2 本の関係**

まとめると、Spectral QT は「固有基底が分かっていれば、すべての冪を 1 つの圧縮データでまかなえる」ことを示し、STeLLAR は「固有基底が分からなくても、$`Ax`$ の計算だけからそれを求められる」ことを示します。つまり、STeLLAR が求めた固有基底を、Spectral QT の表現に渡すという関係です。STeLLAR は、Spectral QT ですでに示した結果（誤差の上限や、回路の形をした行列のランクに関する定理など）を自分の新しい成果とはせず、引用して使っています。2 本はそれぞれ別の内容を扱っており、どちらかがもう一方を含むことはありません。

### English

Both papers address one task. Signal-processing and scientific-computing pipelines often apply several powers $A^\beta$ of one operator $A$. Whitening applies $A^{-1/2}$, sampling applies $A^{1/2}$, and estimation applies $A^{-1}$. The two papers answer complementary questions about this task, and neither contains the other.

**Spectral QT** ([arXiv:2612.01758](https://arxiv.org/abs/2612.01758)) asks what to store once an eigenbasis $V$ of $A$ is available. It keeps $V$ as it is and compresses only the log-eigenvalues into one quantized tensor train (QTT). All real powers then share the same QTT ranks and one per-signal error bound. The paper also shows why compressing each power separately fails, certifies the construction of the QTT, and validates the representation on EEG and sea-surface-temperature data.

**STeLLAR** asks how to obtain such an eigenbasis when $A$ is available only through matrix–vector products. It learns the eigenbasis as a positive diagonal similarity, a fast transform selected from a dictionary and a shallow circuit of $4\times4$ orthogonal gates. It keeps the log-spectrum as one QTT, as in Spectral QT. An independent sketch certifies each construction, and the application of the representation is proved to be mixed forward–backward stable. In the experiments, STeLLAR detected the transform and the similarity of application operators from products alone, and its circuits were needed on planted circuit matrices.

STeLLAR therefore supplies, for operators that only products expose, the eigenbasis that Spectral QT takes as given. It cites the results of Spectral QT that it uses, such as the per-signal error bound and the rank theorem for circuit matrices, instead of restating them as new results.
