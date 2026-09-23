# N=15 を QPU 互換回路で — 手掛かりとゲート数と信号の残存

> **2026-09-23 追記。** 実機（IQM Garnet、3000 ショット）で測ると λ は 0.272 ± 0.012 で、このページの予測 0.54 を大きく
> 下回った。主因はエミュレータに無い待機 qubit の T1/T2 減衰だった。また §4 の「同時分布が効いている」は読み違いで、
> **$t = 2$ では理想の同時分布が count をデコヒーレンスさせた分布と一致するので、λ は乗算ネットワークの忠実度しか測っていない。**
> 詳しくは [実機で最初の 3000 ショット](First-Hardware-Run-on-IQM-Garnet)。

このページでは、$N = 15$ の位数発見回路を 1 qubit / 2 qubit ゲートだけで組み、IQM Garnet / IQM Emerald /
AQT IBEX Q1 の校正データを持つ `LocalEmulator` で走らせて、**周期 4 の信号がどれだけ残るか**を測る。
AWS リソースは使わず、費用はゼロ。校正データは前回コミットしたスナップショットをそのまま使う。

**これは因数分解の実験ではない。** 回路を短くするために 2 つの「手掛かり」を使っている。

1. **N の構造。** $15 = 2^4 - 1$ なので「2 倍 = 4 bit の巡回シフト」になり、モジュラー乗算が swap と NOT だけで組める。
   一般の $N$ なら可逆加算器と比較器で数千ゲートになる。位数 $r$ は使っていないが、N=15 専用のコンパイルである
2. **$t = 2$。** count register を 2 qubit にすると位相 $s/4$ が厳密に表せて恒等ゲートも出ないが、
   これは $r \le 4$ を知った上での選択。教科書値は $t = 2n + 1 = 9$

だからここで見るのは「手掛かりで回路を短くしたとき、校正ノイズの下で周期の構造がどれだけ残るか」であり、
プロジェクトの分類では `generic-constant` オラクル、記録には「N=15 専用分解」と明記する。
比較群として `generic-repeated`（$U_{7^2}$ を $U_7$ 2 回で作る。同じ写像で 2 倍のゲート）も走らせ、
「使った手掛かり → ゲート数 → 残る信号」を同じ機械で並べる。

## 条件

| 項目 | 値 |
|---|---|
| 問題 | $N = 15$、$a = 7$、$t = 2$、work 4 qubit、合計 6 qubit |
| oracle | `generic-constant`（$c_j = a^{2^j} \bmod 15$ を古典計算、swap network で乗算）と `generic-repeated` |
| backend | `braket_dm` + 校正ノイズ（1q depolarizing、readout bit-flip、2q depolarizing） |
| shots | 20,000（厳密なノイズ付き分布も別途計算するので、shots は確認用） |
| 校正 | Garnet 9/13 16:28 UTC、Emerald 9/13 05:12 UTC、IBEX Q1 9/8 17:27 UTC（前回と同じスナップショット） |
| 費用 | 0.00 USD。AWS リクエストなし |

---

## 1. 回路 — 乗算が swap になる理由

![t=2 の QPE 回路と swap network オラクル](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/01_logical_circuit.png)

4 bit の値 $x$ に対して $2x \bmod 15$ は「左に 1 bit 巡回シフト」に等しい（$15 = 1111_2$ なので、あふれた最上位 bit が
最下位に戻る）。したがって

$$
4x \bmod 15 = \text{rot}_2(x),\qquad
8x \bmod 15 = \text{rot}_3(x),\qquad
7x \bmod 15 = -8x \bmod 15 = \overline{\text{rot}_3(x)}
$$

で、$7x$ は「3 bit 回転してから全 bit を反転」になる（$15 - y$ は $y$ の bit 反転）。
軌道 $1 \to 7 \to 4 \to 13 \to 1$ で確かめると、$0001 \to 1000 \to \overline{1000} = 0111 = 7$ となる。

制御付きにすると、回転は制御 SWAP（Fredkin）、反転は CNOT になる。

| 制御 qubit | 乗数 | 構成 | CNOT 換算 |
|---|---|---|---:|
| c1（$2^1$） | $7^2 = 4$ | Fredkin × 2 | 16 |
| c0（$2^0$） | $7$ | Fredkin × 3 + CNOT × 4 | 28 |
| 逆 QFT | — | H、制御位相 $-\pi/2$（CNOT 2）、H | 2 |
| 合計 | | | **46** |

