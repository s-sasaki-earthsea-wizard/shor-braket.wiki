# Amazon Braket で Shor を動かした先行事例

調査日: **2026-09-23**

## 0. 結論

**先行事例はある。** ただし「Amazon Braket で Shor を動かした」の意味にはかなり幅がある。

- AWS 公式には、**Braket SDK のローカルシミュレータと SV1 で $N=15$ を因数分解する教材**がある
- Braket の実 QPU では、**Shor の一部分だけを動かした例**、既知の周期・軌道を使って簡約した
  **compiled / encoded order-finding**、および**フル回路を投入したという査読論文の報告**が見つかった
- 一方、今回確認できた公開情報の範囲では、**既知の周期・因数・軌道を回路合成に使わず、量子位相推定から
  連分数・gcd による因数復元までを Braket の実 QPU 上で再現可能な形で成功させた強い証拠**は確認できなかった

したがって、「Braket での Shor 実行は前例がない」とは言えない。しかし、シミュレータ、部分回路、
compiled 実験、QPU へのジョブ投入、因数分解の成功を同じものとして数えるのも適切ではない。

---

## 1. この調査での判定基準

事例を次の 5 段階に分けた。

| 段階 | 何を確認したか |
|---|---|
| SDK / simulator | Braket SDK で回路を構築し、ローカルまたはマネージドシミュレータで実行した |
| QPU submission | Braket 経由で実 QPU にタスクを投入し、測定結果を得た |
| order-finding | 測定から位数 $r$ に対応する信号を取り出した |
| end-to-end factoring | 量子出力を連分数と gcd に渡し、非自明な因数を復元した |
| generality | 既知の $r$、因数、またはモジュラー乗算の軌道を、答えを埋め込む形で回路合成に使っていない |

ここで `compiled` は単なるゲート最適化ではなく、**対象の答えや既知の軌道を利用して回路を小さくしたもの**を指す。
$N$ と底 $a$ を定数として可逆モジュラー乗算回路を構成すること自体は、Shor の通常の手順なので `compiled` とは扱わない。

---

## 2. 先行事例の比較

| 年 | 事例 | Braket の実行先 | 対象 | 到達点 | 制約 / 判定 |
|---:|---|---|---|---|---|
| 2020 | Qiita の IonQ 実機実験 | IonQ QPU | $U_{f^{-1}}|1\rangle=|13\rangle$ | 逆モジュラー乗算の 4-qubit 部分回路 | 100 shots 中、期待する `1011` が 73 回。QPE、位数復元、因数復元は未実施 |
| 2022 | Moguel らの査読論文 | Rigetti Aspen-8 / IonQ QPU、3 simulator | Shor 回路 | 論文上は同じ回路を各バックエンドで実行 | mid-circuit measurement / reset を外しており、「一定の場合のみ動作」。バックエンド別ヒストグラムや成功率はない |
| 2024 | QInterpreter 論文 | simulator | $N=15,21,35$ | compiled Shor の複数 SDK 比較 | Braket SDK を含むが、実 QPU では試していない |
| 2025–2026 | Bagourd らの実行可能性評価（arXiv preprint） | Braket simulator / QPU transpilation | $N=15,21,35$ | simulator は成功 | 利用可能な Braket QPU への transpile は失敗。QPU 実行には到達せず |
| 2026 | Qiita の Rigetti 実機実験 | Rigetti Ankaa-3 QPU | $N=35$、$a=6,8$ | encoded order-finding | $r=2,4$ を既知として構成した compiled / encoded 回路。ブラックボックス因数分解ではない |
| 年記載なし | SchrodInteq の解説 | LocalSimulator | $N=341$、$a=32$ | $r=2$ から $11\times31$ を復元 | 軌道 $1\to32\to1$ を既知としてユニタリを簡約。実 QPUではない |

この表の「到達点」は、著者が `Shor` と呼んでいるかどうかではなく、公開された回路、実行先、出力、
後処理からこちらで分類したもの。

---

## 3. AWS 公式の実装 — $N=15$ の simulator 実行

