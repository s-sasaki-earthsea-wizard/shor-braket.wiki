# 反復 QPE と TVD の床 — 方式は λ を動かさず、閾値は shots で決まる

このページでは 2 つのことを数字で確かめる。ひとつは、IQM Garnet / Emerald が持つ feed-forward
（`measure_ff` / `cc_prx`）で組んだ**反復 QPE**が、標準 QPE より周期 4 の信号を多く残すか。もうひとつは、
合否判定に使う **TVD の閾値**を、有限 shots の揺らぎを踏まえてどう置くべきか。どちらも校正データ付きの
`LocalEmulator` と密度行列の厳密計算だけで、AWS リソースは使わず費用はゼロ。

**これも因数分解の実験ではない。** 回路は前のページ（[N=15 を QPU 互換回路で](Shor-N15-on-Local-Emulator)）と同じ
swap network オラクル（N=15 専用分解）と $t = 2$（$r \le 4$ を知った上での選択）で、手掛かりの量は変えていない。

## 結論

1. **反復 QPE は $t = 2$ では λ を動かさない。** Emerald constant 0.70 vs 0.73、Garnet constant 0.53 vs 0.54。
   SWAP の本数は Fredkin ゲートの三角形要求で決まり、count register の数には依存しない
2. **TVD の閾値は生値では置けない。** 完璧な装置でも 1,000 shots では TVD ≈ 0.049 になる。判定は
   「理想は厳密分布で TVD < 10⁻⁹、実機は λ ≥ 0.5」の 2 段構えにする