Fredkin は CNOT・Toffoli・CNOT、Toffoli は標準の 6 CNOT 分解。`generic-repeated` は c1 側を $U_7$ 2 回にして **86**。
逆 QFT は最後の bit 反転 swap を省き、測定値の bit 順を逆に読む。
論理回路の正しさは $t = 2, 3, 4$ で参照回路の同時分布と突き合わせ、TVD が $10^{-15}$ 台であることを確認した
（$t = 2$ は同時分布が 16 状態一様で QFT の向きを検出できないため、$t = 4$ での一致が本命）。

---

## 2. パイプライン — 論理回路が実機の形になるまで

![論理回路からエミュレータまでの 5 段階](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/00_pipeline.png)

1. **配置とルーティング。** SDK にルータは無いので、貪欲な自前ルータを書いた。2 qubit ゲートの両端が
   隣接していなければ最短経路に沿って SWAP を挿入する。配置は「コンパクトな 6 qubit の近傍」ごとに全 720 通りの
   割り当てを試し、後述の誤り予算が最小のものを採る
2. **ネイティブ化。** IQM は `prx` / `cz`、AQT は `prx` / `xx` / `rz`。Z 回転は仮想 Z として
   後続の `prx` の位相 $\phi$ に畳み込む（$\mathrm{prx}(\theta,\phi)\,R_z(\alpha) = R_z(\alpha)\,\mathrm{prx}(\theta,\phi-\alpha)$）。
   `cz` は Z 回転と可換なので素通しできるが、`xx` は可換でないので AQT では直前に `rz` として吐き出す。
   末尾に残った Z 回転は Z 基底の測定に影響しないので落とし、その角度を記録に残す
3. **verbatim box に入れて検証。** 前回のページで確認した 3 つのバリデータ（ゲート・qubit・接続）を全構成が通った
4. **エミュレーション。** ノイズ付きの厳密な分布（ゲートノイズを density matrix で計算し、読み出しの bit-flip を古典的に適用）と、
   20,000 shots の標本の両方を取る

各段階で理想の同時分布との TVD が $10^{-15}$ 台に保たれることを確かめてから、エミュレータのノイズだけを乗せている。

SDK の癖を 2 つ踏んだ。`Probability` result type は昇順でない target 順を守らない（昇順で取って自分で並べ替える）。
全結合デバイスは接続グラフが空なので `ResultTypeValidator` が `Probability` の全 qubit を「存在しない」と拒否する
（解析用のノイズ付き回路はバリデータを通さず `noise_model.apply` で作る）。

---

## 3. 配置とゲート予算

![IQM Garnet 上の配置](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/02_layout_garnet.png)

![IQM Emerald 上の配置](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/02_layout_emerald.png)

![AQT IBEX Q1 上の配置](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/02_layout_ibex.png)

![ルーティング後の 2 qubit ゲート数](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/03_gate_budget.png)

| デバイス | oracle | 配置（物理 qubit = 役割） | SWAP | 2q ゲート（論理 → ネイティブ） | `prx` | 深さ |
|---|---|---|---:|---:|---:|---:|
| Garnet | generic-constant | 10=c1, 15=c0, 18=w3, 20=w2, 14=w1, 19=w0（16 を経由） | 14 | 46 → 88 | 381 | 284 |
| Garnet | generic-repeated | 10=c1, 15=c0, 20=w3, 18=w2, 16=w1, 19=w0（14 を経由） | 31 | 86 → 179 | 761 | 580 |
| Emerald | generic-constant | 34=c1, 33=c0, 40=w3, 25=w2, 41=w1, 32=w0 | 15 | 46 → 91 | 393 | 296 |
| Emerald | generic-repeated | 33=c1, 32=c0, 41=w3, 34=w2, 25=w1, 40=w0 | 25 | 86 → 161 | 689 | 584 |
| IBEX Q1 | generic-constant | 0=c1, 3=c0, 8=w3, 4=w2, 1=w1, 2=w0 | 0 | 46 → 46 | 213 | 155 |
| IBEX Q1 | generic-repeated | 0=c1, 3=c0, 8=w3, 1=w2, 4=w1, 2=w0 | 0 | 86 → 86 | 389 | 285 |