[Amazon Braket Algorithm Library の公式 notebook](https://github.com/amazon-braket/amazon-braket-algorithm-library/blob/main/notebooks/textbook/Shors_Algorithm.ipynb)
は、$N=15$、$a=7$ の回路を `LocalSimulator` と SV1 で各 1000 shots 実行し、因数 3 と 5 を得ている。
Braket 上の Shor 実装例としては最も明確で再現しやすいが、**QPU 実行例ではない**。

実装上の注意もある。[`shors.py`](https://github.com/amazon-braket/amazon-braket-algorithm-library/blob/main/src/braket/experimental/algorithms/shors/shors.py)
の量子部分は `modular_exponentiation_amod15` を呼び、底も 2、7、8、11、13 に制限されている。
[unit test](https://github.com/amazon-braket/amazon-braket-algorithm-library/blob/main/test/unit_tests/braket/experimental/algorithms/shors/test_shors.py)
も $N=15$ のみを対象にしている。

notebook には 15、21、35 が動くという趣旨のコメントがあるが、量子サブルーチンが mod 15 専用なので、
**21 と 35 の一般的な Shor 実装の証拠としては採用しない**。

判定: **公式の simulator 先行事例。実 QPU の先行事例ではない。**

---

## 4. 実 QPU の先行事例

### 4.1 IonQ でモジュラー乗算の部分回路 — 2020

[Qiita の実行記録](https://qiita.com/hamiltonian/items/2bd6bcd73ca01b9b55aa)は、Amazon Braket から
IonQ 実機へ 4-qubit 回路を 100 shots 投入している。記事では「$7\times1\bmod15$」と呼んでいるが、
実装は逆演算 $U_{f^{-1}}$ なので、$|1\rangle$ に対する期待値は $|13\rangle$、Braket の表示で `1011` になる。
実機ではこれが 73 回、残りはノイズによる別のビット列だった。

記事自身が「周期を求める回路のうち、ひとつの回路を動かしたところまで」という位置づけで、
位相推定、逆 QFT、連分数、gcd は実施していない。

判定: **Braket から Shor 関連回路を QPU に送った明確な事例。ただし部分回路。**

### 4.2 Aspen-8 と IonQ にフル回路を投入した査読論文 — 2022

Moguel らの
[“Quantum service-oriented computing: current landscape and challenges”](https://link.springer.com/article/10.1007/s11219-022-09589-y)
は、Braket 上の 3 種類の simulator と、当時利用できた Rigetti Aspen-8 / IonQ の 2 QPU に、
同一の Shor 回路を投入したと報告している。

ただし、当時のデバイスで扱えない mid-circuit measurement と reset はコードから外されている。
論文自身も、修正後の実装は特定の場合にしか動作しないとしている。また、公開本文には
バックエンド別のヒストグラム、因数復元率、task ID、raw counts がなく、成功を第三者が監査しにくい。

判定: **査読済みの QPU 実行報告として重要。ただし再現可能な end-to-end 成功例とまでは確認できない。**

同論文にある D-Wave の因数分解は量子アニーリングによる定式化で、Shor ではない。

### 4.3 Rigetti Ankaa-3 の encoded order-finding — 2026

[Qiita の実験記録](https://qiita.com/kaminuma/items/acdcb47a11672d99d7d6)は、2026-01-30〜31 に
`us-west-1` の Rigetti Ankaa-3 で $N=35$ の order-finding を実行している。

| 底 | 既知の位数 | 規模 | shots | 公開された結果 |
|---:|---:|---:|---:|---|
| $a=6$ | $r=2$ | 3 qubits、論理 2Q gate 2 | 3 回 × 400 | support mass $96.6\pm1.2\%$、global な $r$ 推定 3/3 |
| $a=8$ | $r=4$ | 5 qubits、論理 2Q gate 8 | 5 回 × 400 | support mass $47.6\pm2.2\%$、global 3/5、diagnostic 5/5 |

これは実 QPU 上で周期に対応する信号を観測した、かなり具体的な事例。ただし記事が明記する通り、
既知の周期と軌道から作った **compiled / encoded** 回路であり、未知の $r$ を汎用モジュラー乗算から求める
ブラックボックス因数分解ではない。記事からリンクされた実装リポジトリは調査時点で公開アクセスできず、再現性にも制限がある。

判定: **Braket QPU 上の有力な order-finding 実験。一般的な Shor の成功とは分けて記録する。**

---

## 5. simulator と移植性の先行研究

### 5.1 QInterpreter — compiled Shor の SDK 横断比較

2024 年の査読論文
[“Unleashing quantum algorithms with QInterpreter”](https://pmc.ncbi.nlm.nih.gov/articles/PMC11623003/)
は、$N=15,21,35$ の compiled Shor 回路を Qiskit、Cirq、Amazon Braket などへ変換して実行している。
Braket SDK 1.36.4 を使った先行実装として参考になる一方、論文はアクセス上の理由から
**実量子デバイスでは試していない**と明記している。

### 5.2 $N=341$ の LocalSimulator 例

[SchrodInteq の解説](https://schrodinteq.github.io/awsbraketshor/)は、$N=341$、$a=32$ を Braket の
`LocalSimulator` で動かし、$r=2$ から $11\times31$ を得ている。

ただし $1\to32\to1$ という軌道をあらかじめ使い、制御ユニタリを極小の回路へ置き換えている。
数 $N$ が大きいことは、汎用のモジュラー指数演算を実装した証拠にはならない。

### 5.3 Braket QPU への transpile に失敗した実験

Bagourd らの arXiv preprint
[“Practical Challenges in Executing Shor’s Algorithm on Existing Quantum Platforms”](https://arxiv.org/abs/2512.15330)
は、$N=15,21,35$ の回路を複数プラットフォームで評価している。Qiskit–Braket provider 経由では
simulator 実行に成功した一方、利用可能な Braket QPU への transpile は、回路深さ、native gate、結合性の制約により失敗したと報告している。

これは成功例ではないが、**教材用 simulator 回路をそのまま実 QPU に載せられるわけではない**ことを示す直接的な資料になる。

AWS の
[Hybrid Jobs 開発者ガイド](https://docs.aws.amazon.com/braket/latest/developerguide/hybrid.html)
も、Shor のような純粋量子アルゴリズムは数千〜数百万の演算を必要とし、現在の NISQ デバイスでは
実用的でないという位置づけをしている。

---

## 6. このプロジェクトへの含意

### 6.1 言ってよいこと

このプロジェクトの実機結果は、次のように表現するのが妥当。

> Amazon Braket の QPU 上で、既知の周期・因数・軌道をモジュラー乗算オラクルの合成には使わない
> $N=15$ 専用 order-finding 回路を実行し、既知の精度設定 $t=2$ を明示した上で、
> 理想同時分布との距離と support mass を評価した。

ただし、現在の $N=15,t=2$ 実験は [最初の実機実行ページ](First-Hardware-Run-on-IQM-Garnet)で確認した通り、
count register のコヒーレンスを検証できず、因数分解の実験でもない。

### 6.2 避ける表現

- 「Amazon Braket で初めて Shor を実行した」
- 「実 QPU で $N=15$ の因数分解に成功した」
- `compiled` 回路から因数が出たことを、未知の問題を解いた証拠として扱う
- 因数復元率だけで量子信号を評価する

先行例の不存在を完全に証明することはできないため、比較するときは**「今回確認した公開範囲では」**と限定する。

### 6.3 公開時に残すべき情報

後発の比較可能性を上げるため、実験記録には次を残す。

- $N$、$a$、count qubit 数 $t$
- $r$、因数、軌道を回路合成に使ったか
- logical / native gate 数、回路深さ、物理 qubit の配置
- デバイス、リージョン、実行日時、校正スナップショット
- shots、費用、raw counts、task ARN（必要なら account ID を伏せる）
- ideal / noisy simulator / QPU の各分布
- TVD、Hellinger fidelity、support mass と、有限 shots の不確かさ
- 連分数・gcd の後処理条件、および一様乱数ベースライン

---

## 7. まとめ

Amazon Braket には、Shor の**教材実装、シミュレータ実行、QPU 上の部分回路、compiled order-finding、
フル回路の QPU 投入報告**まで先行事例がある。

それでも、公開情報だけから強く確認できる範囲は限られる。今回の調査では、未知の周期を埋め込まない回路を
Braket QPU で end-to-end に実行し、raw counts と後処理を伴って因数復元を再現できる先行例は見つからなかった。
この空白を狙うなら、「因数が出た」ではなく、**何を事前知識として回路に入れ、どの量子信号を測り、
どこまで第三者が再現できるか**を成果の中心に置く必要がある。

---

## 参考資料

- [Amazon Braket Algorithm Library: Shor's Algorithm notebook](https://github.com/amazon-braket/amazon-braket-algorithm-library/blob/main/notebooks/textbook/Shors_Algorithm.ipynb)
- [Amazon Braket Algorithm Library: `shors.py`](https://github.com/amazon-braket/amazon-braket-algorithm-library/blob/main/src/braket/experimental/algorithms/shors/shors.py)
- [Moguel et al., “Quantum service-oriented computing: current landscape and challenges”](https://link.springer.com/article/10.1007/s11219-022-09589-y)
- [Amazon Braket の IonQ 実機で Shor 関連回路を動かした記録](https://qiita.com/hamiltonian/items/2bd6bcd73ca01b9b55aa)
- [Rigetti Ankaa-3 で $N=35$ の encoded order-finding を行った記録](https://qiita.com/kaminuma/items/acdcb47a11672d99d7d6)
- [Sanchez-Ledesma et al., “Unleashing quantum algorithms with QInterpreter”](https://pmc.ncbi.nlm.nih.gov/articles/PMC11623003/)
- [SchrodInteq: Shor's algorithm using Amazon Braket](https://schrodinteq.github.io/awsbraketshor/)
- [Morales et al., “Practical Challenges in Executing Shor’s Algorithm on Existing Quantum Platforms”](https://arxiv.org/abs/2512.15330)
- [Amazon Braket Developer Guide: When to use Amazon Braket Hybrid Jobs](https://docs.aws.amazon.com/braket/latest/developerguide/hybrid.html)
