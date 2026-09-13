# LocalEmulator で実機の手前まで — 3 機の互換性と校正ノイズ

このページでは、Amazon Braket SDK の `LocalEmulator` を Docker 内で組み、実機に投げる前に何が検査でき、
校正ノイズで回路がどう崩れるかを、IQM Garnet / IQM Emerald / AQT IBEX Q1 の**実際の校正データ**で追う。
AWS リソース（S3、Budgets、Spending Limit）は一切作らず、費用はゼロ。AWS に触れたのは
読み取り専用プロファイルでの `GetDevice` 3 回だけである。

**ここで動かしたのは Shor の回路ではない。** 密行列の参照回路がエミュレータに拒否されることを確かめたうえで、
ネイティブゲートで手書きした Bell / GHZ と、深さを増やした Bell 対でノイズの効き方を測った。
QPU 互換の Shor 回路は [issue #8](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/8) で別に実装する。

## このレポートの条件

| 項目 | 値 |
|---|---|
| 実行日 | 2026-09-14（校正データの取得は 2026-09-13 23:33 UTC） |
| SDK | amazon-braket-sdk 1.127.0 / amazon-braket-default-simulator 1.40.1.post0 |
| backend | `braket_dm`（density matrix。Docker 内、ネットワーク無効） |
| shots | Bell / GHZ は 2,000、深さスイープは各点 4,000 |
| AWS リクエスト | `braket:GetDevice` × 3（読み取り専用・課金なし・Terraform 不要） |
| 費用 | 0.00 USD |
| 校正の更新時刻 | Garnet 9/13 16:28 UTC、Emerald 9/13 05:12 UTC、IBEX Q1 9/8 17:27 UTC |
| スナップショット | `devices/snapshots/{garnet,emerald,ibex}.json`。sha256 先頭 `0d16d3ad` / `a46149e9` / `8bf1e0c7` |

校正データは日々変わる。ここの数値は上記スナップショットのものであり、`result.json` にも同じハッシュが残る。

---

## 0. 実行段階と AWS の境界

![実行段階と AWS リソースが必要になる境界](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/01_execution_stages.png)

段階 1（LocalSimulator）と段階 2（LocalEmulator）はローカルで無料。段階 3 以降は S3、IAM、Budgets、
Spending Limit といった AWS リソースが要り、
[issue #3](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/3) で Terraform に追加する。
段階 2 で唯一 AWS に触れるのは校正 JSON の取得で、一度スナップショットにすれば以後はオフラインで再現できる。
このページは赤い線の左側で分かることをまとめたものだ。

---

## 1. 校正スナップショット — 3 機の素顔

`GetDevice` が返す `deviceCapabilities` には qubit 数、ネイティブゲート、接続グラフ、1 qubit / 2 qubit の忠実度、
shots 範囲、価格、実行窓が入っている。アカウント ID や資格情報は含まれないので、そのままリポジトリに置ける。

| デバイス | qubit | カプラ | ネイティブゲート | 1q RB 中央値 | 読み出し中央値 | 2q 中央値 | ノイズチャネル数 |
|---|---:|---:|---|---:|---:|---:|---:|
| IQM Garnet | 20 | 30 | `cz prx cc_prx measure_ff barrier` | 0.99931 | 0.97845 | 0.99421 | 90 |
| IQM Emerald | 54 | 85 | `cz prx cc_prx measure_ff barrier` | 0.99967 | 0.98925 | 0.99662 | 247 |
| AQT IBEX Q1 | 12 | 66 | `prx xx rz` | 0.99967 | 0.99780 | 0.98040 | 102 |

![IQM Garnet の接続グラフと校正忠実度](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/02_topology_garnet.png)

Garnet は qubit 番号が 1 から 20（0 は存在しない）。緑が 2 qubit 忠実度最良のカプラ 18-19（0.9977）、
赤が最悪の 2-5（0.9884）。紫の破線は GHZ に使った 3 qubit の経路 14-18-19。
ノードの色は読み出し忠実度で、12 と 16 が 0.955 前後と目立って悪い。
図の配置はグラフ描画アルゴリズム（Kamada-Kawai）によるもので、チップ上の物理配置ではない。

![IQM Emerald の接続グラフと校正忠実度](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/02_topology_emerald.png)

Emerald は 54 qubit で、最良カプラ 28-36 は 0.9989 と 3 機中で最も高い。一方、最悪の 35-43 は 0.9101 と
エラー 9% で、1 本だけ極端に悪い。qubit を選べば強いが、選び方を間違えると一気に崩れる機種である。

![AQT IBEX Q1 の全結合グラフ](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/02_topology_ibex.png)

IBEX Q1 は 12 qubit のイオントラップで全結合。AQT の校正は**デバイス単位**の値しか公開しておらず、
2 qubit 忠実度 0.9804 と読み出し 0.9978 を SDK が 66 ペア・12 qubit 全部に展開している。
1 qubit RB だけは qubit ごとの値がある。図の色が一様なのはそのためで、
「最良 / 最悪のカプラ」という区別はこの機種では意味を持たない。

---

## 2. 校正数値の分布

![3 機の 1 qubit・読み出し・2 qubit エラー率の分布](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/03_calibration_fidelities.png)

点は qubit またはカプラ、横棒は中央値。縦軸は対数。

| エラーの種類 | Garnet | Emerald | IBEX Q1 |
|---|---:|---:|---:|
| 1 qubit ゲート（1 − RB） | 0.07% | 0.03% | 0.03% |
| 読み出し（1 − 忠実度） | 2.16% | 1.08% | 0.22% |
| 2 qubit ゲート（1 − 忠実度） | 0.58% | 0.34% | 1.96% |

浅い回路では Garnet の読み出しエラー 2% が支配的になる。IBEX Q1 は読み出しが 0.2% と抜群だが
2 qubit ゲートが 2% で、深い回路ほど不利。Emerald は分布の幅が最も広く、9% のカプラを 1 本含む。

---

## 3. ノイズモデル — 校正値がどう雑音になるか

![校正値からノイズチャネルへの変換](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/04_noise_model.png)

`LocalEmulator` はスナップショットから 3 種類のチャネルだけを組み立てる。

$$
p_{1q}=\frac{3}{2}\,(1-f_{\mathrm{RB}}),\qquad
p_{\mathrm{ro}}=1-f_{\mathrm{readout}},\qquad
p_{2q}=\frac{5}{4}\,(1-f_{2q})
$$

$3/2$ と $5/4$ は「平均ゲート忠実度」を depolarizing の確率に直す係数で、1 qubit なら
$F = 1 - 2p/3$、2 qubit なら $F = 1 - 4p/5$ の逆変換である。1 qubit の depolarizing は
すべての 1 qubit ゲートに、2 qubit の depolarizing はネイティブ 2 qubit ゲートに、bit-flip は測定に付く。
チャネル数は Garnet 90、Emerald 247、IBEX Q1 102。

含まれないもの: T1 / T2 の減衰（値は読むが使わない）、クロストーク、リーケージ、ゲート時間、
待機中のエラー。したがってエミュレータの結果は**実機より楽観的**になりうる。
verbatim 回路はトランスパイルされず、書いたとおりに実行される。

---

## 4. 検証行列 — エミュレータは何を拒み、何を通すか

![9 種類の回路 × 3 機の検証結果](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/05_validation_matrix.png)

検証はノイズを付ける前の静的な検査で、`emulator.validate(circuit)` が `EmulatorValidationError` を投げるか
どうかを見る。9 種類の回路を 3 機に通した。

| 回路 | 内容 | Garnet | Emerald | IBEX Q1 |
|---|---|---|---|---|
| `reference-n15-t8` | 密行列の Shor 参照回路（N=15, a=7, t=8）、verbatim なし | ❌ verbatim box が無い | ❌ 同左 | ❌ 同左 |
| `reference-n15-t8-verbatim` | 同じ回路を verbatim box に入れる | ❌ `X` が非ネイティブ | ❌ 同左 | ❌ 同左 |
| `textbook-bell` | SDK の `h` と `cnot`、verbatim なし | ❌ verbatim box が無い | ❌ 同左 | ❌ 同左 |
| `textbook-bell-verbatim` | `h` と `cnot` を verbatim box に入れる | ❌ `H` が非ネイティブ | ❌ 同左 | ❌ 同左 |
| `native-bell-no-verbatim` | ネイティブゲートだが verbatim なし | ❌ verbatim box が無い | ❌ 同左 | ❌ 同左 |
| `native-bell-unknown-qubit` | 存在しない qubit 番号 | ❌ qubit 21 が無い | ❌ qubit 55 が無い | ❌ qubit 12 が無い |
| `native-bell-non-adjacent` | カプラの無い 2 qubit（1-3） | ❌ 接続されていない | ❌ 接続されていない | ✅（全結合） |
| `native-bell-best-edge` | 最良カプラ上のネイティブ Bell | ✅ | ✅ | ✅ |
| `native-ghz3-best-path` | 最良経路上のネイティブ GHZ | ✅ | ✅ | ✅ |

ここから分かる制約は 4 つ。

1. **verbatim box は必須。** ネイティブゲートで書いても、box が無ければ最初の検査で止まる
2. **SDK にトランスパイラは無い。** `h` や `cnot` は verbatim の中では通らない。ネイティブゲートへの分解は
   人間が書く。物理 qubit 番号と接続グラフもそのまま検査される
3. **密行列の参照回路は必ず拒否される。** 最初に引っかかるのは初期化の `X` だが、その先の `Unitary` も
   非ネイティブなので、どの機種でもこの回路が QPU に届く経路は存在しない。プロジェクトの
   「参照回路は `qpu_eligible = false`」という約束が、SDK 側の検査でも裏づけられた
4. **全結合かどうかで通る回路が変わる。** IBEX Q1 だけが 1-3 を受け付ける

使った分解は次のとおり。いずれも `Circuit.to_unitary()` で教科書のゲートと大域位相を除いて一致することを
テストで確認している。

- $H = X \cdot R_y(\pi/2)$ → `prx(π/2, π/2)` のあとに `prx(π, 0)`
- IQM の CNOT $= (I\otimes H)\,\mathrm{CZ}\,(I\otimes H)$ → `prx` 4 枚 + `cz` 1 枚
- AQT の CNOT $= R_y(-\tfrac{\pi}{2})_c\,R_x(-\tfrac{\pi}{2})_t\,R_x(-\tfrac{\pi}{2})_c\,\mathrm{XX}(\tfrac{\pi}{2})\,R_y(\tfrac{\pi}{2})_c$（右から順に作用）→ `prx` 4 枚 + `xx` 1 枚

---

## 5. ノイズありの Bell / GHZ

![理想分布とエミュレータの分布の比較](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/06_noisy_vs_ideal.png)

薄い青が `braket_sv` で求めた理想分布、濃い色が校正ノイズ付き `braket_dm` の 2,000 shots。
TVD は全 $2^n$ 状態に対する全変動距離、「理想サポート上の確率」は理想分布が非零の状態に残った確率質量。

| デバイス | 回路 | qubit | 2q ゲート | TVD | 理想サポート上の確率 |
|---|---|---|---:|---:|---:|
| Garnet | Bell（最良カプラ） | 18-19 | 1 | 0.046 | 0.954 |
| Garnet | Bell（最悪カプラ） | 2-5 | 1 | 0.048 | 0.952 |
| Garnet | GHZ | 14-18-19 | 2 | 0.079 | 0.921 |
| Emerald | Bell（最良カプラ） | 28-36 | 1 | 0.049 | 0.951 |
| Emerald | Bell（最悪カプラ） | 35-43 | 1 | 0.104 | 0.896 |
| Emerald | GHZ | 28-29-36 | 2 | 0.071 | 0.929 |
| IBEX Q1 | Bell | 0-1 | 1 | 0.021 | 0.978 |
| IBEX Q1 | Bell | 10-11 | 1 | 0.020 | 0.980 |
| IBEX Q1 | GHZ | 0-1-2 | 2 | 0.039 | 0.961 |

2 qubit ゲートが 1〜2 個の浅い回路では、**読み出しエラーが支配的**である。Garnet の最良カプラと最悪カプラで
結果がほぼ同じ（0.954 と 0.952）なのは、CZ の差 0.9% より読み出しエラー 2% × 2 qubit のほうが大きいから。
IBEX Q1 が 0.978 と最も良いのも読み出し 0.2% の効果で、2 qubit ゲートの弱さはまだ見えていない。
それが見えるのが次の深さスイープである。

---

## 6. 深さ予算 — 2 qubit ゲートを増やすと何が起きるか

![Bell 対に恒等な CNOT 対を足したときの劣化](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/shor-braket/images/local-emulator/07_depth_sweep.png)

Bell 対のあとに CNOT・CNOT（理想的には恒等）を $k$ 対足し、2 qubit ゲート数 $n = 1 + 2k$ に対する
理想サポート $\{00, 11\}$ 上の確率を測った。0.5 が完全に脱分極した状態。点線は
$0.5 + 0.5\,f_{2q}^{\,n}$、つまり docs/04 §4.3 の「2 qubit 忠実度の積」だけで見積もった値である。

| デバイス | カプラ | $f_{2q}$ | 1q RB（悪い方） | n=1 | n=5 | n=11 | n=21 | n=41 | n=81 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Garnet | 最良 18-19 | 0.9977 | 0.9996 | 0.950 | 0.943 | 0.923 | 0.896 | 0.849 | 0.769 |
| Garnet | 最悪 2-5 | 0.9884 | 0.9993 | 0.944 | 0.905 | 0.865 | 0.788 | 0.699 | 0.572 |
| Emerald | 最良 28-36 | 0.9989 | 0.9969 | 0.945 | 0.899 | 0.845 | 0.762 | 0.653 | 0.560 |
| Emerald | 最悪 35-43 | 0.9101 | 0.9960 | 0.902 | 0.741 | 0.617 | 0.541 | 0.501 | 0.505 |
| IBEX Q1 | 0-1 | 0.9804 | 0.9997 | 0.978 | 0.930 | 0.852 | 0.785 | 0.646 | 0.543 |
| IBEX Q1 | 10-11 | 0.9804 | 0.9996 | 0.979 | 0.927 | 0.865 | 0.785 | 0.647 | 0.547 |

読み取れることは 3 つ。

1. **$f_{2q}^{\,n}$ の見積りは楽観的。** 実測は常に点線より下にある。CNOT 1 個に `prx` が 4 枚入るので
   1 qubit ゲートのエラーが 4 倍で効き、さらに読み出しエラーが上に乗る
2. **1 qubit RB が 2 qubit 忠実度と同じくらい効く。** Emerald の最良カプラ 28-36 は $f_{2q} = 0.9989$ で
   3 機中最高なのに、Garnet の最悪カプラ（0.9884）と同じ速さで崩れる。原因は qubit 36 の 1 qubit RB が
   0.9969 と悪いことで、`prx` 4 枚ぶんの depolarizing は $4 \times \tfrac{3}{2} \times 0.31\% \approx 1.8\%$、
   CZ 自体のエラー 0.11% の 16 倍になる。**qubit の選択は 2 qubit 忠実度だけで決めてはいけない**
3. **9% のカプラは 20 ゲートで底を打つ。** Emerald 35-43 は $n = 21$ で 0.54、以降は 0.5 に張り付く

Shor への含意。QPU 互換の N=15 回路（t=2、6 qubit、swap network の $U_7$ と $U_4$）は、ルーティング前でも
Fredkin 5 個 + CNOT 4 個 + 2 qubit の逆 QFT で 50 個前後の CNOT 相当になり、格子上の SWAP 挿入でさらに増える。
上の表では**2 qubit だけの回路**ですら $n = 81$ で Garnet 最良カプラが 0.77、他は 0.55 前後まで落ちている。
6 qubit の回路で周期 4 のピークがどれだけ残るかは、この数字より確実に悪い。
実機の評価指標を TVD にする方針（ADR-0001）と、t を小さく取る方針は、この実測からも支持される。
深さ予算をゲートに組み込むかは [issue #7](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/7) の論点。

---

## 7. 分かったこと、分からないこと、次の一手

**分かったこと**

- 現行 SDK（1.127.0）で 3 機とも `LocalEmulator.from_json` が通る。AQT はデバイス単位の校正値を
  SDK が全ペアに展開する
- verbatim box 必須、ネイティブゲートのみ、物理 qubit と接続性を検査、トランスパイラ無し
- ノイズは depolarizing 2 種と読み出し bit-flip のみ。T1 / T2 は使われない
- 浅い回路は読み出しエラー、深い回路は 2 qubit と 1 qubit ゲートのエラーが支配する。
  1 qubit RB は qubit 選択の判断材料に入れる

**分からないこと**

- 実機との一致度。クロストークやリーケージを含まないぶん、エミュレータは楽観側に寄る。
  その差の大きさは SV1 ではなく実機でしか測れない
- 校正は毎日変わる。ここの結果は 2026-09-13 のスナップショットに対するもので、投入直前には取り直す

**次の一手**（[issue #8](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/8)）

1. N=15 の QPU 互換回路を可逆ゲートで書く。$15 = 2^4 - 1$ を使う swap network の $U_7$ / $U_4$ は
   N=15 専用の分解なので、記録に「`generic-constant`、N=15 専用」と明記し、`generic-repeated` が
   数千ゲートで不可能な理由も併記する
2. `prx` / `cz` に手で落とし、Garnet の格子にルーティングして 2 qubit ゲート数を実測する
3. 同じ verbatim 回路を `LocalEmulator` に通し、回路ハッシュ・スナップショットのハッシュ・
   校正日時を持つ validated レコードを発行する
4. SV1 と QPU は [issue #3](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/3) の
   Terraform（S3、Budgets、Spending Limit）が終わってから

---

## 8. 再現方法と成果物

リポジトリの `main` で次を実行する。スナップショットはコミット済みなので AWS 認証は不要。

```bash
make setup
make emulate-all                 # 3 機を比較し、図と report.md を生成（オフライン）
make emulate DEVICE=garnet       # 1 機だけ
make device-info DEVICE=garnet   # スナップショットの要約
make device-snapshot             # 校正データを取り直す（AWS_PROFILE_RO、GetDevice のみ・課金なし）
```

`runs/raw/emulator-<device>-*/` に各機の `result.json` と `figures/`、
`runs/raw/emulator-comparison-*/` に 3 機の比較図と `report.md` が出力される。
`result.json` は `execution.class = local-emulator`、`qpu_gate.qpu_eligible = false` で、
validated レコードは発行しない。
