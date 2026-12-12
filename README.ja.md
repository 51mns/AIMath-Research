# AIMath Research

**定理・証明・検証記録からたどれる数学研究ポータル。**

[English](README.md)

## 公開済みの成果と貢献

| 研究 | 数学的な結果 | 証明と再現 |
| --- | --- | --- |
| [Local TP2](https://github.com/51mns/Local-TP2) | 元の問題が指定する隣接 Laurent 係数の小行列式は、終端添字を含むすべての有限経路で正。 | Lean 4 で二つの定理表現を検証。 [v1.0.0](https://github.com/51mns/Local-TP2/releases/tag/v1.0.0) · [日本語の説明](https://github.com/51mns/Local-TP2/blob/v1.0.0/README.ja.md) |
| [Mirror Markov](https://github.com/51mns/Mirror-Markov) | §6.1 の印刷版の符号への反例と固定枝での修正式、§6.2 の係数の厳密正値性、§6.3 の指定された最大次数での一意性。 | Mirror Markov の変異木について Lean 4 で検証。 [v0.2.0](https://github.com/51mns/Mirror-Markov/releases/tag/v0.2.0) · [日本語の説明](https://github.com/51mns/Mirror-Markov/blob/v0.2.0/README.ja.md) |
| [Markov Polynomials](https://github.com/51mns/Markov-Polynomials) | 極限傾きを固定すると、係数エントロピーは近似列によらず、内部で厳密凹かつ実解析的。内部の三方向の漸近的な対数凹性と、剰余 ±1 の斜め帯の定理も収録。 | [v1.0.0](https://github.com/51mns/Markov-Polynomials/releases/tag/v1.0.0) に手証明を収録。後から公開した Lean 4 の補足資料で [B1](https://github.com/51mns/Markov-Polynomials/blob/5991d77/research/b1-lean/README.md) · [I1](https://github.com/51mns/Markov-Polynomials/blob/ba5b976/research/i1_lean/README.md) · [E1](https://github.com/51mns/Markov-Polynomials/blob/532df4a/formalization/e1/README.md) の各定理を記載の範囲で形式検証。外部査読なし。EVW 予想6.3全体は未解決。 |
| [Boolean Difference Graphs](https://github.com/51mns/Boolean-Difference-Graphs/releases/tag/v1.0.0) | 成分の直径が最大となる独立生成系を完全分類し、縮約した固定ラベル付き座標での個数を求める。 | 一般証明と独立した内部検証。優先権の主張・外部査読なし。 [v1.0.0](https://github.com/51mns/Boolean-Difference-Graphs/releases/tag/v1.0.0) |
| [5 × 4 弱拡張ザランキエヴィチ数](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4) | 単辺グラフの最大性を仮定しない全弱許容クラスで、最大スコアは12。 | 独立実装による厳密列挙と実現例。弱限定クラスの値12は既知で、優先権は主張しない。 [固定版・再現手順](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4/blob/42768cbe839aaa06e4e67d8db876cd8881ea03bb/README.md#reproduce) |
| [混合階層の巡回セールスマン問題（TSP）](https://github.com/51mns/TSP-Mixed-Hierarchy) | 根付き臨界カット階層の商が二重サイクルまたは単純な K₅ の場合の、巡回路の費用に関する 4/3 上界。Held–Karp 最適値との比較には、半コピー点の最適性が必要。 | Lean 4 の形式証明（65モジュール）と、厳密に検算した22頂点の例。一般の 4/3 予想の解決ではない。 [英文原稿](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/55c7ad5ee98f1f8d74eb76a153161fb30ce22c9e/MANUSCRIPT.md) · [再現手順](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/55c7ad5ee98f1f8d74eb76a153161fb30ce22c9e/REPLAY.md) |
| [一般化離散 Markov スペクトル](GYODA.md#日本語) | なしみるく が、任意のパラメータで分数ラベルの単射性を主張した旧予想7.6に対し、無限反例族を提供。等パラメータの予想7.8は未解決。 | 行田氏のプレプリントの命題7.7と謝辞に貢献を明記。 [arXiv:2512.04547v5](https://arxiv.org/html/2512.04547v5) |

## 検証記録の読み方

リリースは版を固定したソースを示します。定理文で仮定と結論を確認し、再現手順から検証を実行できます。Lean の表示は指定の宣言に対応します。数学的なレビュー、新規性、外部査読にはそれぞれの記録を用意します。

今後の成果は、定理の範囲、再現手順、公開権限の確認を済ませてからこの一覧に追加します。 [研究ページの共通形式](PROJECT-FORMAT.md)

## 引用とAI利用

AIMath Research は AI 支援を用いた数学研究を案内し、個々の貢献は出典に沿って記載します。成果を引用するときは、該当するリリースまたは原論文を指定してください。 [ポータルの引用情報](CITATION.cff) · [ポータルのライセンス](LICENSE.md)