格子型の IQM では SWAP が 2 qubit ゲートをほぼ 2 倍にする。Fredkin の 3 qubit が三角形を要求するのに格子は
二部グラフで三角形を持たないため、これはルータの出来だけの問題ではない。全結合の IBEX Q1 は SWAP ゼロで、
これが ADR-0001 が「実測してから決める」と言っていた**ルーティング後の 2 qubit ゲート数の実測値**になる。

---

## 4. 同時分布 — 信号はどこに残るか

![理想とノイズありの同時分布](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/04_joint_distributions.png)

行が count register の値 $y \in \{0,1,2,3\}$、列が work register の値。理想では軌道 $\{1, 4, 7, 13\}$ の 4 列 × 4 行の
16 マスに $1/16$ ずつ乗る。ノイズは確率を 64 マス全体へ漏らすので、4 本の縦縞が薄くなり、それ以外が明るくなる。

ここで大事なのは、**count register だけの周辺分布は理想でも一様**だということ。$t = 2$ では $y$ が一様に出るのが
正解なので、ノイズで一様になっても区別がつかない（実測でも count 周辺の TVD は 0.005〜0.013）。
信号は「$y$ と work の相関」と「work が軌道の上にあること」にある。同時分布を評価指標にする決定
（[issue #6](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/6)）は、ここで効いている。

---

## 5. 信号の残存

![信号残存率と位数復元率](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/05_signal_survival.png)

信号残存率は、ノイズ付き分布を「理想分布と一様分布の混合」とみなしたときの理想側の重み

$$
\lambda = 1 - \frac{\mathrm{TVD}(p_{\text{noisy}},\, p_{\text{ideal}})}{\mathrm{TVD}(p_{\text{uniform}},\, p_{\text{ideal}})},
\qquad \mathrm{TVD}(p_{\text{uniform}}, p_{\text{ideal}}) = 0.75
$$

| デバイス | oracle | 2q ゲート | TVD（ゲートのみ） | TVD（読み出し込み） | 信号残存率 $\lambda$ | 軌道上の確率 | 位数復元率（厳密） |
|---|---|---:|---:|---:|---:|---:|---:|
| Garnet | generic-constant | 88 | 0.287 | 0.344 | 0.54 | 0.656 | 0.745 |
| Garnet | generic-repeated | 179 | 0.454 | 0.492 | 0.34 | 0.508 | 0.741 |
| Emerald | generic-constant | 91 | 0.176 | 0.205 | 0.73 | 0.795 | 0.744 |
| Emerald | generic-repeated | 161 | 0.323 | 0.344 | 0.54 | 0.656 | 0.740 |
| IBEX Q1 | generic-constant | 46 | 0.454 | 0.457 | 0.39 | 0.543 | 0.737 |
| IBEX Q1 | generic-repeated | 86 | 0.618 | 0.620 | 0.17 | 0.380 | 0.737 |

20,000 shots の標本の TVD は厳密値と 0.01 以内で一致した。

読み取れること。

- **一番短い回路が一番良いとは限らない。** IBEX Q1 は SWAP ゼロで 46 ゲートだが、2 qubit 忠実度 0.980 が効いて
  $\lambda = 0.39$。Garnet は 88 ゲートでも 0.54、Emerald は 91 ゲートで 0.73。2 qubit 忠実度 0.994〜0.997 の
  格子機が、全結合でも 0.98 のイオントラップに勝つ
- **手掛かりを 1 つ減らすと信号が半分になる。** `generic-repeated` はどの機械でも $\lambda$ が 0.5〜0.6 倍に落ちる
- **読み出しの寄与は機種で違う。** Garnet は読み出しで TVD が 0.06 増えるが、IBEX Q1 は 0.003。浅い回路では
  読み出し、深い回路では 2 qubit ゲートが支配するという前回の結論と整合する
- **位数復元率は全構成 0.74 前後で、一様乱数の 0.75 と区別がつかない。** $t = 2$ では $y \in \{1, 2, 3\}$ の
  どれからも $r = 4$ に辿り着けるので、「因数が出た」は完全に無意味。右のパネルはそれを示すためだけにある

![ゲート数と信号残存率](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/06_gates_vs_signal.png)

---

## 6. 一つの数で予測する — 誤り予算

![誤り予算と信号残存率](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/shor-n15-emulator/07_budget_vs_signal.png)

配置の選択に使った**誤り予算**は、ルーティング後の回路が触るゲートの $(1 - \text{忠実度})$ を全部足し、
測定する 6 qubit の読み出しエラーを加えた数である（SWAP は 3 ゲート、CNOT は lowering 後の `prx` 4 枚ぶんも数える）。

| 構成 | 誤り予算 $B$ | $e^{-B}$ | 実測 $\lambda$ |
|---|---:|---:|---:|
| Emerald generic-constant | 0.40 | 0.67 | 0.73 |
| Emerald generic-repeated | 0.71 | 0.49 | 0.54 |
| Garnet generic-constant | 0.74 | 0.48 | 0.54 |
| IBEX Q1 generic-constant | 0.98 | 0.37 | 0.39 |
| Garnet generic-repeated | 1.23 | 0.29 | 0.34 |
| IBEX Q1 generic-repeated | 1.82 | 0.16 | 0.17 |

$\lambda \approx e^{-B}$ が 6 点すべてで実測を少し下回る程度に合う。ノイズモデルが depolarizing だけなので当然の
帰結ではあるが、「回路を書く前に、校正値とゲート数だけで残る信号を見積もれる」というのは実用上ありがたい。

これを使うと、手掛かりを全部外した場合が見積もれる。可逆算術で組んだ一般のモジュラー乗算は N=15 でも数千ゲートで、
$B$ は 10 を軽く超える。$\lambda \approx e^{-10} \approx 5 \times 10^{-5}$。shots をいくら増やしても、
これは一様分布と区別できない。**誤り訂正なしの機械の限界はここにある**。手掛かりで $B$ を 1 以下に押し込んだときだけ、
周期 4 の縞が半分ほど見える。

---

## 7. 分かったこと、次の一手

**分かったこと**

- N=15 専用の swap network + $t = 2$ なら、3 機とも verbatim 検証を通り、Garnet / Emerald では周期 4 の構造が
  半分以上残る（$\lambda$ 0.54 / 0.73）。IBEX Q1 は 0.39
- ルーティング後の 2 qubit ゲート数は IQM で 88〜91、IBEX で 46。格子型では SWAP が支配的
- $\lambda \approx e^{-B}$。校正値とゲート数から事前に見積もれる
- 「因数が出た」は $t = 2$ で 75% の確率で偶然起きる。指標は同時分布の TVD

**分かっていないこと**

- エミュレータは T1/T2、クロストーク、リーケージを含まない。実機の $\lambda$ はこれより低い。差の大きさは実機でしか測れない
  （**2026-09-23 に測った。** Garnet で予測 0.54 → 実機 0.27。待機 qubit の T1/T2 を足すと 0.29 まで説明できた）
- 校正は毎日変わる。ここの数値は 9/13 のスナップショットに対するもの

**次の一手**（[issue #8](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/8)、別ブランチ）

1. validated レコードの発行。verbatim 回路のハッシュ、スナップショットの `capabilities_sha256`、校正日時、
   誤り予算と予測 $\lambda$ を持たせる
2. 投入側のゲート。ハッシュ一致、レコードの有効期限、Spending Limit の残額、費用表示（2,000 shots で
   Garnet 3.20 USD、Emerald 3.50 USD、IBEX Q1 47.30 USD）
3. AWS 側（[issue #3](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/3)）が終わってから SV1 → QPU

---

## 8. 再現方法と成果物

リポジトリの `main` で次を実行する。スナップショットはコミット済みなので AWS 認証は不要。

```bash
make setup
make emulate-n15                                  # 3 機 × 2 oracle、20,000 shots
make emulate-n15 N15_DEVICE=garnet N15_ORACLE=generic-constant
```

`runs/raw/n15-emulation-<timestamp>/` に `result.json`（配置、ゲート数、厳密分布と標本、指標）、
`circuits/<device>-<oracle>.qasm`（verbatim 回路の OpenQASM）、`figures/`、`report.md` が出力される。
`result.json` は `execution.class = local-emulator-n15`、`qpu_gate.qpu_eligible = false` で、validated レコードは発行しない。
