# 実行フローと費用ガードレール

> **決定日**: 2026-09-14
> **対象**: N=15のローカル参照実装からSV1 / DM1、実機QPUへ進むまでの境界

## 結論

- ローカル参照回路とQPU互換回路は別実装にする
- QPU候補はeu-north-1のIQM Garnet、IQM Emerald、AQT IBEX-Q1に限定する
- QPU互換回路は対象機の校正データを使う`LocalEmulator`に通してから実機へ送る
- Braket Spending LimitはTerraformでのみ変更し、全機0 USDから開始する
- 3機へ配分するSpending Limitの合計が300 USDを超えるTerraform applyは禁止する
- 月次100 USDのAWS Budgetは、シミュレータ、S3なども含む警報として併用する

## 回路を分ける理由

Phase 1のN=15, a=7参照回路は、制御モジュラー乗算と逆QFTを密行列で正確に表現する。
count 8 qubit + work 4 qubitの12 qubit回路で、理想同時分布から位数4を復元し、
$\gcd(7^{4/2}\pm1,15)$から3と5を得る。

密行列はローカル検証には明快だが、QPUのネイティブゲートへ現実的に投入できない。
結果には`execution.class = local-reference`と`qpu_eligible = false`を記録し、この成果物から
QPU投入許可を作らない。

QPU互換版は可逆算術ゲートから別に構築する。対象機向けに変換したverbatim回路を
`LocalEmulator`で検証し、エミュレーション時と実機投入時の回路ハッシュが一致する場合だけ通す。

## 実行段階と課金

| 段階 | 目的 | AWSインフラ | Braket利用料 |
|---|---|---|---|
| `LocalSimulator` + 参照回路 | アルゴリズム、レジスタ順序、後処理の検証 | 不要 | 無料 |
| `LocalSimulator` + QPU論理回路 | 可逆回路の機能検証 | 不要 | 無料 |
| `LocalEmulator` | 対象機のゲート、接続、校正ノイズの検証 | 保存済み校正JSONなら不要 | 無料 |
| SV1 | Braket API、IAM、S3経路の確認 | eu-west-2のS3、IAM、Braket有効化 | 0.075 USD/分、最低3秒 |
| DM1 | 追加のノイズ評価 | eu-west-2のS3、IAM、Braket有効化 | 0.075 USD/分、最低3秒 |
| QPU | 実機測定 | eu-north-1のS3、IAM、Spending Limit | 0.30 USD/task + shots |

SV1 / DM1はAWS上の量子タスクなので、投入前にTerraform Phase 3を終える必要がある。
ローカル2種にはTerraformもAWS認証も不要。最新校正値を取得する`GetDevice`だけは読み取り用AWS接続を使い、
取得したJSONからの再実行はオフラインにできる。

## QPU候補と1,000 shotsの概算

| デバイス | 1,000 shots / 1 task | shots範囲 | 用途 |
|---|---:|---:|---|
| IQM Garnet | 1.75 USD | 1–20,000 | 基準機 |
| IQM Emerald | 1.90 USD | 1–20,000 | 同一系列の世代比較、フォールバック |
| AQT IBEX-Q1 | 23.80 USD | 1–2,000 | 全結合イオントラップとの物理系比較 |

概算式は`task数 × 0.30 USD + 総shots × shot単価`。実行前にはshots、task数、単価、合計、
Spending Limitの現在消費、キュー済み消費、残額、有効期間を表示する。

## Spending Limitの設計

Braket Spending Limitはデバイス単位であり、各機を300 USDにすると合計900 USDまで通り得る。
Terraformでは3機の配分**合計**を検査する。

1. 3機すべてへSpending Limitを作り、初期値を0 USDにする
2. 300 USDの天井は入力変数にせずコード内の固定値にする
3. variable validationとresource preconditionの両方で、合計300 USD超のapplyを失敗させる
4. `prevent_destroy = true`で誤削除を防ぐ
5. 実験ごとの`time_period`を必須にし、期間外のQPU投入を拒否する
6. operator / monitor / execution roleは`SearchSpendingLimits`だけ許可する
7. Create / Update / DeleteはTerraform用AdminRoleにだけ残す

Braketは`limit - current spend - queued spend`より投入タスクの概算が高い場合、
`CreateQuantumTask`を拒否する。これはQPUだけを対象とし、SV1 / DM1、S3、ノートブック、
Hybrid JobのEC2費用は対象外。そのため月次100 USDのAWS Budgetとクライアント側確認も残す。

## 検証指標

「因数が出た」だけでは合格にしない。N=15でも乱数から偶然3と5が得られることがある。
主指標はcountレジスタとworkレジスタの**同時分布**に対するTVD / Hellinger fidelityとする。

N=15, a=7, t=8の理想分布は、countが`0, 64, 128, 192`、workが`1, 4, 7, 13`の
16状態だけに各1/16で乗る。ローカル参照実装はshots=0の解析結果をこの分布と比較してから、
指定shotsのサンプリングを行う。

## 教育用の可視化

`make sim`は`result.json`と同じrunディレクトリへ、Matplotlibで次の教材も生成する。

1. 古典前処理からgcdによる因数復元までの全体フロー
2. count/work register、Hadamard、モジュラー累乗、逆QFT、測定の回路図
3. $7^x \bmod 15$が`1 → 7 → 4 → 13 → 1`と周期4で巡回する図
4. Hadamard後、モジュラー累乗後、逆QFT後のcount/work同時確率ヒートマップ
5. 理想ピークと有限shotsの標本頻度の比較
6. `64/256 = 1/4`から位数4を復元し、$\gcd(4\pm1,15)$から3と5を得る分岐図

各図はSVGとPNGの両方で作る。`walkthrough.html`はブラウザで上から順に読める教材、
`walkthrough.md`はGitHubや文書へ転用する版である。周期、測定値、shots、TVD、費用、因数は
図にハードコードせず、そのrunのレポートから生成する。

N=6の縮退ケースも同じ生成器を通る。位数2を得たあと、
$5^{2/2}\equiv-1\pmod 6$のためgcd段階を棄却する流れを赤色で表示し、
因数分解成功として見せない。

実装: [`a8d990d`](https://github.com/s-sasaki-earthsea-wizard/shor-braket/commit/a8d990dd0d39eb296d8e868caaffc5372f3ed50d)

## 関連issue

- [#3 Phase 3: S3・Budgets・Spending Limit](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/3)
- [#6 count + work同時分布](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/6)
- [#7 Phase 1–2の設計事項](https://github.com/s-sasaki-earthsea-wizard/shor-braket/issues/7)
- QPU互換回路とLocalEmulatorゲートは専用issueで追跡する
