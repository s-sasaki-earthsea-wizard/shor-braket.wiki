# 図で追うShorのアルゴリズム — 15 = 3 × 5

このページでは、ローカル参照回路が $N=15$ を因数分解する過程を、実際のシミュレーション結果に沿って追う。
量子回路が直接「3と5」を出力するのではなく、モジュラー累乗の**周期（位数）**を見つけ、
最後に古典計算が周期を因数へ変換するところが要点である。

## このrunの条件

| 項目 | 値 |
|---|---:|
| 合成数 $N$ | 15 |
| 底 $a$ | 7 |
| count register | 8 qubits（ $Q=2^8=256$ ） |
| work register | 4 qubits |
| 合計 | 12 qubits |
| backend | Braket LocalSimulator `braket_sv` |
| shots | 1,000 |
| AWS request / ローカル費用 | なし / 0.00 USD |
| 厳密同時分布TVD | $3.33\times10^{-16}$ |
| 1,000 shotsの同時分布TVD | 0.060 |
| 結果 | $r=4,\quad 15=3\times5$ |

使用した回路は密行列oracleによる**ローカル参照実装**であり、`qpu_eligible=false`である。
QPU互換回路は可逆ゲートから別に実装する。

---

## 0. 全体像 — 量子計算が担当するのは周期発見

![Shorの古典・量子処理の全体フロー](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/01_algorithm_overview.png)

処理は次の6段階に分かれる。黄色が古典処理、青色が量子処理である。

1. $N=15$ と底 $a=7$ を選び、$\gcd(7,15)=1$ を確認する
2. Hadamardゲートで指数 $x$ の重ね合わせを作る
3. $f(x)=7^x\bmod15$ を計算し、count/work registerをもつれさせる
4. 逆QFTで周期情報を測定可能なピークへ変換する
5. count registerから $y$ を測定する
6. 連分数とgcdを使い、位数 $r$ から因数3と5を得る

$\gcd(a,N)\gt1$ なら、この最初の古典計算だけで因数が見つかる。その場合は量子回路を実行する必要がない。

---

## 1. 二つの量子レジスタ

![count registerとwork registerの回路構成](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/02_quantum_circuit.png)

count registerは指数 $x$ を表し、最初は8 qubitsすべてが $|0\rangle$ にある。
Hadamardゲートにより、$0$ から $255$ までの指数を同じ振幅で含む状態を作る。

$$
\frac{1}{\sqrt{256}}\sum_{x=0}^{255}|x\rangle|1\rangle
$$

次にモジュラー累乗oracle $U_f$ が

$$
|x\rangle|1\rangle\longmapsto|x\rangle|7^x\bmod15\rangle
$$

と変換する。逆QFTはcount registerだけに作用し、最後にcount registerを測定して古典値 $y$ を得る。

この図の $U_f$ は数式を忠実に検証するための密行列である。実機へ送るには、対象QPUが扱える
1 qubit / 2 qubitゲートへ分解した別回路が必要になる。

---

## 2. モジュラー累乗に隠れた周期

![7の冪を15で割った余りが周期4で繰り返す図](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/03_modular_period.png)

$7^x\bmod15$ を古典的に並べると次のようになる。

| $x\bmod4$ | $7^x\bmod15$ |
|---:|---:|
| 0 | 1 |
| 1 | 7 |
| 2 | 4 |
| 3 | 13 |
| 4 | 1へ戻る |

最小の正整数 $r$ で $7^r\equiv1\pmod{15}$ となるのは $r=4$ である。
この $r$ を**7のmod 15における位数**と呼ぶ。実際のShorのアルゴリズムでは、
この答えを先に使わず、量子位相推定によって測定値から $r$ を復元する。

---

## 3. 量子状態はどう変わるか

![Hadamard、モジュラー累乗、逆QFT後の同時確率ヒートマップ](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/04_quantum_state_evolution.png)

横軸はcount registerの値、縦軸はwork registerの値、色は二つのレジスタの同時確率を表す。

### A. Hadamard後

count registerは0から255まで一様で、work registerはまだ1のままである。

### B. モジュラー累乗後

$x\bmod4$ に応じてwork registerが`1, 7, 4, 13`へ移る。
黄色い縦線が4列ごとに繰り返され、周期4の縞として見える。

### C. 逆QFT後

周期の情報がcount registerの`0, 64, 128, 192`へ集中する。
この位置は次の式で得られる。

