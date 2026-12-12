# AIMath Research

[English](README.md) · [プレプリント](#プレプリント) · [証明案](#証明案) · [研究ノート](#研究ノート) · [関連文献](#関連文献)

組合せ最適化、列挙組合せ論、Markov 多項式に関する定理、証明、検算資料をまとめています。以下のプレプリント3本と証明案1本は未査読です。

## プレプリント

### 計量巡回セールスマン問題と混合階層

[論文PDF](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/paper/tsp.pdf) · [定理と実装](https://github.com/51mns/TSP-Mixed-Hierarchy) · [再現手順](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/REPLAY.md) · [Lean の検証範囲](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/REVIEW.md#formal-boundary)

部分巡回路除去 LP の半整数実行可能解 $x$ が与えられたとする。根付き臨界カット階層の各商が倍化サイクルまたは単純な $K_5$ なら、両者の順序や階層の深さによらず、有理数値の計量 $c$ に対して次を満たす巡回路 $T$ を決定論的多項式時間で構成できる。

$$
c(T) \leq \frac{4}{3} c^\top x.
$$

Held–Karp 最適値との比較には $x$ の最適性が必要となる。このクラスで LP の積分ギャップの上限は $4/3$ に一致する。実際、LP 最適解が一意かつ半整数で、どの頂点を根に選んでも $K_5$ の商がちょうど3個残り、$\mathrm{OPT}/\mathrm{HK} \to 4/3$ となる例の族が存在する。

Lean では分布の存在、8状態の動的計画法、下界の議論の一部を検証した。幅6の手法の証明は本文に収録し、Python 実装は別途テストした。

### Mirror Markov 多項式の安定性と一意性

[論文PDF](https://github.com/51mns/Mirror-Markov/blob/f8721687f178457e0575113abaaae482cda6579e/paper/mirror.pdf) · [反例の検算](https://github.com/51mns/Mirror-Markov/tree/main/paper) · [定理と仮定](https://github.com/51mns/Mirror-Markov/blob/main/README.ja.md) · [Lean 固定版](https://github.com/51mns/Mirror-Markov/releases/tag/v0.2.0)

[Bittmann らの初版](https://arxiv.org/abs/2602.14802v1)の予想6.1では、赤い枝上の連続する二つの三つ組から計算した共通因子の値が一致しない。変異規則に沿って符号を修正すると、両者は $q=2$ でともに16となる。修正した恒等式、根の安定性、係数の正性を示し、最大次数の多項式から頂点を一意に復元する。一意性の対象は $q=1$ に特殊化する前の多項式である。

### Markov 多項式の係数エントロピーと内部の対数凹性

[論文PDF](https://github.com/51mns/Markov-Polynomials/blob/d3e6dda6cd7ab8f50c7c7d973f2a3aa476b0c0e0/paper/markov.pdf) · [定理と仮定](https://github.com/51mns/Markov-Polynomials/blob/main/README.ja.md) · [再現手順](https://github.com/51mns/Markov-Polynomials/blob/main/docs/REPRODUCE.md) · [初版の証明](https://github.com/51mns/Markov-Polynomials/releases/tag/v1.0.0)

既約分数 $a_n/b_n \to \alpha$、$b_n \to \infty$ とし、尺度化した係数座標は極限 Newton 多角形の内部に収束するとする。係数の対数を $b_n$ で割った値の極限は近似列によらず、傾きを固定すると実解析的で Hessian は負定値となる。さらに、境界からの距離と語長に明示的な条件を課すと、格子の三方向で厳密な対数凹性が成り立つ。Evans・Veselov・Winn の予想6.3全体は未解決である。

Lean 補足資料　[E1（エントロピー）](https://github.com/51mns/Markov-Polynomials/tree/main/formalization/e1) · [I1（内部の対数凹性）](https://github.com/51mns/Markov-Polynomials/tree/main/research/i1_lean) · [B1（剰余 ±1 の斜め帯）](https://github.com/51mns/Markov-Polynomials/tree/main/research/b1-lean)

## 証明案

### 条件を固定した順列多項式の実根性

[日本語解説付きPDF](https://github.com/51mns/Gessel-Zhuang-7-1/blob/v0.1.0/proof-ja.pdf) · [英文証明](https://github.com/51mns/Gessel-Zhuang-7-1/blob/v0.1.0/proof.pdf) · [定理と検算コード](https://github.com/51mns/Gessel-Zhuang-7-1/blob/main/README.ja.md) · [固定版](https://github.com/51mns/Gessel-Zhuang-7-1/releases/tag/v0.1.0)

[Gessel–Zhuang 予想7.1の全7項目（a）〜（g）](https://arxiv.org/pdf/2306.15785v3#page=40)を対象とする計算機援用の証明案です。長さと実現可能な個数を固定したとき、逆順列の山や左ピークを数える多項式が実根のみを持つことを扱います。証明に用いる有限計算は再現済みです。解析的な議論は外部未査読で、Lean による形式検証は未実施です。

## 研究ノート

- **[Local TP2](https://github.com/51mns/Local-TP2/blob/main/README.ja.md)**　すべての有限経路で、指定された隣接 Laurent 係数の小行列式が末端の添字まで厳密に正となる。[Lean 固定版](https://github.com/51mns/Local-TP2/releases/tag/v1.0.0) · [再現手順](https://github.com/51mns/Local-TP2#reproducing-the-check)
- **[Boolean 差分グラフ](https://github.com/51mns/Boolean-Difference-Graphs)**　成分の直径が最大値 $2^r-1$ に達する独立な生成元 $r$ 個の系を分類する。固定したラベル付き $r$ 座標で、順序と各生成元の符号を同一視した個数は $2^{r-1}r!$ となる。[証明](https://github.com/51mns/Boolean-Difference-Graphs/blob/v1.0.0/NOTE.md)
- **[5 × 4 弱拡張ザランキエヴィチ問題](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4)**　単辺グラフの最大性を仮定しない全弱許容クラスの最大スコア12を、二つの厳密列挙と実現例で検算した。弱限定クラスの値12は既知である。[再現手順](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4#reproduce)

## 関連文献

[一般化離散 Markov スペクトル](GYODA.md#日本語)では、[行田氏の第5版・命題7.7](https://arxiv.org/html/2512.04547v5)に掲載された旧予想7.6の無限反例族を紹介する。等パラメータに限定した予想7.8は未解決である。

引用には各原稿または該当する固定版をお使いください。[一覧の引用情報](CITATION.cff) · [ライセンス](LICENSE.md)