3. **SDK の feed-forward シミュレーションはノイズを落とす。** 反復 QPE の数字は deferred measurement 変換の
   厳密計算で出した（[issue #14](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/14)）

## 条件

| 項目 | 値 |
|---|---|
| 問題 | $N = 15$、$a = 7$、$t = 2$、work 4 qubit |
| 方式 | 標準 QPE（count 2 qubit、逆 QFT）と反復 QPE（count 1 qubit + 記録用 1 qubit、feed-forward） |
| oracle | `generic-constant` と `generic-repeated`（前ページと同じ） |
| デバイス | IQM Garnet / IQM Emerald（feed-forward あり）。AQT IBEX Q1 は `measure_ff` / `cc_prx` が無く反復 QPE は拒否 |
| 校正 | Garnet 9/13 16:28 UTC、Emerald 9/13 05:12 UTC、IBEX Q1 9/8 17:27 UTC（前回と同じスナップショット） |
| 厳密分布 | `braket_dm`、校正ノイズ（1q depolarizing、2q depolarizing、読み出し bit-flip）。反復 QPE は deferred measurement 変換 |
| 標本 | 厳密分布からの多項サンプリング（4,000 shots）。標本床の解析は 500〜20,000 shots × 200 回 |
| 費用 | 0.00 USD。AWS リクエストなし |

---

## 1. λ とは何か — 64 マスの絵で

測定結果は count 2 bit + work 4 bit の 6 bit、つまり 64 通り。理想の回路では、そのうち **16 通り**
（$y \in \{0,1,2,3\}$ × work $\in \{1, 7, 4, 13\}$ の組）だけが各 $1/16$ で出て、残り 48 通りは確率 0 になる。
これが「周期 4 の構造」で、ノイズはこの 16 マスから残り 48 マスへ確率を漏らしていく。完全に壊れると
64 マス一様（各 $1/64$）になる。

2 つの分布の差は **TVD**（総変動距離、64 マスの確率差の絶対値の和の半分）で測る。理想と一様の TVD は

$$
\mathrm{TVD}(\text{理想}, \text{一様}) = \tfrac12\left[16 \cdot \left(\tfrac{1}{16} - \tfrac{1}{64}\right) + 48 \cdot \tfrac{1}{64}\right] = 0.75
$$

なので、観測分布と理想の TVD を 0.75 で割って 1 から引いたものが**信号残存率 λ**。λ = 1 が理想、λ = 0 が一様。
「観測 = λ × 理想 + (1 − λ) × 一様」という混合モデルの λ と同じ値になる。

もうひとつの見方は**サポート質量**。理想の 16 マスに落ちた確率の合計 $m$ は、理想で 1、一様で $1/4$ だから
$\lambda = (m - 1/4)/(3/4)$。こちらは測定回数に線形なので、有限 shots でも平均が真値からずれない（§4）。

## 2. 標準 QPE と反復 QPE — 何が同じで何が違うか

どちらも 2 段階からなる。

1. count qubit を $|+\rangle$ にして、それを制御にして work register に $\times 4 \bmod 15$、$\times 7 \bmod 15$ を掛ける（制御付き乗算）
2. count qubit の位相を読み出す

標準 QPE は count qubit を 2 個用意し、読み出しに逆 QFT（H、2 つの count qubit 間の制御位相 1 個、H）を使う。
反復 QPE は count qubit を 1 個にして、

- ラウンド 0: H → 制御 $\times 4$ → H → `measure_ff`（$y$ の下位 bit）→ `cc_prx(π, 0)` で $|0\rangle$ に能動リセット
- ラウンド 1: H → 制御 $\times 7$ → 下位 bit が 1 なら $R_z(-\pi/2)$（`cc_prx(π, 0)` と `cc_prx(π, -π/4)` の対）→ H → 測定（上位 bit）

とする。count qubit 間の量子ゲートが古典の条件分岐に置き換わるだけで、**制御付き乗算は一切変わらない**。

実機で組むための細部が 3 つ。

- **中間測定の結果はタスク結果に返らない**（Braket 開発者ガイド）。ラウンド 0 の結果を `cc_prx(π, 0)` で記録用 qubit に
  コピーして最終測定で読む。記録用 qubit は 2 qubit ゲートに参加しないので、カプラ不要で読み出し忠実度だけで選べる
- 制御元は 1 qubit に限られ、制御は同一 qubit グループ内。グループはオフラインで検査できない
- `cc_prx` 対で $R_z$ を作る恒等式 $\mathrm{prx}(\pi, \varphi_2)\,\mathrm{prx}(\pi, \varphi_1) = -R_z(2(\varphi_2 - \varphi_1))$ は数値で確認した

---

## 3. 結果 — 反復 QPE は λ を動かさない

![誤り予算 B と信号残存率 λ。矢印が標準から反復へ](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/iterative-qpe/01_methods_budget_vs_signal.png)

| デバイス | oracle | 方式 | 配置（物理 qubit） | SWAP | 2q | 誤り予算 B | exp(−B) | TVD | **λ** |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| Emerald | constant | 標準 | 34=c1 33=c0 40=w3 25=w2 41=w1 32=w0 | 15 | 91 | 0.396 | 0.67 | 0.205 | **0.727** |
| Emerald | constant | 反復 | 33=c0 39=c1(記録) 32=w3 34=w2 41=w1 25=w0 | 15 | 89 | 0.418 | 0.66 | 0.225 | **0.700** |
| Emerald | repeated | 標準 | | 25 | 161 | 0.707 | 0.49 | 0.344 | 0.541 |
| Emerald | repeated | 反復 | 29=c0 39=c1 28=w3 20=w2 37=w1 21=w0（30 経由） | 31 | 177 | 0.720 | 0.49 | 0.355 | 0.527 |
| Garnet | constant | 標準 | 10=c1 15=c0 18=w3 20=w2 14=w1 19=w0（16 経由） | 14 | 88 | 0.736 | 0.48 | 0.344 | **0.541** |
| Garnet | constant | 反復 | 15=c0 4=c1(記録) 20=w3 18=w2 16=w1 19=w0（10, 11, 14 経由） | 15 | 89 | 0.734 | 0.48 | 0.355 | **0.526** |
| Garnet | repeated | 標準 | | 31 | 179 | 1.228 | 0.29 | 0.492 | 0.344 |
| Garnet | repeated | 反復 | 15=c0 4=c1 20=w3 11=w2 16=w1 19=w0 | 23 | 153 | 1.176 | 0.31 | 0.481 | 0.359 |
| IBEX Q1 | 両方 | 反復 | — | | | | | | ❌ feed-forward なし |

標準 QPE の行は前ページの値をそのまま再現している。反復 QPE の 4 点も $\lambda \approx e^{-B}$ の曲線に乗り、
10 点で予測式が成り立つ。差は ±0.03 で、貪欲ルータの当たり外れの範囲。

**なぜ動かないか。** 制御付き乗算は Fredkin ゲート（制御付き SWAP）で、これは count qubit $c$ と work qubit の対
$w_i, w_j$ の**3 つが互いに隣接**していないと SWAP 無しで打てない。IQM の正方格子は二部グラフで三角形を持たないから、
Fredkin 1 個ごとに SWAP が必ず入る。count qubit が 2 個でも 1 個でもここは同じ。反復 QPE で消えるのは逆 QFT の
制御位相 1 個（CNOT 2 枚、論理 2q ゲート 46 → 44）だけで、代わりに中間測定の読み出し誤り 1 回と `cc_prx` 4 枚が
B に乗る（+0.02）。差し引きゼロになる。

反復 QPE の本来の利点は「$t$ を増やしても qubit が増えない」ことだが、$N = 15$、$a = 7$ は位数 4 で $t = 2$ が
位相を厳密に表すため、$t \ge 3$ のラウンドは恒等（何もしない）になる。利点が出る場面が無い。
**λ を上げる手段は機械の忠実度と SWAP を減らす配置であって、QPE の方式ではない。** 実機の予算を反復 QPE に
使わずに済んだ、という意味では安い結論だった。

---

## 4. TVD の床 — 完璧な装置でも TVD は 0 にならない

![標本 TVD と λ 推定量の shots 依存](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/iterative-qpe/02_sampling_sweep.png)

量子回路の出力**分布**は決定的で、shots = 0 の厳密計算なら小数点以下 15 桁まで再現できる。非決定的なのは
Born 則で 1 回 1 回の測定結果が確率的に出るところで、有限 shots のヒストグラムはその揺らぎを持つ。
理想分布そのものから $n$ shots 引いた標本と理想分布の TVD の平均が**標本床**:

| shots | 500 | 1,000 | 2,000 | 4,000 | 10,000 | 20,000 |
|---|---:|---:|---:|---:|---:|---:|
| TVD の平均 | 0.069 | 0.049 | 0.035 | 0.024 | 0.015 | 0.011 |
| 97.5 パーセンタイル | 0.096 | 0.070 | 0.047 | 0.034 | 0.021 | 0.015 |

近似式 $\sum_i \sqrt{p_i(1-p_i)/(2\pi n)}$ がモンテカルロと 3 桁一致する（各マスの偏差 $\sqrt{p(1-p)/n}$ の
平均絶対値が $\sqrt{2/\pi}$ 倍、TVD はその和の半分）。だから「TVD < 0.01 なら合格」のような固定の閾値は、
完璧な装置でも 1,000 shots では落ちる。

**λ の偏り。** ノイズ付き分布（λ ≈ 0.3〜0.7）と理想分布の TVD は、500 shots でも平均が厳密値 ±0.006 に収まり、
事実上偏らない。理想サポート上のマスのずれ $1/16 - p_i \approx 0.02$ が標本の揺らぎ $\approx 0.005$ より大きく、
サポート外のマスは $|\hat p_i - 0|$ で線形だから。TVD 由来の λ が上に偏るのは λ → 1、つまり理想シミュレータを
検証する場面だけ。サポート質量由来の λ は counts に線形で不偏、標準誤差は $\sqrt{m(1-m)/n}\,/\,0.75$:

| shots | 500 | 2,000 | 20,000 |
|---|---:|---:|---:|
| λ の標準誤差（Emerald constant） | ±0.026 | ±0.013 | ±0.004 |

---

## 5. SDK で分かったこと

- **エミュレータのノイズモデルは `measure_ff` / `cc_prx` にノイズを付けない**（実験的演算子で、モデルが知らない）。
  中間測定は最終測定と同じ読み出し誤りを持ち、`cc_prx` は `prx` と同じパルスなので、同じ校正値から読み出し
  bit-flip と 1q depolarizing を手で挿した。「手で足す」はエミュレータ自身のレシピを飛ばされた演算子に適用したもので、
  勝手に決めた数字は無い
- **feed-forward 回路の shot 毎シミュレーションはノイズを落とす。** `braket_dm` 直接でも `LocalEmulator.run` でも、
  最初の中間測定より後のノイズが種類を問わず無視され、λ が「読み出し誤りだけ」の値（Emerald 0.93、厳密 0.78）に
  張り付く。最小再現は [issue #14](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/14)。
  （2026-09-30 訂正: 初版の「1 qubit depolarizing はどこでも落ちる」はビット列の読み違いで、中間測定より前のノイズは効く）
  数字は deferred measurement 変換（`measure_ff` → 補助 qubit への CNOT、`cc_prx` → 補助 qubit を制御とする
  2 qubit ユニタリ）で通常の回路に書き換えて厳密計算した。SDK 経路の実行は診断として記録だけ残す
- **制御修飾子の制御が先頭以外の軸にあると、小さな回路ではゲートが黙って消え、大きな回路では例外で落ちる**
  （`braket_sv` / `braket_dm` とも、[issue #15](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/15)）。
  2 qubit ユニタリで回避。2026-09-30 に範囲を訂正した（初版は「`braket_dm` の large カーネルで末尾軸の制御が例外」）。
  このリポジトリは制御修飾子を使っていないので、過去の結果に影響は無い
- 実機は中間測定の結果を返さない。制御元は 1 qubit、同一 qubit グループ内、verbatim 必須

これらは issue #8（validated レコードと投入ゲート）に効く。feed-forward 回路については `LocalEmulator.validate` は
使えるが `run` の数字は記録に使えない。

---

## 6. 決定（2026-09-14、issue #7）

| # | 項目 | 決定 |
|---|---|---|
| 1 | 反復 QPE | 比較軸としてコードに残すだけ。既定は標準 QPE |
| 2 | 投入ゲートの判定 | エミュレーションの厳密 λ で判定。誤り予算 B は目安として表示 |
| 3 | 合格線 | λ ≥ 0.5 で合格。標本のサポート質量由来 λ > 3 × 標準誤差で「信号あり」を別に記録。位数復元率は使わない |
| 4 | ノイズ無しシミュレータ | 厳密 TVD < 10⁻⁹ かつ 標本 TVD ≤ 1.5 × 標本床。両方を記録 |
| 5 | DM1 | 必須にしない |
| 6 | SDK のバグ | まずリポジトリの issue #14 / #15 に記録。upstream 報告は本題の実験の後（2026-09-30: #15 は修正 PR、#14 は issue で報告する） |

現状をこの基準に当てると、Emerald constant（λ 0.70〜0.73）は合格、Garnet constant（0.53〜0.54）はぎりぎり合格、
IBEX Q1 constant（0.39）と repeated 全部は不合格。

## 再現

```bash
make setup
make emulate-n15-iterative                                   # 3 機 × 2 oracle × 2 方式、4,000 shots
make emulate-n15-iterative N15_DEVICE=emerald N15_ORACLE=generic-constant N15I_SHOTS=20000
```

結果は `runs/raw/n15-iterative-<timestamp>/` に `result.json`、`report.md`（上の表と SDK 診断表）、`circuits/*.qasm`、
`figures/`。関連: [PR #13](https://github.com/s-sasaki-earthsea-wizard/shor-braket/pull/13)、
[issue #7](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/7)、
[docs/02 §2.6](https://github.com/s-sasaki-earthsea-wizard/shor-braket/blob/main/docs/02-architecture.md)。