$$
y=s\frac{Q}{r}=s\frac{256}{4}\quad(s=0,1,2,3)
$$

ヒートマップが示すのは測定確率である。振幅が持つ複素位相そのものは色に含めていない。

---

## 4. 逆QFTのピークを測定する

![逆QFT後の理想確率と1000 shotsの測定頻度](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/05_measurement_peaks.png)

青線はshots=0で求めた厳密なcount register周辺分布で、4ピークはそれぞれ確率 $1/4$ である。
橙色の点は同じ回路を1,000 shots測定した頻度であり、有限回の標本なので $1/4$ の周りで揺れる。

このrunではcount registerを集計すると次の結果になった。

| 測定値 $y$ | 回数 | 頻度 | $y/256$ | 後処理 |
|---:|---:|---:|---:|---|
| 0 | 237 | 0.237 | 0 | 周期の分母を得られない |
| 64 | 263 | 0.263 | $1/4$ | 位数候補4 |
| 128 | 237 | 0.237 | $1/2$ | 分母2の倍数を検証し、位数4 |
| 192 | 263 | 0.263 | $3/4$ | 位数候補4 |

ここで表示した回数はcount registerだけを合計した値である。レポートのTVD 0.060は、
work registerも含む16状態の**同時分布**に対して計算している。
`y=0`は情報を与えないが、他の3ピークからは位数4を復元できる。

---

## 5. 測定値を3と5へ変換する

![64という測定値から連分数、位数、gcdを経て3と5を得る図](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/06_classical_postprocessing.png)

図では有効な測定値の一つ $y=64$ を使っている。

1. 位相を $64/256=1/4$ と読む
2. 連分数近似の分母 $q=4$ を位数候補にする
3. $7^4\bmod15=1$ を確認し、$r=4$ と確定する
4. $r$ が偶数なので $x=7^{r/2}\bmod15=7^2\bmod15=4$ を計算する
5. $x$ は $1$ でも $-1\equiv14\pmod{15}$ でもないため、二つのgcdを計算する

$$
\gcd(4-1,15)=\gcd(3,15)=3
$$

$$
\gcd(4+1,15)=\gcd(5,15)=5
$$

したがって、

$$
\boxed{15=3\times5}
$$

を得る。量子回路が返したのは測定値 $y$ であり、3と5への変換は古典後処理が担当している。

---

## 6. 位数が得られても因数分解に使えない例

![N=6では半冪がマイナス1になり棄却される図](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-walkthrough/07_n6_rejection.png)

$N=6,a=5$ では位数 $r=2$ を得られるが、

$$
5^{r/2}=5\equiv-1\pmod6
$$

となる。二つのgcdのうち一方は $N$ 自身となり、標準的なShorの成功条件を満たさない。
そもそも6は偶数なので、量子回路の前処理だけで因数2が分かる。
このプロジェクトではN=6を成功例として扱わず、棄却経路を確認する回帰ケースとして残している。

---

## 7. 再現方法と成果物

リポジトリの`feature/docker-local-simulator`ブランチで次を実行する。

```bash
make setup
make sim N=15 A=7 T=8 SHOTS=1000
```

`runs/raw/local-n15-a7-*/`へ次が出力される。

- `result.json`: 回路、厳密分布、測定結果、TVD、位数候補、費用概算
- `walkthrough.html`: ブラウザで順番に読める日本語教材
- `walkthrough.md`: Markdown版の解説
- `figures/*.svg`: 拡大や文書掲載向けのベクター図
- `figures/*.png`: Wikiやスライドへ貼り付けやすい画像

このページの図は2026-09-14にcommit
[`a8d990d`](https://github.com/s-sasaki-earthsea-wizard/shor-braket/commit/a8d990dd0d39eb296d8e868caaffc5372f3ed50d)
から生成した。回路hashは
`sha256:f0cd1c119a975c846b1943378be1b4bc73017bf524cbf84dfa4af61d24a63f6c`。
shotsによる橙色の標本頻度はrunごとに変わるが、shots=0の厳密分布と4本のピーク位置は変わらない。

## 関連ページ

- [実行フローと費用ガードレール](Execution-Workflow-and-Cost-Guardrails)
- [デバイス比較](Device-Comparison)
- [N=6の縮退ケース](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/feature/docker-local-simulator/docs/01-why-n6-is-degenerate.md)
